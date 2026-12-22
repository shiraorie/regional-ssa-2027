# Модуль Д — DevOps

5 часов, 30 баллов.

## План решения

1. SRV1 и SRV2, Cloud-Init
2. GitFlic
3. Ansible
4. Playbooks
5. Apache, PHP и MariaDB
6. Docker Compose
7. Обратный прокси Nginx
8. Веб-аутентификация
9. Бережливое производство

Решения добавляются после практической проверки.

## Задание 2. GitFlic Self-Hosted 4.12.0 на PUB

Выполняется до завершения задания 15.6 модуля Б (резервное копирование GitFlic). 

**Статус:** задание 2.1 выполнено. GitFlic 4.12.0 работает на OpenJDK 11, PostgreSQL и Redis подключены; HTTPS и перенаправление проверены. Пароль администратора изменён, пользователь DevOps Master создан, вход проверен, приватный проект `master/infra` создан.

### 2.1. Подготовка дистрибутива

На PUB от root:

```bash
clear
mkdir -p /mnt/addons
mount -o ro /dev/sr0 /mnt/addons
cp /mnt/addons/gitflic-server_onpremise_4.12.0.zip /root/
umount /mnt/addons
ls -lh /root/gitflic-server_onpremise_4.12.0.zip
unzip -l /root/gitflic-server_onpremise_4.12.0.zip
```

Устройство /dev/sr0 сверить с фактическим расположением addons.iso. Подтверждён архив версии 4.12.0 (753 МБ), содержащий gitflic.jar, application.properties и docs.zip. 

### 2.2. Внешняя PostgreSQL на COD-SRV

| Параметр | Значение |
|---|---|
| Сервер | cod-srv.cod.ssa.prof |
| База | gitflic |
| Пользователь | gitflic_user |
| Пароль | Согласно пункту 2.1.2.3 конкурсного задания |

Пароли вводить из конкурсного задания, не публиковать в репозитории и на скриншотах.

На COD-SRV используется уже установленная PostgreSQL 18. Не переинициализировать её и не менять существующие базы.

```bash
clear
runuser -u postgres -- psql
```

```sql
CREATE ROLE gitflic_user WITH LOGIN;
\password gitflic_user
```

Ввести указанный учебный пароль два раза.

![Создание роли GitFlic](images/module-D/02/cod-srv-gitflic-postgresql-role.png)

```sql
CREATE DATABASE gitflic OWNER gitflic_user;
\c gitflic
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
\dx
\q
```

![База GitFlic и расширения](images/module-D/02/cod-srv-gitflic-postgresql-create.png)

Подтверждены создание роли, базы и расширений pgcrypto (1.4) и pg_trgm (1.6). Далее настроить доступ PUB к PostgreSQL и установить приложение.

### 2.3. Доступ PUB к PostgreSQL

На COD-SRV проверить действующий файл `pg_hba.conf` командой:

```bash
clear
runuser -u postgres -- psql -Atc 'SHOW hba_file;'
```

Если доступ ещё не разрешён, добавить в действующий `pg_hba.conf` узкое правило для базы и пользователя GitFlic (перед подходящими запрещающими правилами) и перечитать конфигурацию PostgreSQL:

```text
host gitflic gitflic_user 212.78.93.2/32 scram-sha-256
```

```bash
clear
runuser -u postgres -- psql -c 'SELECT pg_reload_conf();'
```

Адрес клиента на данном стенде — 212.78.93.2 (подтверждён запросом `inet_client_addr()`). На другом стенде сверить фактический адрес. Успешная аутентификация подтверждена; отдельного скриншота содержимого HBA нет.

На PUB:

```bash
clear
apt-get update
apt-get install -y java-11-openjdk redis nginx git postgresql18
```

Для GitFlic 4.12.0 используем OpenJDK 11 (подтверждены байт-код основного класса версии 55 и успешная работа приложения). На стенде проверена сборка 11.0.33.1.

![Установка OpenJDK 11](images/module-D/02/pub-gitflic-java11-installed.png)

```bash
clear
psql -h cod-srv.cod.ssa.prof -p 5432 -U gitflic_user -d gitflic -W
```

Ввести пароль из п. 2.2.

```sql
SELECT current_user, current_database(), inet_client_addr();
\q
```

### 2.4. Redis и распаковка GitFlic

На PUB:

```bash
clear
systemctl enable --now redis
systemctl is-active redis
redis-cli ping
```

Ожидается active и PONG.

