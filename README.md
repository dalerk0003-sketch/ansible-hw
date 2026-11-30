# Домашнее задание к занятию «Ansible. Часть 2» - Курбонов Далер

---

## Окружение

- Управляющий и управляемый хост — одна VM `ubuntu-vm` (Ubuntu, kernel 7.0), Ansible `core 2.20.1`.
- Все файлы решения лежат в каталоге [`ansible/`](ansible/).

Инвентарь [`ansible/hosts.ini`](ansible/hosts.ini):

```ini
[web]
localhost ansible_connection=local ansible_python_interpreter=/usr/bin/python3 ansible_become_exe=sudo.ws
```

`ansible_become_exe=sudo.ws` — в этой версии Ubuntu `sudo` по умолчанию заменён на `sudo-rs`, который выводит своё локализованное приглашение «Пароль:» вместо приглашения Ansible, из-за чего `-K` падал с `Timed out waiting for become password prompt`. `sudo.ws` — классический sudo, поставляется рядом.

Проверка связи:

![ping](img/ans-00-ping.png)

---

### Задание 1

#### 1.1. Скачать архив, создать папку и распаковать — [`ansible/kafka.yml`](ansible/kafka.yml)

```yaml
---
- name: Download and unpack Apache Kafka
  hosts: web
  become: true
  vars:
    kafka_version: "3.9.1"
    kafka_url: "https://archive.apache.org/dist/kafka/{{ kafka_version }}/kafka-{{ kafka_version }}-src.tgz"
    kafka_archive: "/tmp/kafka-{{ kafka_version }}-src.tgz"
    kafka_dir: "/opt/kafka"

  tasks:
    - name: Download Kafka archive
      ansible.builtin.get_url:
        url: "{{ kafka_url }}"
        dest: "{{ kafka_archive }}"
        mode: "0644"
        timeout: 120

    - name: Create directory for unpacking
      ansible.builtin.file:
        path: "{{ kafka_dir }}"
        state: directory
        mode: "0755"

    - name: Unpack Kafka archive
      ansible.builtin.unarchive:
        src: "{{ kafka_archive }}"
        dest: "{{ kafka_dir }}"
        remote_src: true
```

![kafka run](img/ans-11-kafka-run.png)

![kafka ls](img/ans-12-kafka-ls.png)

#### 1.2. Установить tuned, запустить и добавить в автозагрузку — [`ansible/tuned.yml`](ansible/tuned.yml)

```yaml
---
- name: Install and enable tuned
  hosts: web
  become: true

  tasks:
    - name: Install tuned package
      ansible.builtin.apt:
        name: tuned
        state: present
        update_cache: true
        cache_valid_time: 3600
        lock_timeout: 600

    - name: Start tuned and enable it at boot
      ansible.builtin.systemd_service:
        name: tuned
        state: started
        enabled: true
```

`lock_timeout: 600` добавлен после первого запуска: сразу после старта VM блокировку apt держал `unattended-upgrades`, и задача падала по стандартному таймауту в 60 секунд.

Задача запуска службы вернула `ok`, а не `changed`: пакет в Ubuntu сам запускает и включает службу при установке, Ansible лишь убедился, что состояние уже нужное.

![tuned run](img/ans-21-tuned-run.png)

#### 1.3. Изменить motd через переменную — [`ansible/motd.yml`](ansible/motd.yml)

```yaml
---
- name: Change system greeting (motd)
  hosts: web
  become: true
  vars:
    motd_text: "Welcome! This server is managed by Ansible. Unauthorized access is prohibited."

  tasks:
    - name: Set /etc/motd from variable
      ansible.builtin.copy:
        content: "{{ motd_text }}\n"
        dest: /etc/motd
        owner: root
        group: root
        mode: "0644"
```

На скриншоте — статус tuned (`active (running)`, `enabled`), выполнение плейбука motd и итоговый `/etc/motd`:

![tuned status and motd](img/ans-22-tuned-status-motd.png)

---

### Задание 2

Модифицированный плейбук — [`ansible/motd2.yml`](ansible/motd2.yml). IP-адрес и hostname берутся из фактов, которые Ansible собирает на шаге `Gathering Facts`.

