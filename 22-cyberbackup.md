# Этап 22. Кибер Бэкап 18.5 (задание 15)

[К оглавлению](README.md) · [Модуль Б](01-module-B.md)

> Это отдельная версия этапа 22 для быстрого просмотра команд и скриншотов. Выполнять на чистом конкурсном стенде или только отсутствующие настройки. Не перезапускать DATA, PostgreSQL и агенты на уже работающем стенде без проверки зависимостей: особенно важно не прерывать iSCSI, если на NODE запущены SRV1/SRV2.

## Порядок выполнения по заданию

| Пункт | Раздел |
|---|---|
| 15.1 — сервер управления DATA | 22.1–22.9, 22.16–22.19 |
| 15.2 — внешняя PostgreSQL COD-SRV | 22.10–22.15 |
| 15.3 — HTTPS, администратор, лицензия | 22.20, 22.22 |
| 15.4 — установка и регистрация агентов | 22.23–22.27 |
| 15.5 — управляемое Storage | 22.28–22.29 |
| 15.6 — план GitFlic и запуск копирования | 22.30–22.31 |


На DATA устанавливаем сервер управления, агент Linux и узел хранения; PostgreSQL находится на COD-SRV. Используется версия 18.5.40801. [Инструкция разработчика](https://edunet.au-team.ru/mod/page/view.php?id=1486) — дополнительный источник; внешняя СУБД предусмотрена конкурсным заданием.

**Статус:** сервер управления, внешняя БД, доверенный HTTPS, административная авторизация и установка агента Linux/PostgreSQL на COD-SRV подтверждены. Регистрация COD-SRV подтверждена. Linux-агент PUB установлен. Регистрация PUB подтверждена. Управляемое хранилище Storage создано. План GitFlic применён к PUB; резервное копирование запущено (зафиксирован прогресс 1%). Для учебного прохождения настройка считается выполненной; успешное завершение копирования пока не подтверждено.

### 22.1–22.9. Подготовка DATA

На DATA от root. Если имя уже корректно, не менять его. IP сверить с фактической адресацией.

```bash
clear
hostname -f
uname -r
ip -br a
```

Если имя отличается от требуемого, выполнить `hostnamectl set-hostname data.cod.ssa.prof`. В `/etc/hosts` при необходимости исправить только запись этого узла, сохранив остальные записи. Проверить `hostname -f` и `getent hosts data.cod.ssa.prof`.

```bash
clear
apt-get update
apt-get install -y kernel-source-6.12 kernel-headers-modules-6.12 gcc make kmod-sign mokutil fonts-ttf-ms fonts-ttf-liberation fonts-ttf-dejavu fonts-ttf-PTAstra fonts-ttf-paratype-pt-*
```

Если заголовки не совпадают с ядром, на DATA проверен `update-kernel -y` с последующей перезагрузкой. Перед перезагрузкой убедиться, что на NODE нет работающих гостей или активных операций, использующих iSCSI. После запуска проверить `pvesm status` и `iscsiadm -m session` на NODE.

```bash
clear
uname -r
rpm -q kernel-headers-modules-6.12
ls -ld /lib/modules/$(uname -r)/build/
```

![Совпадение ядра и заголовков](images/module-B/15/data-backup-postreboot-check.png)

Установщик с addons.iso (устройство /dev/sr0 сверить):

```bash
clear
mkdir -p /mnt/addons
mount -o ro /dev/sr0 /mnt/addons
cp /mnt/addons/CyberBackup_18_64-bit.x86_64 /root/
umount /mnt/addons
chmod +x /root/CyberBackup_18_64-bit.x86_64
ls -lh /root/CyberBackup_18_64-bit.x86_64
```

![Установщик](images/module-B/15/data-backup-installer-ready.png)

### 22.10–22.15. Внешняя PostgreSQL

На COD-SRV от root. PostgreSQL 18 уже используется Zabbix, не переинициализировать. Сохранить настройки перед изменением.

```bash
clear
BACKUP="/root/postgresql-backup-$(date +%F-%H%M%S)"
mkdir -m 700 "$BACKUP"
cp -a /var/lib/pgsql/data/{pg_hba.conf,postgresql.conf,postgresql.auto.conf} "$BACKUP/"
rpm -q postgresql18-contrib
runuser -u postgres -- psql
```

Если contrib отсутствует, выйти из psql командой `\q`, установить `apt-get install -y postgresql18-contrib`, затем снова выполнить `runuser -u postgres -- psql`. В psql создать роль (если её ещё нет), пароль взять из задания. SUPERUSER и max_connections=200 — требования установки внешней СУБД; возможность отзыва SUPERUSER после установки не проверена.

```sql
CREATE ROLE backup_user WITH LOGIN CREATEDB;
\password backup_user
ALTER ROLE backup_user WITH SUPERUSER;
ALTER SYSTEM SET listen_addresses = 'localhost,192.168.10.3';
ALTER SYSTEM SET max_connections = 200;
\q
```

![Роль backup_user](images/module-B/15/cod-srv-backup-postgresql-privileges.png)

```bash
clear
HBA=/var/lib/pgsql/data/pg_hba.conf
for ROLE in backup_user cyberprotect; do
    RULE="host all $ROLE 192.168.20.2/32 scram-sha-256"
    grep -qxF "$RULE" "$HBA" || echo "$RULE" >> "$HBA"
done
runuser -u postgres -- psql -c "SELECT line_number,error FROM pg_hba_file_rules WHERE error IS NOT NULL;"
```

При отсутствии ошибок перезапустить PostgreSQL (кратковременный перерыв Zabbix). Служебную роль cyberprotect создаёт установщик.

```bash
clear
systemctl restart postgresql
systemctl is-active postgresql zabbix_pgsql
ss -lntp | grep ':5432'
runuser -u postgres -- psql -c 'SHOW max_connections;'
```

![Прослушивание PostgreSQL и работа Zabbix](images/module-B/15/cod-srv-backup-postgresql-network-check.png)

DATA, root. Если зеркало p11 не работает, исправить его URL, сохранив ветку и проверку подписей. Установить клиент и проверить соединение.

```bash
clear
apt-get update
apt-get install -y postgresql18
psql -h cod-srv.cod.ssa.prof -p 5432 -U backup_user -d postgres -W
```

```sql
SELECT current_user,current_database(),inet_server_addr(),inet_client_addr();
\q
```

![Авторизация в PostgreSQL](images/module-B/15/data-backup-postgresql-auth-check.png)

### 22.16. Установка Кибер Бэкап

DATA, root. Ввод пароля выполнить отдельной командой, не вставлять следующие команды до окончания ввода:

```bash
clear
read -rsp "PostgreSQL password: " PG_PASS
```

Пароль из пункта 15.2. Затем в той же оболочке:

```bash
echo
PGPASSWORD="$PG_PASS" psql -h cod-srv.cod.ssa.prof -p 5432 -U backup_user -d postgres -c 'SELECT current_user,current_database();'
```

При успешной авторизации:

```bash
clear
cd /root
./CyberBackup_18_64-bit.x86_64 \
--auto \
--id=AcronisCentralizedManagementServer,BackupAndRecoveryAgent,StorageServer \
--force-postgres \
--postgres-host=cod-srv.cod.ssa.prof \
--postgres-port=5432 \
--postgres-user=backup_user \
--postgres-password="$PG_PASS" \
--web-server-port=9877 \
--language=ru
unset PG_PASS
```

Пароль не записывать в репозиторий; аргументы процесса могут быть доступны локально во время установки. Установлены компоненты 18.5.40801-1. Установщик сообщил об ошибке завершающего обновления сервера управления, однако пакеты, службы, внешняя СУБД и веб-консоль впоследствии проверены. Не удалять установленный продукт только из-за этого сообщения. Функциональное резервное копирование ещё не проверено.

### 22.17–22.19. Итог установки

DATA:

```bash
clear
systemctl is-active acronis_asm acronis_ams acronis_monitoring_service acronis_storageserver
lsmod | grep snapapi
modinfo snapapi26 | grep -E 'filename|version|vermagic'
ss -lntp 'sport = :9877'
```

COD-SRV:

```bash
clear
runuser -u postgres -- psql -P pager=off -c '\du' -c '\l'
runuser -u postgres -- psql -P pager=off -c "SELECT datname,usename,client_addr,state FROM pg_stat_activity WHERE client_addr='192.168.20.2';"
```

Подтверждены 24 служебные базы с владельцем cyberprotect, подключения DATA и сохранение базы zabbix. snapapi26 2.1.12 загружен для ядра 6.12.120. До настройки TLS браузер предупреждает о штатном сертификате.

![Компоненты и службы](images/module-B/15/data-backup-services-check.png)

![Базы и подключения DATA](images/module-B/15/cod-srv-backup-db-connections.png)

### 22.20. Доверенный HTTPS и перенаправление

DATA, root. Создать ключ и CSR с обязательными атрибутами политики существующего УЦ:

```bash
clear
mkdir -p -m 700 /root/backup-tls
cd /root/backup-tls
umask 077
openssl req -new -newkey rsa:2048 -nodes -sha256 \
-keyout data.key -out data.csr \
-subj '/C=RU/O=PROF/OU=SSA/CN=data.cod.ssa.prof' \
-addext 'subjectAltName=DNS:data.cod.ssa.prof'
openssl req -in data.csr -noout -verify -subject
scp data.csr master@cod-srv.cod.ssa.prof:/home/master/data.csr
```

COD-SRV, root:

```bash
clear
install -m 0644 /home/master/data.csr /etc/openssl/CA/csr/data.csr
cat > /etc/openssl/CA/data-ext.cnf <<'EOF'
[ server_cert ]
basicConstraints = critical, CA:false
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[ alt_names ]
DNS.1 = data.cod.ssa.prof
EOF
openssl ca -config /etc/openssl/CA/openssl.cnf \
-extfile /etc/openssl/CA/data-ext.cnf -extensions server_cert \
-in /etc/openssl/CA/csr/data.csr -out /etc/openssl/CA/certs/data.crt \
-days 365 -md sha256 -notext -batch
openssl verify -CAfile /etc/openssl/CA/certs/ca.crt -purpose sslserver \
-verify_hostname data.cod.ssa.prof /etc/openssl/CA/certs/data.crt
install -o master -g master -m 0644 /etc/openssl/CA/certs/data.crt /home/master/data.crt
install -o master -g master -m 0644 /etc/openssl/CA/certs/ca.crt /home/master/COD-CA.crt
```

DATA:

```bash
clear
cd /root/backup-tls
scp master@cod-srv.cod.ssa.prof:/home/master/data.crt .
scp master@cod-srv.cod.ssa.prof:/home/master/COD-CA.crt .
openssl verify -CAfile COD-CA.crt -purpose sslserver -verify_hostname data.cod.ssa.prof data.crt
openssl x509 -in data.crt -noout -modulus | sha256sum
openssl rsa -in data.key -noout -modulus | sha256sum
```

При совпадении контрольных сумм и результате OK:

```bash
clear
GW=/var/lib/Acronis/ApiGateway
BACKUP="/root/backup-gateway-tls-$(date +%F-%H%M%S)"
mkdir -m 700 "$BACKUP"
cp -a "$GW"/{cert.pem,key.pem,api_gateway.json} "$BACKUP/"
install -o root -g root -m 0600 /root/backup-tls/data.crt "$GW/cert.pem"
install -o root -g root -m 0600 /root/backup-tls/data.key "$GW/key.pem"
sed -i 's|"cert_file": "cert.pem"|"cert_file": "/var/lib/Acronis/ApiGateway/cert.pem"|' "$GW/api_gateway.json"
sed -i 's|"key_file": "key.pem"|"key_file": "/var/lib/Acronis/ApiGateway/key.pem"|' "$GW/api_gateway.json"
sed -i 's/"auto_redirect": false/"auto_redirect": true/' "$GW/api_gateway.json"
python3 -m json.tool "$GW/api_gateway.json" >/dev/null && echo "JSON: OK"
grep -nE 'cert_file|key_file|auto_redirect' "$GW/api_gateway.json"
```

**Обязательное дополнение: доверие к УЦ внутри Кибер Бэкап.** На DATA от root, после проверки сертификата и до начала работы с хранилищем, добавить корневой сертификат существующего УЦ и в системное хранилище, и в собственный набор CA Кибер Бэкап. Без этого ASN не мог получать задачи TaskManager (SSL unable to get local issuer certificate, queue-timeout-expired, HTTP 417). [База знаний производителя](https://kb.cyberprotect.ru/articles/ssl-signed-problem).

```bash
clear
openssl verify -CAfile /root/backup-tls/COD-CA.crt /root/backup-tls/data.crt
install -m 0644 /root/backup-tls/COD-CA.crt /etc/pki/ca-trust/source/anchors/COD-CA.crt
update-ca-trust
```

![Добавление УЦ в ALT Linux](images/module-B/15/data-backup-system-ca-trust.png)

```bash
clear
BUNDLE=/var/lib/Acronis/CurlCaCertificates/cert_bundle.pem
cp -a "$BUNDLE" "$BUNDLE.bak.$(date +%F-%H%M%S)"
if ! openssl verify -CAfile "$BUNDLE" /root/backup-tls/data.crt; then
    printf '\n' >> "$BUNDLE"
    cat /root/backup-tls/COD-CA.crt >> "$BUNDLE"
fi
openssl verify -CAfile "$BUNDLE" /root/backup-tls/data.crt
```

Ожидается OK. Использовать корневой сертификат доверенного УЦ, а не закрытый ключ и не отключение проверки TLS. Если добавление выполнено после запуска служб, при отсутствии активных заданий перезапустить узел хранения:

```bash
clear
systemctl restart acronis_storageserver
systemctl is-active acronis_storageserver
```

![Проверка доверия в Кибер Бэкап](images/module-B/15/data-backup-ca-trust.png)

После добавления CA и перезапуска узла хранения успешно создан Storage (22.28). Отдельно проверить внутреннее доверие к этому же УЦ на агентах PUB и COD-SRV.

На проверенном стенде для применения TLS выполнена полная перезагрузка DATA. Перед перезагрузкой убедиться, что на NODE отсутствуют активные операции с iSCSI и работающие гости, использующие это хранилище; на DATA нет активных заданий резервного копирования. Затем sync и reboot. Не изменять внешний гипервизор.

![Проверка сертификата](images/module-B/15/cod-srv-backup-certificate-verify.png)

![Установка сертификата](images/module-B/15/data-backup-certificate-installed.png)

На COD-ADMIN:

```bash
clear
curl -sS -I --max-time 30 http://data.cod.ssa.prof:9877/
curl -sS -o /dev/null --max-time 30 -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' https://data.cod.ssa.prof:9877/
```

Подтверждены Location: https://data.cod.ssa.prof:9877/, HTTP 302, TLS verify 0 и форма входа Firefox без предупреждения. Проверка выполняется без -k. На NODE после перезагрузки проверить pvesm status и iscsiadm -m session.

![Доверенный HTTPS и HTTP-редирект](images/module-B/15/cod-admin-backup-https-redirect-check.png)

![Форма входа по HTTPS](images/module-B/15/cod-admin-backup-https-final.png)

### 22.22. Администратор

DATA, root:

```bash
clear
getent passwd admin || useradd -m -s /bin/bash admin
passwd admin
id admin
cp -a /etc/security/acronisagent.conf /root/acronisagent.conf.bak
grep -qxF admin /etc/security/acronisagent.conf || echo admin >> /etc/security/acronisagent.conf
cat /etc/security/acronisagent.conf
```

Пароль из задания. Не добавлять admin в wheel только ради доступа к Кибер Бэкап. На COD-ADMIN открыть `https://data.cod.ssa.prof:9877/`, войти под root с системным паролем DATA. Открыть **Настройки → Учётные записи → Организация → Добавить учётную запись → Локальная машина** (Settings → Accounts → Organization → Add account → Local machine), выбрать admin кнопкой «+», назначить роль Administrator («Администратор»), нажать «Добавить». Выйти и войти как admin, используя пароль из задания. Успешный вход подтверждён пользователем стенда 17.12.2026; отдельного снимка консоли после входа пока нет.

![Разрешение входа admin](images/module-B/15/data-backup-admin-pam-config.png)

![Роль администратора в консоли](images/module-B/15/cod-admin-backup-admin-role.png)

#### Лицензирование Кибер Бэкап

После входа в веб-консоль открыть **Настройки → Лицензии**. При наличии конкурсного ключа добавить его. Если ключ не предоставлен и допускается пробный режим, нажать «Запустить пробную версию» и подтвердить бесплатный период 30 дней. Без действующей лицензии план защиты нельзя применить.

![Активация пробной версии](images/module-B/15/backup-trial-license.png)

### 22.23. Агент PostgreSQL на COD-SRV

Сначала на DATA от root предоставить пользователю master копию установщика для передачи на COD-SRV и PUB. Установщик занимает около 1,8 ГБ; проверить свободное место перед копированием. Не передавать закрытые ключи и пароли.

```bash
clear
df -h /home/master
install -o master -g master -m 0755 /root/CyberBackup_18_64-bit.x86_64 /home/master/CyberBackup_18_64-bit.x86_64
ls -lh /home/master/CyberBackup_18_64-bit.x86_64
```

Затем на COD-SRV от root:

```bash
clear
scp master@data.cod.ssa.prof:/home/master/CyberBackup_18_64-bit.x86_64 /root/
chmod +x /root/CyberBackup_18_64-bit.x86_64
uname -r
ls -ld /lib/modules/$(uname -r)/build/
```

На проверенном COD-SRV сохранено ядро 6.12.27-6.12-alt1. Актуальные заголовки p11 не подходили; установлены соответствующие этому ядру подписанные RPM из архива ALT. Если ядро другое и заголовки уже совпадают, этот блок пропустить; не копировать версии вслепую.

```bash
clear
mkdir -p /root/kernel-headers
cd /root/kernel-headers
URL=http://ftp.altlinux.org/pub/distributions/archive/p11/date/2025/05/28/files/x86_64/RPMS
wget -c -T 120 -t 20 "$URL/kernel-headers-6.12-6.12.27-alt1.x86_64.rpm"
wget -c -T 120 -t 20 "$URL/kernel-headers-modules-6.12-6.12.27-alt1.x86_64.rpm"
rpm -K *.rpm
```

Если отсутствует ключ 925e1ff4, импортировать его из установленного доверенного набора ALT Linux:

```bash
clear
gpg --homedir /usr/lib/alt-gpgkeys --armor --export 925e1ff4 > /root/alt-p11-key.asc
if test -s /root/alt-p11-key.asc; then
    rpm --import /root/alt-p11-key.asc
    rpm -K *.rpm
fi
```

Только при успешной проверке обеих подписей:

```bash
clear
cd /root/kernel-headers
rpm -ivh --oldpackage --test kernel-headers-6.12-6.12.27-alt1.x86_64.rpm kernel-headers-modules-6.12-6.12.27-alt1.x86_64.rpm &&
rpm -ivh --oldpackage kernel-headers-6.12-6.12.27-alt1.x86_64.rpm kernel-headers-modules-6.12-6.12.27-alt1.x86_64.rpm
apt-get install -y gcc13 make dkms
gcc --version
ls -l /lib/modules/$(uname -r)/build/Makefile
```

Установить агенты отдельно от регистрации:

```bash
clear
/root/CyberBackup_18_64-bit.x86_64 \
-a \
-i BackupAndRecoveryAgent,PostgreSqlAgentFeature \
--skip-registration
```

Установлены BackupAndRecoveryAgent и PostgreSqlAgentFeature 18.5.40801-1; сборка snapapi26 и file_protector завершена. При --skip-registration предупреждение о незарегистрированном агенте не означает ошибку установки пакетов. Регистрацию выполнить отдельно.

![Установка компонентов агента](images/module-B/15/cod-srv-backup-agent-installed.png)

### 22.24. Регистрация агента COD-SRV

На COD-ADMIN открыть https://data.cod.ssa.prof:9877/ и войти как admin. В разделе **Устройства → Добавить** создать маркер регистрации для admin. Выбрать минимальный срок действия, достаточный для регистрации, и скопировать маркер. Не сохранять его в репозитории и не публиковать на скриншотах.

На COD-SRV от root выполнить:

```bash
clear
read -rsp "Введите маркер регистрации: " TOKEN
```

После ввода маркера выполнить в той же оболочке:

```bash
echo
/usr/lib/Acronis/RegisterAgentTool/RegisterAgent -o register -a data.cod.ssa.prof:9877 --token "$TOKEN"
unset TOKEN
```

Ожидаемый результат: Success, код 200.

![Успешная регистрация COD-SRV](images/module-B/15/cod-srv-backup-agent-registration.png)

В консоли открыть **Устройства → Физические и виртуальные машины**. Убедиться, что отображаются DATA и COD-SRV. Состояние «Без защиты» на этом этапе ожидаемо: план резервного копирования ещё не назначен.

![DATA и COD-SRV зарегистрированы](images/module-B/15/cod-srv-backup-agent-web-online.png)

Установка агента PostgreSQL и регистрация COD-SRV подтверждены.

### 22.25. Подготовка PUB

На PUB от root скопировать установщик:

```bash
clear
scp master@data.cod.ssa.prof:/home/master/CyberBackup_18_64-bit.x86_64 /root/
chmod +x /root/CyberBackup_18_64-bit.x86_64
uname -r
```

На проверенном PUB ядро 6.12.27-6.12-alt1, как на COD-SRV. Для этого ядра используем уже проверенные RPM из 22.23. Для другого ядра подобрать соответствующие заголовки.

На COD-SRV от root:

```bash
clear
mkdir -p /home/master/kernel-headers
cp /root/kernel-headers/kernel-headers-6.12-6.12.27-alt1.x86_64.rpm /root/kernel-headers/kernel-headers-modules-6.12-6.12.27-alt1.x86_64.rpm /home/master/kernel-headers/
chown -R master:master /home/master/kernel-headers
```

На PUB:

```bash
clear
mkdir -p /root/kernel-headers
cd /root/kernel-headers
scp master@cod-srv.cod.ssa.prof:/home/master/kernel-headers/*.rpm .
rpm -K *.rpm
```

При отсутствии ключа выполнить импорт из доверенного набора ALT Linux как в 22.23 и повторить проверку подписей. Только после успешной проверки:

```bash
clear
cd /root/kernel-headers
rpm -ivh --oldpackage kernel-headers-6.12-6.12.27-alt1.x86_64.rpm kernel-headers-modules-6.12-6.12.27-alt1.x86_64.rpm
apt-get update
apt-get install -y gcc13 make dkms
```

Если gcc-13 работает, а gcc сообщает об отсутствии x86_64-alt-linux-gcc, восстановить отсутствующую ссылку как на COD-SRV:

```bash
clear
if [ -x /usr/bin/x86_64-alt-linux-gcc-13 ] && [ ! -e /usr/bin/x86_64-alt-linux-gcc ]; then
    ln -sfn x86_64-alt-linux-gcc-13 /usr/bin/x86_64-alt-linux-gcc
fi
uname -r
gcc --version
ls -ld /lib/modules/$(uname -r)/build/
rpm -qa | grep -E '^kernel-headers'
```

![Готовность ядра и GCC на PUB](images/module-B/15/pub-backup-kernel-ready.png)

### 22.26. Установка Linux-агента на PUB

```bash
clear
/root/CyberBackup_18_64-bit.x86_64 \
-a \
-i BackupAndRecoveryAgent \
--skip-registration
```

Установщик успешно завершил установку модулей snapapi26 и file_protector. Предупреждение о незарегистрированном агенте при --skip-registration ожидаемо.

![Установка агента на PUB](images/module-B/15/pub-backup-agent-installed.png)

```bash
clear
lsmod | grep -E 'snapapi|file_protector'
modinfo snapapi26 | grep -E 'filename|version|vermagic'
systemctl is-active acronis_mms
```

Подтверждены загруженный snapapi26 версии 2.1.12 для ядра 6.12.27-6.12-alt1 и активная acronis_mms. Установка file_protector подтверждена установщиком; его загрузка отдельно не подтверждена.

![Проверка агента PUB](images/module-B/15/pub-backup-agent-services.png)

### 22.27. Регистрация PUB

В веб-консоли Кибер Бэкап создать новый маркер регистрации для admin по 22.24. Не публиковать маркер.

На PUB от root:

```bash
clear
read -rsp "Введите маркер регистрации: " TOKEN
```

После ввода:

```bash
echo
/usr/lib/Acronis/RegisterAgentTool/RegisterAgent -o register -a data.cod.ssa.prof:9877 --token "$TOKEN"
unset TOKEN
```

Подтверждена успешная регистрация: Success, код 200.

![Успешная регистрация PUB](images/module-B/15/pub-backup-agent-registration.png)

В разделе **Устройства → Физические и виртуальные машины** отображаются cod-srv.cod.ssa.prof, data.cod.ssa.prof и pub. Последний отображается коротким именем; при необходимости отдельно сверить hostname и DNS, не удалять зарегистрированное устройство. Состояние «Без защиты» ожидаемо до назначения плана.

![Все три сервера в веб-консоли](images/module-B/15/backup-all-agents-registered.png)

### 22.28. Создание управляемого хранилища Storage

На DATA от root:

```bash
clear
mkdir -p /srv/public/backups
ls -ld /srv/public/backups
df -hT /srv/public/backups
systemctl is-active acronis_storageserver
```

На проверенном стенде каталог находится на системном ext4, свободно около 7 ГБ. Не изменять RAID/iSCSI, предназначенный для NODE. Не устанавливать права 777. Учитывать, что /srv/public используется FTP: исключить несанкционированное чтение резервных копий согласно требованиям задания.

![Каталог для резервных копий](images/module-B/15/data-backup-storage-directory.png)

В веб-консоли **Настройки → Узлы хранения** убедиться, что зарегистрирован data.cod.ssa.prof (192.168.20.2).

![Зарегистрированный узел хранения](images/module-B/15/backup-storage-node-registered.png)

Выбрать узел → **Добавить хранилище** (не «Добавить узел хранения»), либо открыть **Хранилища резервных копий → Добавить хранилище → Узел хранения**.

| Поле | Значение |
|---|---|
| Имя | Storage |
| Узел хранения | data.cod.ssa.prof |
| Адрес | data.cod.ssa.prof |
| Путь (через Обзор) | /srv/public/backups/ |
| Дедупликация | Выкл. |
| Защита паролем | Выкл. |

Нажать «Добавить». Убедиться, что в списке хранилищ отображается Storage типа «Узел хранения» с заданным путём. На стенде подтверждено 6,89 ГБ свободного пространства и 0 байт занято до первого резервного копирования.

![Созданное управляемое Storage](images/module-B/15/backup-storage-created.png)

Если форма возвращается без создания, проверить прежде всего доверие к УЦ по 22.20, а не переустанавливать продукт. Следующий шаг — настройка доверия к УЦ на агентах и создание плана GitFlic.

### 22.29. Доверие к УЦ на COD-SRV и PUB

На COD-SRV от root:

```bash
clear
mkdir -p /root/backup-tls
cp /etc/openssl/CA/certs/ca.crt /root/backup-tls/COD-CA.crt
cp /etc/openssl/CA/certs/data.crt /root/backup-tls/data.crt
```

На PUB от root (публичные сертификаты из 22.20):

```bash
clear
mkdir -p /root/backup-tls
scp master@cod-srv.cod.ssa.prof:/home/master/COD-CA.crt /root/backup-tls/
scp master@cod-srv.cod.ssa.prof:/home/master/data.crt /root/backup-tls/
```

На обоих серверах проверить сертификат, подписанный доверенным УЦ:

```bash
clear
openssl verify -CAfile /root/backup-tls/COD-CA.crt /root/backup-tls/data.crt
```

При результате OK:

```bash
clear
install -m 0644 /root/backup-tls/COD-CA.crt /etc/pki/ca-trust/source/anchors/COD-CA.crt
update-ca-trust
BUNDLE=/var/lib/Acronis/CurlCaCertificates/cert_bundle.pem
cp -a "$BUNDLE" "$BUNDLE.bak.$(date +%F-%H%M%S)"
if ! openssl verify -CAfile "$BUNDLE" /root/backup-tls/data.crt; then
    printf '\n' >> "$BUNDLE"
    cat /root/backup-tls/COD-CA.crt >> "$BUNDLE"
fi
openssl verify -CAfile "$BUNDLE" /root/backup-tls/data.crt
```

![Доверие к УЦ на COD-SRV](images/module-B/15/cod-srv-backup-ca-trust.png)

![Доверие к УЦ на PUB](images/module-B/15/pub-backup-ca-trust.png)

```bash
clear
curl --cacert /var/lib/Acronis/CurlCaCertificates/cert_bundle.pem -I --max-time 60 https://data.cod.ssa.prof:9877/
```

Оба агента получили HTTP 302 без ошибок SSL; проверка TLS не отключалась. Для применения доверия агентом при отсутствии активных заданий перезапустить acronis_mms и проверить статус. Не публиковать заголовки авторизации, nonce или идентификаторы сеансов.

На PUB каталог /var/gitflic/ создан при развёртывании GitFlic 4.12.0 (см. [модуль Д, задание 2](02-module-D.md)).

### 22.30. План резервного копирования GitFlic (15.6)

На COD-ADMIN открыть https://data.cod.ssa.prof:9877/ и войти как admin.

В разделе **Устройства → Физические и виртуальные машины** выбрать `pub` → «Включить защиту». Убедиться, что предупреждение об отсутствии лицензии не отображается.

![Создание плана после активации лицензии](images/module-B/15/backup-plan-license-ready.png)

В новом плане задать:

| Параметр | Значение |
|---|---|
| Название | GitFlic |
| Устройство | pub |
| Выбор данных | Файлы/папки |
| Элементы для резервного копирования | /var/gitflic/ |
| Место сохранения | Storage |
| Расписание (по умолчанию) | Полное еженедельно, инкрементное Пн–Пт в 23:00 |
| Срок хранения (по умолчанию) | Еженедельные 4 недели, ежедневные 7 дней |
| Защита паролем архива | Выкл. (учебный стенд) |
| Active Protection | Выкл. |

При запросе учётных данных для `bsp://data.cod.ssa.prof/Storage` на проверенном стенде подошла учётная запись `root` сервера DATA с её действительным системным паролем. Пароль не публиковать. В рабочей инфраструктуре использовать отдельную учётную запись с минимальными достаточными правами и ограничивать доступ к резервным копиям.

![Параметры плана GitFlic](images/module-B/15/pub-backup-gitflic-plan.png)

Порядок ввода в интерфейсе: нажать на название нового плана и установить **GitFlic**; в «Выбор данных» установить «Файлы/папки»; в «Элементы для резервного копирования» выбрать или ввести `/var/gitflic/` на PUB; в «Место сохранения» выбрать управляемое Storage на DATA; при запросе ввести разрешённые учётные данные хранилища. Нажать «Применить» и дождаться оптимизации и назначения плана.

![Оптимизация плана GitFlic](images/module-B/15/pub-backup-gitflic-plan-applied.png)

### 22.31. Запуск резервного копирования (15.6.1)

В карточке PUB открыть применённый план GitFlic и нажать кнопку запуска. Для первой копии рекомендуется выбрать «Полное», затем «Запустить».

![Резервное копирование PUB запущено](images/module-B/15/pub-backup-gitflic-running.png)

На стенде подтверждён запуск резервного копирования (1%). По решению оператора учебное прохождение продолжается без ожидания завершения; успешность резервной копии не подтверждена. Для итоговой экспертной проверки дождаться статуса успешного завершения и проверить наличие архива в Storage. Восстановление поверх рабочих данных не запускать.

Задание 15: конфигурация выполнена, финальный результат резервного копирования требует проверки.