![Redis готов](images/module-D/02/pub-gitflic-redis-ready.png)

```bash
clear
mkdir -p /opt/gitflic
unzip /root/gitflic-server_onpremise_4.12.0.zip -d /opt/gitflic/
ls -lh /opt/gitflic/
```

![Распаковка GitFlic](images/module-D/02/pub-gitflic-unpacked.png)

### 2.5. Служебный пользователь и каталоги

```bash
clear
id gitflic || useradd --system --no-create-home --shell /sbin/nologin gitflic
mkdir -p /var/gitflic/{repo,img,releases,cicd,registry}
mkdir -p /var/log/gitflic /opt/gitflic/cert
chown -R gitflic:gitflic /var/gitflic /var/log/gitflic
```

![Каталоги GitFlic](images/module-D/02/pub-gitflic-directories.png)

### 2.6. Генерация внутренних ключей GitFlic

```bash
clear
cd /opt/gitflic/cert
umask 077
ssh-keygen -t ed25519 -N "" -q -f key.pem
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in private_key.pem -out public_key.pem
chown -R gitflic:gitflic /opt/gitflic/cert
umask 022
```

![Генерация ключей](images/module-D/02/pub-gitflic-keys.png)

Ключи не публиковать в репозитории. Это внутренние ключи приложения, не HTTPS-сертификат.

### 2.7. Настройка application.properties

```bash
clear
cd /opt/gitflic
chmod 600 application.properties
cp -a application.properties application.properties.bak
read -rsp 'Пароль gitflic_user из задания: ' DB_PASSWORD
echo
sed -i \
-e 's|^spring.datasource.url=.*|spring.datasource.url=jdbc:postgresql://cod-srv.cod.ssa.prof:5432/gitflic|' \
-e 's|^spring.datasource.username=.*|spring.datasource.username=gitflic_user|' \
-e "s|^spring.datasource.password=.*|spring.datasource.password=$DB_PASSWORD|" \
-e 's|^gitflic.base.url=.*|gitflic.base.url=https://pub.ssa.prof|' \
-e 's|^gitflic.transport.url=.*|gitflic.transport.url=https://pub.ssa.prof|' \
-e '/^server.address=/d' application.properties
unset DB_PASSWORD
echo 'server.address=127.0.0.1' >> application.properties
chown root:gitflic application.properties
chmod 640 application.properties
```

Перед запуском проверить пароль непосредственно из файла:

```bash
clear
PGPASSWORD="$(sed -n 's/^spring.datasource.password=//p' /opt/gitflic/application.properties)" \
psql -h cod-srv.cod.ssa.prof -p 5432 -U gitflic_user -d gitflic \
-c "SELECT current_user, current_database();"
```

![Подтверждение подключения по конфигурации](images/module-D/02/pub-gitflic-postgresql-check.png)

### 2.8. Служба systemd

На PUB определить абсолютный путь к Java 11, не полагаясь на системные альтернативы:

```bash
clear
JAVA11=$(rpm -ql java-11-openjdk-headless | grep '^/usr/lib/jvm/.*/bin/java$' | head -n 1)
echo "$JAVA11"
"$JAVA11" -version
```

Убедиться, что вывод показывает Java 11. В том же сеансе терминала создать службу:

```bash
clear
umask 022
cat > /etc/systemd/system/gitflic.service <<EOF
[Unit]
Description=GitFlic Self-Hosted
After=network-online.target redis.service
Wants=network-online.target
Requires=redis.service

[Service]
Type=simple
User=gitflic
Group=gitflic
WorkingDirectory=/opt/gitflic
ExecStart=$JAVA11 -Xms512m -Xmx2g -jar /opt/gitflic/gitflic.jar --spring.config.additional-location=file:/opt/gitflic/application.properties
Restart=on-failure
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload
grep ExecStart /etc/systemd/system/gitflic.service
```

![Служба GitFlic использует абсолютный путь к Java 11](images/module-D/02/pub-gitflic-java11-service.png)

На проверочном стенде PUB выделено 6 ГБ RAM; для приведённых параметров JVM необходимо иметь достаточный запас памяти.

```bash
clear
systemctl enable --now gitflic
journalctl -u gitflic -f
```

Первичная инициализация на данном стенде очень длительная: Flyway применил 560 миграций. Подтверждённый запуск на Java 11 занял около 47 минут. Дождаться сообщений `Tomcat started` и `Started OnPremiseApplication`; до этого отсутствие ответа HTTP не означает сбой.