```yaml
---
- name: Set motd with host IP, hostname and a wish
  hosts: web
  become: true
  vars:
    motd_text: |
      Host: {{ ansible_facts['hostname'] }}
      IP:   {{ ansible_facts['default_ipv4']['address'] | default('no default IPv4') }}
      Have a nice day, sysadmin!

  tasks:
    - name: Set /etc/motd from variable with facts
      ansible.builtin.copy:
        content: "{{ motd_text }}"
        dest: /etc/motd
        owner: root
        group: root
        mode: "0644"
```

![motd with facts](img/ans-31-motd-facts.png)

---

### Задание 3

Архив с ролью: [`apache-role.tar.gz`](apache-role.tar.gz). Та же роль в открытом виде: [`ansible/roles/apache/`](ansible/roles/apache/). Модули `shell` и `command` не используются.

Структура:

```
ansible/
├── site.yml
└── roles/apache/
    ├── defaults/main.yml
    ├── handlers/main.yml
    ├── tasks/main.yml
    └── templates/
        ├── 000-default.conf.j2
        └── index.html.j2
```

Плейбук [`ansible/site.yml`](ansible/site.yml):

```yaml
---
- name: Deploy Apache web server
  hosts: web
  become: true
  roles:
    - apache
```

Задачи роли [`tasks/main.yml`](ansible/roles/apache/tasks/main.yml):

```yaml
---
- name: Install Apache
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: true
    cache_valid_time: 3600
    lock_timeout: 600

- name: Deploy Apache site config
  ansible.builtin.template:
    src: 000-default.conf.j2
    dest: /etc/apache2/sites-available/000-default.conf
    owner: root
    group: root
    mode: "0644"
  notify: Restart Apache

- name: Deploy index.html with host facts
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: root
    group: root
    mode: "0644"

- name: Open HTTP port in firewall
  community.general.ufw:
    rule: allow
    port: "{{ apache_port | string }}"
    proto: tcp

- name: Start Apache and enable at boot
  ansible.builtin.systemd_service:
    name: apache2
    state: started
    enabled: true

- name: Apply pending restarts before the check
  ansible.builtin.meta: flush_handlers

- name: Check that the site answers 200
  ansible.builtin.uri:
    url: "http://localhost:{{ apache_port }}"
    status_code: 200
```

Handler [`handlers/main.yml`](ansible/roles/apache/handlers/main.yml) — на него подписана только задача с конфигом Apache, поэтому перезапуск происходит лишь при изменении конфигурации (смена `index.html` перезапуска не вызывает). `flush_handlers` выполняет перезапуск до проверки доступности сайта.

```yaml
---
- name: Restart Apache
  ansible.builtin.systemd_service:
    name: apache2
    state: restarted
```

Шаблон страницы [`templates/index.html.j2`](ansible/roles/apache/templates/index.html.j2) — CPU, RAM, первый диск и IP из Ansible facts:

```jinja
{% set disks = ansible_facts['devices'] | dict2items | selectattr('key', 'match', '^(sd|vd|nvme|xvd)') | sort(attribute='key') | list %}
<!DOCTYPE html>
<html>
<head><meta charset="utf-8"><title>{{ ansible_facts['hostname'] }}</title></head>
<body>
<h1>{{ ansible_facts['hostname'] }}</h1>
<ul>
  <li>CPU: {{ ansible_facts['processor'][2] }} ({{ ansible_facts['processor_vcpus'] }} vCPU)</li>
  <li>RAM: {{ ansible_facts['memtotal_mb'] }} MB</li>
  <li>First disk: {{ disks[0].key if disks else 'n/a' }} - {{ disks[0].value.size if disks else 'n/a' }}</li>
  <li>IP: {{ ansible_facts['default_ipv4']['address'] | default('n/a') }}</li>
</ul>
</body>
</html>
```

Шаблон конфига [`templates/000-default.conf.j2`](ansible/roles/apache/templates/000-default.conf.j2):

```apache
<VirtualHost *:{{ apache_port }}>
    ServerName {{ ansible_facts['hostname'] }}
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Первый запуск: роль установила Apache, развернула конфиг и страницу, открыла порт 80, handler перезапустил Apache, проверка `uri` получила ответ 200. Ниже — страница через `curl`:

![role run and curl](img/ans-41-role-run-curl.png)

Повторный запуск: `changed=0`, handler не вызывается — конфиг не менялся, значит перезапуска нет:

![role rerun](img/ans-42-role-rerun.png)