![Миграции базы данных](images/module-D/02/pub-gitflic-migrations.png)

### 2.9. Проверка запуска GitFlic

```bash
clear
systemctl is-active gitflic
systemctl is-enabled gitflic
systemctl show gitflic -p MainPID -p NRestarts
ss -lntp | grep -E ':8080|:2255'
curl -I --max-time 30 http://127.0.0.1:8080/
```

Подтверждены active, enabled, порты 8080 (loopback), 2255 (SSH) и HTTP 302 с перенаправлением на /project.

![Служба GitFlic после запуска на Java 11, NRestarts=0](images/module-D/02/pub-gitflic-java11-status.png)

```bash
clear
journalctl -u gitflic --no-pager | grep -E 'Tomcat started|Started OnPremiseApplication' | tail -n 10
```

![Завершение запуска GitFlic на Java 11](images/module-D/02/pub-gitflic-java11-started.png)

Следующий этап — выпуск отдельного сертификата для pub.ssa.prof через COD-CA и настройка HTTPS посредством Nginx.

### 2.10. Выпуск сертификата pub.ssa.prof через COD-CA

На PUB:

```bash
clear
mkdir -p -m 700 /root/gitflic-tls
cd /root/gitflic-tls
umask 077
openssl req -new -newkey rsa:2048 -nodes -sha256 \
-keyout pub.key -out pub.csr \
-subj '/C=RU/O=PROF/OU=SSA/CN=pub.ssa.prof' \
-addext 'subjectAltName=DNS:pub.ssa.prof'
openssl req -in pub.csr -noout -verify -subject
scp pub.csr master@cod-srv.cod.ssa.prof:/home/master/pub.csr
```

![Создание CSR](images/module-D/02/pub-gitflic-tls-csr.png)

На COD-SRV:

```bash
clear
install -m 0644 /home/master/pub.csr /etc/openssl/CA/csr/pub.csr
cat > /etc/openssl/CA/pub-ext.cnf <<'EOF'
[ server_cert ]
basicConstraints = critical, CA:false
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[ alt_names ]
DNS.1 = pub.ssa.prof
EOF
```

![Расширения сертификата](images/module-D/02/cod-srv-gitflic-tls-ext.png)

```bash
clear
openssl ca -config /etc/openssl/CA/openssl.cnf \
-extfile /etc/openssl/CA/pub-ext.cnf -extensions server_cert \
-in /etc/openssl/CA/csr/pub.csr -out /etc/openssl/CA/certs/pub.crt \
-days 365 -md sha256 -notext -batch
openssl verify -CAfile /etc/openssl/CA/certs/ca.crt -purpose sslserver \
-verify_hostname pub.ssa.prof /etc/openssl/CA/certs/pub.crt
install -o master -g master -m 0644 /etc/openssl/CA/certs/pub.crt /home/master/pub.crt
```

![Подписание сертификата](images/module-D/02/cod-srv-gitflic-tls-sign.png)

На PUB:

```bash
clear
cd /root/gitflic-tls
scp master@cod-srv.cod.ssa.prof:/home/master/pub.crt .
scp master@cod-srv.cod.ssa.prof:/home/master/COD-CA.crt .
openssl verify -CAfile COD-CA.crt -purpose sslserver -verify_hostname pub.ssa.prof pub.crt
openssl x509 -in pub.crt -noout -modulus | sha256sum
openssl rsa -in pub.key -noout -modulus | sha256sum
```

Подтверждены OK, совпадение контрольных сумм ключа и сертификата, срок 365 дней. Закрытый ключ не копировать с PUB и не публиковать.

![Проверка TLS](images/module-D/02/pub-gitflic-tls-verify.png)

### 2.11. Nginx для HTTP и HTTPS

На PUB (службу GitFlic не перезапускать). На используемом ALT Server Nginx подключает /etc/nginx/sites-enabled.d/*.conf.

```bash
clear
umask 022
mkdir -p /etc/nginx/ssl
install -m 0644 /root/gitflic-tls/pub.crt /etc/nginx/ssl/pub.crt
install -m 0600 /root/gitflic-tls/pub.key /etc/nginx/ssl/pub.key
ls -l /etc/nginx/ssl/
```

![Размещение сертификата и ключа](images/module-D/02/pub-gitflic-nginx-cert.png)

Создать конфигурацию с перенаправлением HTTP на HTTPS и корректировкой заголовка Location от приложения:

```bash
clear
mkdir -p /etc/nginx/sites-available.d /etc/nginx/sites-enabled.d
cat > /etc/nginx/sites-available.d/gitflic.conf <<'EOF'
server {
    listen 80;
    server_name pub.ssa.prof;
    return 301 https://pub.ssa.prof$request_uri;
}

server {
    listen 443 ssl;
    server_name pub.ssa.prof;
    ssl_certificate /etc/nginx/ssl/pub.crt;
    ssl_certificate_key /etc/nginx/ssl/pub.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    client_max_body_size 1G;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Ssl ON;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_buffering off;
        proxy_redirect http://pub.ssa.prof/ https://pub.ssa.prof/;
    }
}
EOF
ln -s /etc/nginx/sites-available.d/gitflic.conf /etc/nginx/sites-enabled.d/gitflic.conf
nginx -t
```

```bash
clear
systemctl enable --now nginx
systemctl reload nginx
systemctl is-active nginx
ss -lntp | grep -E ':80 |:443 |:8080|:2255'
```

![Служба Nginx и порты](images/module-D/02/pub-gitflic-nginx-service.png)

### 2.12. Проверка перенаправления и HTTPS

```bash
clear
curl -I --max-time 60 http://pub.ssa.prof/
curl -sSI --max-time 60 --cacert /root/gitflic-tls/COD-CA.crt \
https://pub.ssa.prof/ | grep -Ei 'HTTP/|Location:'
```

Подтверждены HTTP 301 с Location: https://pub.ssa.prof/ и HTTPS 302 с Location: https://pub.ssa.prof/project, без ошибки доверия сертификату.

![Проверка HTTPS и перенаправлений](images/module-D/02/pub-gitflic-nginx-https-check.png)

![HTTPS после окончательного запуска на Java 11](images/module-D/02/pub-gitflic-java11-https.png)

Открыть в браузере https://pub.ssa.prof/ на клиенте с установленным доверенным COD-CA.

![Вход в GitFlic по HTTPS](images/module-D/02/pub-gitflic-web-https.png)

### 2.13. Изменение пароля администратора

1. Открыть https://pub.ssa.prof/ и войти под `adminuser@admin.local` со штатным первоначальным паролем из [документации GitFlic](https://docs.gitflic.ru/latest/setup/gitflic_app/post_install/).
2. Перейти в пользовательские настройки → Пароль.
3. Ввести текущий пароль, новый пароль из п. 2.1.3.2 конкурсного задания и его подтверждение. Сохранить.
4. Повторно войти с новым паролем.

![Изменение пароля администратора](images/module-D/02/pub-gitflic-admin-password.png)

### 2.14. Создание пользователя DevOps Master

Войти под администратором. Открыть Админ панель → Пользователи → Создать пользователя.

| Поле | Значение |
|---|---|
| Логин | master |
| Email | master@ssa.prof |
| Имя | DevOps |
| Фамилия | Master |
| Новый пароль и подтверждение | По пункту 2.1.4.2 конкурсного задания |
| Максимальное количество проектов | 1000 (по умолчанию) |

Остальные поля оставить по умолчанию. Не назначать права администратора. Создать пользователя через административную панель; настройка SMTP для этого способа не потребовалась.

![Форма создания пользователя в админ-панели](images/module-D/02/pub-gitflic-user-create.png)

Выйти из аккаунта администратора и войти с почтой `master@ssa.prof` и паролем из задания.

![Успешный вход DevOps Master](images/module-D/02/pub-gitflic-master-login.png)

### 2.15. Создание приватного проекта infra

Под пользователем master открыть Проекты → Новый проект.

| Поле | Значение |
|---|---|
| Владелец | DevOps Master |
| Название | infra |
| URL | infra |
| Язык | Markdown |
| Стандартная ветка | master |
| Видимость | Приватный |

README.md, .gitignore и лицензию не добавлять: оставляем репозиторий пустым для следующих заданий.

![Создание проекта infra](images/module-D/02/pub-gitflic-infra-create.png)

Нажать «Создать проект». Проверить, что открылась страница `master/infra` со статусом «приватный».

![Созданный приватный проект infra](images/module-D/02/pub-gitflic-infra-private.png)

- Веб-интерфейс: https://pub.ssa.prof/project/master/infra
- HTTPS Git: https://pub.ssa.prof/project/master/infra.git

Задание 2.1 выполнено. Далее завершить резервное копирование GitFlic (Б, 15.6) и перейти к настройке Ansible (Д, 3).
