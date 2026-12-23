# Модуль Б — Настройка инфраструктуры

6 часов, 50 баллов.

## План решения

1. Базовые параметры
2. BGP и IS-IS
3. Коммутация
4. Оптимальная адресация
5. Сеть COD
6. NAT
7. DNS
8. Kea DHCPv4 и DDNS
9. Синхронизация времени
10. NODE
11. DATA
12. Центр сертификации
13. PostgreSQL и pgAdmin4
14. Zabbix
15. Кибер Бэкап
16. Бережливое производство

Решения будут добавляться после практической проверки.

## Дополнительно: ускорение загрузки пакетов ALT Linux

> **Внимание:** смена зеркала не является обязательным конкурсным заданием. Выполнять только при существенно низкой скорости загрузки или недоступности штатного репозитория. Если штатное зеркало работает нормально, ничего не менять.

После появления доступа в Интернет проверить активные источники:

```bash
apt-repo list
time apt-get update
```

При необходимости прервать медленное обновление Ctrl+C. Подобрать актуальное зеркало по спискам https://mirmon.altlinux.org/p10.html и https://mirmon.altlinux.org/p11.html. Сохранить исходную ветку: COD-ADMIN — p10, ALT Server 11 — p11. Не смешивать ветки.

```bash
cp -a /etc/apt /root/apt-backup-$(date +%F-%H%M%S)
grep -Rn 'ftp.altlinux.org' /etc/apt/sources.list /etc/apt/sources.list.d/
```

Пример замены на зеркало Яндекса (если оно доступно и быстрее; проверить фактический URL в активных источниках):

```bash
find /etc/apt -type f -name '*.list' -exec \
sed -i 's|http://ftp.altlinux.org/pub/distributions/ALTLinux|http://mirror.yandex.ru/altlinux|g' {} +
apt-repo list
time apt-get update
```

Если исходный URL отличается, заменить только соответствующую базовую часть URL вручную, сохранив ветку, архитектуру и компонент. Не отключать проверку подписей, не выполнять dist-upgrade. Доступ к гипервизору не требуется.

На COD-ADMIN наблюдался рост скорости с 19,8 до примерно 200 КБ/с (пиковая скорость); полное обновление после оптимизации заняло 5 мин 48,66 с. Точный выбранный URL в предоставленном итоговом снимке не виден. На других устройствах эффект ещё не измерялся.

При проблемах восстановить сохранённые файлы источников из резервной копии и повторить apt-get update.

## 1. Настройка базовых параметров

### Задание 1.1

> 1.1. Настройте имена устройств в соответствии с топологией:
> 
> 1.1.1. Для всех устройств используйте нижний регистр;
> 
> 1.1.2. На устройствах GW-*, PROVIDER-*, ZSPD-* в качестве доменного имени используйте ssa.prof;
> 
> 1.1.3. На устройствах COD-* в качестве доменного имени используйте cod.ssa.prof;
> 
> 1.1.4. На остальных устройствах использовать доменное имя не требуется.

### Решение — GW-CORE

Открываем консоль GW-CORE (VMID 10002), авторизуемся под root. Проверяем ОС:

```bash
cat /etc/os-release
hostnamectl
```

На стенде подтверждена ALT Server 11.0 (p11). Назначаем имя:

```bash
hostnamectl set-hostname gw-core.ssa.prof
exec bash
```

В фактическом опыте новая оболочка была запущена командой `/bin/bash`; `exec bash` — рекомендуемый эквивалент для обновления приглашения без вложенной оболочки.

Проверяем постоянное имя:

```bash
hostnamectl --static
```

Ожидаем `gw-core.ssa.prof`. На предоставленном снимке подтверждено изменение приглашения на `root@gw-core`; вывод `hostnamectl --static` ещё необходимо зафиксировать.

Проверяем интерфейсы:

```bash
ip -br link
```

| Интерфейс | Мост PVE | Назначение |
|---|---|---|
| ens18 | vmbr0 | Интернет |
| ens19 | vmbr5001 | GW-1 |
| ens20 | vmbr5002 | GW-2 |
| ens21 | vmbr5003 | GW-3 |

Имена интерфейсов подтверждены на реальном стенде. <p align="center">
  <img src="images/module-B/01/hostname-gw-core.png" width="700" />
</p>

На снимке показано назначение имени. Итоговый вывод `hostnamectl --static` ещё необходимо зафиксировать.

#### PROVIDER-SW (VMID 10005)

Назначаем имя устройства:

```bash
hostnamectl set-hostname provider-sw.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `provider-sw.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-provider-sw.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### ZSPD-SW (VMID 10006)

Назначаем имя устройства:

```bash
hostnamectl set-hostname zspd-sw.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `zspd-sw.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-zspd-sw.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### COD-SW-CORE (VMID 10010)

Назначаем имя устройства:

```bash
hostnamectl set-hostname cod-sw-core.cod.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `cod-sw-core.cod.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-cod-sw-core.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### COD-SRV (VMID 10012)

Назначаем имя устройства:

```bash
hostnamectl set-hostname cod-srv.cod.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `cod-srv.cod.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-cod-srv.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### DATA (VMID 10013)

Назначаем имя устройства:

```bash
hostnamectl set-hostname data
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `data`.

<p align="center">
  <img src="images/module-B/01/hostname-data.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### PUB (VMID 10014)

Назначаем имя устройства:

```bash
hostnamectl set-hostname pub
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `pub`.

<p align="center">
  <img src="images/module-B/01/hostname-pub.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

#### COD-ADMIN (VMID 10011)

Открываем терминал, переходим в root командой `su -`. Проверяем версию ОС командой `cat /etc/os-release`. На учебном стенде установлена ALT Workstation 10.1, тогда как задание требует версию 11. Это отличие необходимо учитывать.

Назначаем имя устройства:

```bash
hostnamectl set-hostname cod-admin.cod.ssa.prof
exec bash
```

Проверяем постоянное имя и сетевые интерфейсы:

```bash
hostnamectl --static
ip -br link
```

Ожидаемое имя: `cod-admin.cod.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-cod-admin.png" width="700" />
</p>

Результат настройки имени подтверждается предоставленным снимком учебного стенда.

### Настройка имён маршрутизаторов EcoRouterOS

> На учебном стенде установлена EcoRouterOS Rose (14.01.2026), тогда как в конкурсном задании указана EcoRouterOS-Pesto. Приведённые команды проверены на Rose.

Команда `enable` переводит маршрутизатор в привилегированный режим, `configure terminal` — в режим глобальной конфигурации. `hostname` задаёт короткое имя, `ip domain-name` — домен. Команда `end` возвращает в привилегированный режим, `write memory` сохраняет конфигурацию (сокращённая форма `wr mem` также проверена).

#### GW-1 (VMID 1002)

Открываем консоль маршрутизатора. Назначаем имя и домен:

```text
enable
configure terminal
hostname gw-1
ip domain-name ssa.prof
end
write memory
```

Проверяем результат:

```text
show hostname
show running-config | include domain-name
```

Ожидаемый вывод имени: `gw-1`. Строка домена: `ip domain-name ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-gw-1.png" width="700" />
</p>

На снимке подтверждены имя, домен и выполнение команды сохранения конфигурации без видимых ошибок. Совпадение загрузочной и текущей конфигураций проверим отдельно в задании 16.3.

#### GW-2 (VMID 10001)

Открываем консоль маршрутизатора. Назначаем имя и домен:

```text
enable
configure terminal
hostname gw-2
ip domain-name ssa.prof
end
write memory
```

Проверяем результат:

```text
show hostname
show running-config | include domain-name
```

Ожидаемый вывод имени: `gw-2`. Строка домена: `ip domain-name ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-gw-2.png" width="700" />
</p>

На снимке подтверждены имя, домен и выполнение команды сохранения конфигурации без видимых ошибок. Совпадение загрузочной и текущей конфигураций проверим отдельно в задании 16.3.

#### GW-3 (VMID 10003)

Открываем консоль маршрутизатора. Назначаем имя и домен:

```text
enable
configure terminal
hostname gw-3
ip domain-name ssa.prof
end
write memory
```

Проверяем результат:

```text
show hostname
show running-config | include domain-name
```

Ожидаемый вывод имени: `gw-3`. Строка домена: `ip domain-name ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-gw-3.png" width="700" />
</p>

На снимке подтверждены имя, домен и выполнение команды сохранения конфигурации без видимых ошибок. Совпадение загрузочной и текущей конфигураций проверим отдельно в задании 16.3.

#### COD-GW (VMID 1001)

Открываем консоль маршрутизатора. Назначаем имя и домен:

```text
enable
configure terminal
hostname cod-gw
ip domain-name cod.ssa.prof
end
write memory
```

Проверяем результат:

```text
show hostname
show running-config | include domain-name
```

Ожидаемый вывод имени: `cod-gw`. Строка домена: `ip domain-name cod.ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-cod-gw.png" width="700" />
</p>

На снимке подтверждены имя, домен и выполнение команды сохранения конфигурации без видимых ошибок. Совпадение загрузочной и текущей конфигураций проверим отдельно в задании 16.3.

#### PROVIDER-GW (VMID 10004)

Открываем консоль маршрутизатора. Назначаем имя и домен:

```text
enable
configure terminal
hostname provider-gw
ip domain-name ssa.prof
end
write memory
```

Проверяем результат:

```text
show hostname
show running-config | include domain-name
```

Ожидаемый вывод имени: `provider-gw`. Строка домена: `ip domain-name ssa.prof`.

<p align="center">
  <img src="images/module-B/01/hostname-provider-gw.png" width="700" />
</p>

На снимке подтверждены имя, домен и выполнение команды сохранения конфигурации без видимых ошибок. Совпадение загрузочной и текущей конфигураций проверим отдельно в задании 16.3.

### NODE (VMID 1000)

Используется Альт Виртуализация PVE Edition 11.1 (ветка p11), а не Debian. Настройку имени, сети, административной учётной записи, SSH, NTP и iSCSI выполняйте единожды внутри NODE по этапу 17. Не применяйте инструкции для Debian и не изменяйте внешний гипервизор. На учебном стенде короткое имя — `node`, FQDN — `node.cod.ssa.prof`. При изменении имени сохраняйте фактический IP в `/etc/hosts` до настройки адресации. На действующем кластере или при наличии гостевых ВМ не применяйте процедуру переименования пустого одиночного узла.

## Задание 1.2. Административные учётные записи

> 1.2. На устройствах COD-*, GW-*, PROVIDER-*, ZSPD-SW добавьте административную учетную запись master с паролем P@ssw0rd:
>
> 1.2.1. На устройстве GW-CORE необходимо обеспечить выполнение утилиты sudo без запроса пароля;
>
> 1.2.2. На устройстве COD-SW-CORE и COD-ADMIN необходимо обеспечить выполнение утилиты sudo с запросом пароля;
>
> 1.2.3. На маршрутизаторах EcoRouter сконфигурируйте хранение паролей в защищенном виде.
>
> 1.2.4. На маршрутизаторе COD-GW выполните настройку пароля для enable режима. В качестве пароля используйте P@ssw0rd. В конфигурации пароль должен хранится в виде результата хэш функции.
>
> 1.2.5. На маршрутизаторах GW-1, GW-2 и GW-3 деактивируйте встроенную учетную запись администратора.

### Решение — GW-CORE (VMID 10002)

В консоли от имени root создаём пользователя с домашним каталогом и оболочкой Bash:

```bash
useradd -m -s /bin/bash master
passwd master
```

Дважды вводим пароль из задания. Предупреждение о слабом пароле на учебном стенде допустимо только в рамках заданного конкурсного пароля. Проверяем создание пользователя:

```bash
id master
ls -ld /home/master
```

<p align="center">
  <img src="images/module-B/02/user-gw-core.png" width="700" />
</p>

### Установка sudo

На учебном стенде пакет sudo необходимо скачать и установить из репозиториев ALT Linux. Для этого требуется доступ к репозиториям (Интернет или доступное локальное зеркало).

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
apt-get install -y sudo
rpm -q sudo
```

> **ВАЖНО:** если доступ к репозиториям ещё не настроен, отложите установку sudo и настройку административных полномочий до завершения настройки сетевой связности и доступа в Интернет. Создание локального пользователя можно выполнить заранее. На GW-CORE установка и проверка sudo уже выполнены; на остальных устройствах вернёмся к этому этапу после настройки Интернета.

На ALT Server 11 доступ к исполняемому файлу sudo ограничен группой wheel. Устанавливаем соответствующий режим и добавляем пользователя в группу:

```bash
control sudo wheelonly
usermod -aG wheel master
```

Создаём отдельную конфигурацию:

```bash
EDITOR=nano visudo -f /etc/sudoers.d/master
```

Записываем:

```text
master ALL=(ALL:ALL) NOPASSWD: ALL
```

Правило разрешает master запускать любые команды от имени любого пользователя и группы без запроса пароля. Сохраняем файл. Для проверенной версии ALT требуются права 0400:

```bash
chmod 0400 /etc/sudoers.d/master
```

Если проверка сообщает о неверных правах существующего файла 99-sudopw, исправляем и его (если он существует):

```bash
chmod 0400 /etc/sudoers.d/99-sudopw
```

Проверяем:

```bash
control sudo
id master
cat /etc/sudoers.d/master
visudo -c
```

Все файлы должны иметь статус parsed OK. Предупреждение о неиспользуемом псевдониме WHEEL_USERS не является ошибкой синтаксиса.

Переходим в новую сессию master, чтобы применилось членство в wheel:

```bash
su - master
id
sudo -k
sudo -n whoami
```

Ожидаемый результат последней команды — `root` без запроса пароля. На стенде результат подтверждён.

<p align="center">
  <img src="images/module-B/02/sudo-gw-core.png" width="700" />
</p>

Иллюстрация объединяет фрагменты реальных снимков успешных действий. Порядок команд в тексте оптимизирован по результатам проверки. Возвращаемся в root командой `exit`.

> Если sudo возвращает Permission denied, проверьте `control sudo`, права /usr/bin/sudo и наличие wheel в выводе id после повторного входа. Не меняйте права исполняемого файла вручную.

## Этап 2. Магистральная сеть провайдера (пункты 1.4, 1.5, 2)

### Задание

> 1.4. Настройте адресацию в соответствии с топологией и требованиями пунктов ниже:
>
> 1.4.1. Если в задании не указаны IP адреса для той или иной сети – настройте адресацию на ваше усмотрение.
>
> 1.4.2. В случае настройки адресации на ваше усмотрение не забудьте обеспечить доступ к устройству с использованием системы доменных имен.
>
> 1.4.3. Заказчик не будет заниматься аудитом инфраструктуры, и В СЛУЧАЕ НЕДОСТУПНОСТИ СЕРВИСА ИЛИ УСТРОЙСТВА ПО ДОМЕННОМУ ИМЕНИ, ЕГО ПРОВЕРКА ПРОИЗВЕДЕНА НЕ БУДЕТ.
>
> 1.5. Для доступа в интернет следует получить IP адрес по DHCP на устройстве GW-CORE.
>
> 2. Настройка обмена маршрутной информацией по протоколу BGP между маршрутизаторами GW-*:
>
> 2.1. В качестве ASN используйте 64499 (AS Провайдера);
>
> 2.2. Доступ в Интернет предоставляется через GW-CORE. Маршруты необходимо передавать по iBGP;
>
> 2.3. Используйте dummy/loopback интерфейсы для установления соседства по iBGP;
>
> 2.4. В качестве IGP используйте протокол IS-IS;
>
> 2.4.1. Используйте маршрутизацию в пределах одной зоны;
>
> 2.4.2. Используйте адреса dummy/loopback в качестве System-ID;
>
> 2.5. RID (router-id) BGP должен соответствовать адресу dummy/loopback интерфейса устройства, использующегося для обмена по iBGP;
>
> 2.6. Передавать все маршруты запрещено;
>
> 2.7. GW-1, GW-2 и GW-3 маршрут по умолчанию должны получать по BGP от GW-CORE.

### Решение — GW-CORE (VMID 10002)

Задания объединены для уменьшения количества переключений между устройствами. Пункты 1.2 и 1.3 завершим после организации доступа к репозиториям на остальных устройствах. Имя Ideco настроим после обеспечения доступа к его веб-интерфейсу.

| Интерфейс | Адрес | Назначение |
|---|---|---|
| ens18 | DHCP | Интернет |
| ens19 | 84.212.78.1/27 | GW-1 |
| ens20 | 63.27.18.1/23 | GW-2 |
| ens21 | 34.95.33.1/24 | GW-3 |
| dummy.0 | 44.44.44.44/32 | Loopback, Router-ID |

Выполняем в консоли GW-CORE от root. Сохраняем резервную копию сети и создаём каталоги ETCNet:

```bash
cp -a /etc/net /root/net-backup-$(date +%F-%H%M%S)
mkdir -p /etc/net/ifaces/{ens18,ens19,ens20,ens21,dummy.0}
```

Настраиваем DHCP на внешнем интерфейсе:

```bash
cat > /etc/net/ifaces/ens18/options <<'EOF'
TYPE=eth
BOOTPROTO=dhcp
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
EOF
```

Создаём конфигурацию внутренних интерфейсов:

```bash
for iface in ens19 ens20 ens21; do
cat > /etc/net/ifaces/$iface/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
EOF
done
echo '84.212.78.1/27' > /etc/net/ifaces/ens19/ipv4address
echo '63.27.18.1/23' > /etc/net/ifaces/ens20/ipv4address
echo '34.95.33.1/24' > /etc/net/ifaces/ens21/ipv4address
```

Создаём виртуальный интерфейс dummy.0:

```bash
cat > /etc/net/ifaces/dummy.0/options <<'EOF'
TYPE=dummy
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
EOF
echo '44.44.44.44/32' > /etc/net/ifaces/dummy.0/ipv4address
```

Проверяем файлы:

```bash
for iface in ens18 ens19 ens20 ens21 dummy.0; do
    echo "========== $iface =========="
    cat /etc/net/ifaces/$iface/options
    if [ -f /etc/net/ifaces/$iface/ipv4address ]; then
        cat /etc/net/ifaces/$iface/ipv4address
    fi
done
```

<p align="center"><img src="images/module-B/04/gw-core-network-config.png" width="850" /></p>

Верхний фрагмент иллюстрации содержит восстановленный пример команд; нижний — фактический вывод конфигурации.

Включаем пересылку IPv4 в ETCNet. В проверенной конфигурации строка net.ipv4.ip_forward уже существует:

```bash
sed -i 's/^net\.ipv4\.ip_forward[[:space:]]*=.*/net.ipv4.ip_forward = 1/' /etc/net/sysctl.conf
```

Если строка отсутствует, добавьте её вручную. ETCNet при перезапуске сети применяет этот файл, поэтому одной настройки через /etc/sysctl.d недостаточно при наличии конфликтующего значения. Включаем и перезапускаем сеть:

```bash
systemctl enable network
systemctl restart network
grep 'net.ipv4.ip_forward' /etc/net/sysctl.conf
ip -br a
ip route
sysctl net.ipv4.ip_forward
```

<p align="center"><img src="images/module-B/04/gw-core-network-check.png" width="850" /></p>

Команда sed добавлена в верхнюю часть изображения для пояснения; вывод проверки — оригинальный. После перезапуска IPv4 forwarding равен 1. Адрес и шлюз ens18 получены по DHCP: **не копируйте их из скриншота**, на другом стенде они могут отличаться.

Проверяем Интернет и разрешение имён:

```bash
ping -c 4 77.88.8.8
ping -c 4 ya.ru
```

<p align="center"><img src="images/module-B/04/gw-core-internet.png" width="850" /></p>

На стенде обе проверки прошли с 0% потерь. Устанавливаем FRRouting для реализации IS-IS и BGP:

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
apt-get install -y frr
sed -i 's/^bgpd=no/bgpd=yes/' /etc/frr/daemons
sed -i 's/^isisd=no/isisd=yes/' /etc/frr/daemons
systemctl enable --now frr
systemctl restart frr
rpm -q frr
grep -E '^(bgpd|isisd)=' /etc/frr/daemons
systemctl is-active frr
vtysh -c "show version"
```

<p align="center"><img src="images/module-B/04/gw-core-frr-install.png" width="850" /></p>

Подтверждена версия FRRouting 10.7.0-alt1, служба active, bgpd и isisd включены в файле конфигурации. Динамическая маршрутизация ещё не настроена.

### GW-CORE — настройка IS-IS (пункты 2.4–2.4.2)

Используем одну область 49.0001 и Level-2-only. System-ID получаем из Loopback: дополняем каждый октет до трёх цифр, объединяем и делим на группы по четыре цифры. Например, 44.44.44.44 → 044.044.044.044 → 0440.4404.4044.

| Устройство | Loopback / Router-ID | NET |
|---|---|---|
| GW-CORE | 44.44.44.44 | 49.0001.0440.4404.4044.00 |
| GW-1 | 11.11.11.11 | 49.0001.0110.1101.1011.00 |
| GW-2 | 22.22.22.22 | 49.0001.0220.2202.2022.00 |
| GW-3 | 33.33.33.33 | 49.0001.0330.3303.3033.00 |

Открываем vtysh из оболочки root и выполняем:

```text
configure terminal
router isis ISP
 net 49.0001.0440.4404.4044.00
 is-type level-2-only
 metric-style wide
exit
interface ens19
 ip router isis ISP
 isis network point-to-point
exit
interface ens20
 ip router isis ISP
 isis network point-to-point
exit
interface ens21
 ip router isis ISP
 isis network point-to-point
exit
interface dummy.0
 ip router isis ISP
 isis passive
exit
end
write memory
```

Команда net задаёт область и System-ID; is-type ограничивает процесс уровнем L2; metric-style wide выбирает широкие метрики (в данной версии FRR настройка не отображается явно в running-config). На магистральных интерфейсах используем point-to-point, а dummy.0 анонсируем пассивно. Внешний ens18 не включаем в IS-IS.

<p align="center"><img src="images/module-B/04/gw-core-isis-config.png" width="850" /></p>

Проверяем:

```text
show running-config
show isis interface
show isis neighbor
```

<p align="center"><img src="images/module-B/04/gw-core-isis-check.png" width="850" /></p>

Все четыре интерфейса IS-IS отображаются Up, магистральные — p2p L2. Соседей пока нет: EcoRouterOS ещё не настроены. Конфигурация сохранена в /etc/frr/frr.conf.

### GW-CORE — настройка iBGP (пункты 2.1–2.3, 2.5–2.7)

Используем AS 64499 и dummy/loopback для соседства. На текущем этапе GW-CORE анонсирует только маршрут по умолчанию. Полносвязную схему iBGP завершим на остальных маршрутизаторах. Политику расширим для необходимых PA/PI-сетей после настройки клиентских сегментов.

```text
configure terminal
ip prefix-list DEFAULT-ONLY seq 5 permit 0.0.0.0/0
route-map DEFAULT-OUT permit 10
 match ip address prefix-list DEFAULT-ONLY
exit
router bgp 64499
 bgp router-id 44.44.44.44
 neighbor 11.11.11.11 remote-as 64499
 neighbor 11.11.11.11 update-source dummy.0
 neighbor 22.22.22.22 remote-as 64499
 neighbor 22.22.22.22 update-source dummy.0
 neighbor 33.33.33.33 remote-as 64499
 neighbor 33.33.33.33 update-source dummy.0
 address-family ipv4 unicast
  network 0.0.0.0/0
  neighbor 11.11.11.11 activate
  neighbor 11.11.11.11 next-hop-self
  neighbor 11.11.11.11 route-map DEFAULT-OUT out
  neighbor 22.22.22.22 activate
  neighbor 22.22.22.22 next-hop-self
  neighbor 22.22.22.22 route-map DEFAULT-OUT out
  neighbor 33.33.33.33 activate
  neighbor 33.33.33.33 next-hop-self
  neighbor 33.33.33.33 route-map DEFAULT-OUT out
 exit-address-family
exit
end
write memory
```

Prefix-list DEFAULT-ONLY разрешает только точный префикс 0.0.0.0/0. Route-map DEFAULT-OUT применяет его на выходе к каждому соседу. Update-source задаёт исходный интерфейс TCP-сессии BGP; next-hop-self задаёт локальный следующий узел при соответствующем анонсе. Network вводит существующий маршрут по умолчанию в локальную таблицу BGP; наличие маршрута не гарантирует доступность Интернета.

<p align="center"><img src="images/module-B/04/gw-core-bgp-config.png" width="850" /></p>

Проверяем текущую конфигурацию:

```text
show running-config
```

<p align="center"><img src="images/module-B/04/gw-core-bgp-running-config.png" width="850" /></p>

Проверяем таблицу BGP и соседей:

```text
show bgp ipv4 unicast summary
show bgp ipv4 unicast
```

<p align="center"><img src="images/module-B/04/gw-core-bgp-check.png" width="850" /></p>

Подтверждены AS 64499, Router-ID 44.44.44.44, три настроенных соседа и локальный маршрут 0.0.0.0/0. Состояние всех трёх соседей Connect: сессии пока не установлены. Настройка GW-CORE сохранена; функциональная проверка обмена маршрутами, фильтров и соседства будет проведена после настройки GW-1, GW-2 и GW-3.

### GW-1 (VMID 1002) — адресация и IS-IS

На учебном стенде EcoRouterOS Rose. Перед настройкой проверяем физические порты командой `show port brief`: должны присутствовать два рабочих порта. При необходимости см. [подготовку стенда](00-stand.md).

| Интерфейс | Порт | Адрес | Назначение |
|---|---|---|---|
| CORE | te0 | 84.212.78.10/27 | GW-CORE |
| COD | te1 | 78.23.0.97/29 | COD-GW |
| loopback.0 | — | 11.11.11.11/32 | Router-ID |

Адрес CORE и Loopback предусмотрены топологией; адрес COD выбран при расчёте VLSM для шести полезных адресов (сеть 78.23.0.96/29). COD-GW получит 78.23.0.98/29.

Создаём логические IP-интерфейсы:

```text
enable
configure terminal
interface CORE
 description LINK-TO-GW-CORE
 ip address 84.212.78.10/27
exit
interface COD
 description LINK-TO-COD-GW
 ip address 78.23.0.97/29
exit
interface loopback.0
 ip address 11.11.11.11/32
exit
```

<p align="center"><img src="images/module-B/04/gw-1-network-config.png" width="850" /></p>

Привязываем логические интерфейсы к физическим портам через service-instance. На данном стенде используются te0 и te1; на другом стенде сверяем соответствие портов подключениям.

```text
port te0
 service-instance CORE
  encapsulation untagged
  connect ip interface CORE
 exit
exit
port te1
 service-instance COD
  encapsulation untagged
  connect ip interface COD
 exit
exit
end
write memory
```

Encapsulation untagged выбирает нетегированный трафик. Connect ip interface связывает сервис с логическим L3-интерфейсом.

<p align="center"><img src="images/module-B/04/gw-1-port-config.png" width="850" /></p>

Проверяем:

```text
show port brief
show interface
ping 84.212.78.1
```

<p align="center"><img src="images/module-B/04/gw-1-network-check.png" width="850" /></p>

Связность с GW-CORE подтверждена (3 из 4 ответов при первой проверке). Повторим тест при итоговой проверке. Связность с COD-GW пока не проверена.

Настраиваем IS-IS в общей области 49.0001, L2, широкие метрики. Loopback пассивен, CORE — point-to-point; COD оставляем для OSPF.

```text
configure terminal
router isis ISP
 net 49.0001.0110.1101.1011.00
 is-type level-2-only
 metric-style wide
 passive-interface loopback.0
exit
interface CORE
 ip router isis ISP
 isis circuit-type level-2-only
 isis network point-to-point
exit
interface loopback.0
 ip router isis ISP
exit
end
write memory
```

<p align="center"><img src="images/module-B/04/gw-1-isis-config.png" width="850" /></p>

Проверяем:

```text
show isis interface
show ip route isis
ping 44.44.44.44
```

<p align="center"><img src="images/module-B/04/gw-1-isis-check.png" width="850" /></p>

Подтверждены соседство Level 2 UP с System-ID 0440.4404.4044 и ответы от 44.44.44.44. На снимке таблица IS-IS ещё пуста; повторно проверим её после сходимости. iBGP ещё не настроен.

### GW-1 — настройка iBGP и проверка маршрутизации

В AS 64499 создаём три соседства через loopback.0. От GW-CORE на данном этапе принимаем только маршрут по умолчанию. Позднее политики будут дополнены необходимыми PA/PI-префиксами.

```text
configure terminal
ip prefix-list DEFAULT-ONLY seq 5 permit 0.0.0.0/0
route-map DEFAULT-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
exit
router bgp 64499
 bgp router-id 11.11.11.11
 neighbor 44.44.44.44 remote-as 64499
 neighbor 44.44.44.44 update-source loopback.0
 neighbor 44.44.44.44 route-map DEFAULT-IN in
 neighbor 22.22.22.22 remote-as 64499
 neighbor 22.22.22.22 update-source loopback.0
 neighbor 33.33.33.33 remote-as 64499
 neighbor 33.33.33.33 update-source loopback.0
exit
end
write memory
```

Prefix-list разрешает точный префикс 0.0.0.0/0; route-map применяет фильтр к входящим анонсам GW-CORE. Update-source задаёт исходный Loopback для TCP-сессии.

<p align="center"><img src="images/module-B/04/gw-1-bgp-config.png" width="850" /></p>

Проверяем BGP:

```text
show ip bgp summary
show ip bgp
show ip route bgp
```

<p align="center"><img src="images/module-B/04/gw-1-bgp-check.png" width="850" /></p>

Установлена одна сессия с 44.44.44.44; получен один префикс. Остальные соседи ожидают настройки.

```text
show ip route
show ip route isis
ping 44.44.44.44
```

<p align="center"><img src="images/module-B/04/gw-1-routing-check.png" width="850" /></p>

Маршрут B* 0.0.0.0/0 [200/0] через 44.44.44.44 установлен в RIB, рекурсивный следующий узел — 84.212.78.1. Маршрут до 44.44.44.44/32 получен по IS-IS L2. Проверка ICMP: два ответа, 0% потерь.

На GW-CORE в vtysh проверяем:

```text
show isis neighbor
show ip route isis
show bgp ipv4 unicast summary
show bgp ipv4 unicast neighbors 11.11.11.11 advertised-routes
```

<p align="center"><img src="images/module-B/04/gw-core-gw-1-neighbor-check.png" width="850" /></p>

Подтверждены соседство IS-IS UP, маршрут 11.11.11.11/32 и установленная BGP-сессия. GW-CORE анонсирует GW-1 ровно один маршрут — 0.0.0.0/0. На одном снимке наблюдались кратковременные изменения состояния te0; стабильность проверим после настройки всей магистрали. NAT ещё не настроен.

### GW-2 (VMID 10001) — адресация, IS-IS и iBGP

| Интерфейс | Порт | Адрес | Назначение |
|---|---|---|---|
| CORE | te0 | 63.27.18.57/23 | GW-CORE, untagged |
| ZSPD | te1 | 78.23.0.65/27 | VLAN 17, ZSPD-SW |
| loopback.0 | — | 22.22.22.22/32 | Router-ID |

Проверяем физические порты. Создаём логические интерфейсы, назначаем адреса и привязываем их через service-instance. На клиентском порту encapsulation dot1q выбирает VLAN, rewrite pop 1 удаляет один тег при входе (обратная операция выполняется симметрично). Коммутацию на стороне коммутатора проверим отдельно.

```text
enable
show port brief
configure terminal
interface CORE
 description LINK-TO-GW-CORE
 ip address 63.27.18.57/23
exit
interface ZSPD
 description LINK-TO-ZSPD-SW
 ip address 78.23.0.65/27
exit
interface loopback.0
 ip address 22.22.22.22/32
exit
port te0
 service-instance CORE
  encapsulation untagged
  connect ip interface CORE
 exit
exit
port te1
 service-instance ZSPD
  encapsulation dot1q 17
  rewrite pop 1
  connect ip interface ZSPD
 exit
exit
end
write memory
```

<p align="center"><img src="images/module-B/04/gw-2-network-config.png" width="850" /></p>

Проверяем адресацию и связность:

```text
show interface
ping 63.27.18.1
```

<p align="center"><img src="images/module-B/04/gw-2-network-check.png" width="850" /></p>

Настраиваем IS-IS L2 в области 49.0001, пассивный Loopback, point-to-point на CORE. Клиентский интерфейс не включаем в IS-IS. Затем создаём три iBGP-соседства в AS 64499 через Loopback, ограничивая входящие анонсы GW-CORE точным префиксом 0.0.0.0/0.

```text
configure terminal
router isis ISP
 net 49.0001.0220.2202.2022.00
 is-type level-2-only
 metric-style wide
 passive-interface loopback.0
exit
interface CORE
 ip router isis ISP
 isis circuit-type level-2-only
 isis network point-to-point
exit
interface loopback.0
 ip router isis ISP
exit
ip prefix-list DEFAULT-ONLY seq 5 permit 0.0.0.0/0
route-map DEFAULT-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
exit
router bgp 64499
 bgp router-id 22.22.22.22
 neighbor 44.44.44.44 remote-as 64499
 neighbor 44.44.44.44 update-source loopback.0
 neighbor 44.44.44.44 route-map DEFAULT-IN in
 neighbor 11.11.11.11 remote-as 64499
 neighbor 11.11.11.11 update-source loopback.0
 neighbor 33.33.33.33 remote-as 64499
 neighbor 33.33.33.33 update-source loopback.0
exit
end
write memory
```

<p align="center"><img src="images/module-B/04/gw-2-routing-config.png" width="850" /></p>

Проверяем после сходимости протоколов:

```text
show isis neighbor
show ip route isis
show ip bgp summary
show ip bgp
show ip route bgp
```

<p align="center"><img src="images/module-B/04/gw-2-routing-check.png" width="850" /></p>

На снимке первоначальные проверки выполнены до установления BGP-сессий; последующие сообщения UP подтверждают их установление с GW-1 и GW-CORE. Для итоговой проверки повторите show ip bgp summary и show ip route bgp: ожидаются три установленные сессии и маршрут 0.0.0.0/0 через 44.44.44.44. Получение и установка default route подтверждены итоговой проверкой ниже.

### GW-3 (VMID 10003) — адресация, IS-IS и iBGP

| Интерфейс | Порт | Адрес | Назначение |
|---|---|---|---|
| CORE | te0 | 34.95.33.229/24 | GW-CORE, untagged |
| PROVIDER | te1 | 78.23.0.1/26 | VLAN 25, PROVIDER-SW |
| loopback.0 | — | 33.33.33.33/32 | Router-ID |

Проверяем физические порты. Создаём логические интерфейсы, назначаем адреса и привязываем их через service-instance. На клиентском порту encapsulation dot1q выбирает VLAN, rewrite pop 1 удаляет один тег при входе (обратная операция выполняется симметрично). Коммутацию на стороне коммутатора проверим отдельно.

```text
enable
show port brief
configure terminal
interface CORE
 description LINK-TO-GW-CORE
 ip address 34.95.33.229/24
exit
interface PROVIDER
 description LINK-TO-PROVIDER-SW
 ip address 78.23.0.1/26
exit
interface loopback.0
 ip address 33.33.33.33/32
exit
port te0
 service-instance CORE
  encapsulation untagged
  connect ip interface CORE
 exit
exit
port te1
 service-instance PROVIDER
  encapsulation dot1q 25
  rewrite pop 1
  connect ip interface PROVIDER
 exit
exit
end
write memory
```

<p align="center"><img src="images/module-B/04/gw-3-network-config.png" width="850" /></p>

Проверяем адресацию и связность:

```text
show interface
ping 34.95.33.1
```

<p align="center"><img src="images/module-B/04/gw-3-network-check.png" width="850" /></p>

Настраиваем IS-IS L2 в области 49.0001, пассивный Loopback, point-to-point на CORE. Клиентский интерфейс не включаем в IS-IS. Затем создаём три iBGP-соседства в AS 64499 через Loopback, ограничивая входящие анонсы GW-CORE точным префиксом 0.0.0.0/0.

```text
configure terminal
router isis ISP
 net 49.0001.0330.3303.3033.00
 is-type level-2-only
 metric-style wide
 passive-interface loopback.0
exit
interface CORE
 ip router isis ISP
 isis circuit-type level-2-only
 isis network point-to-point
exit
interface loopback.0
 ip router isis ISP
exit
ip prefix-list DEFAULT-ONLY seq 5 permit 0.0.0.0/0
route-map DEFAULT-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
exit
router bgp 64499
 bgp router-id 33.33.33.33
 neighbor 44.44.44.44 remote-as 64499
 neighbor 44.44.44.44 update-source loopback.0
 neighbor 44.44.44.44 route-map DEFAULT-IN in
 neighbor 11.11.11.11 remote-as 64499
 neighbor 11.11.11.11 update-source loopback.0
 neighbor 22.22.22.22 remote-as 64499
 neighbor 22.22.22.22 update-source loopback.0
exit
end
write memory
```

<p align="center"><img src="images/module-B/04/gw-3-routing-config.png" width="850" /></p>

Проверяем после сходимости протоколов:

```text
show isis neighbor
show ip route isis
show ip bgp summary
show ip bgp
show ip route bgp
```

<p align="center"><img src="images/module-B/04/gw-3-routing-check.png" width="850" /></p>

На снимке первоначальные проверки выполнены до установления BGP-сессий; последующие сообщения UP подтверждают их установление с GW-1, GW-2 и GW-CORE. Для итоговой проверки повторите show ip bgp summary и show ip route bgp: ожидаются три установленные сессии и маршрут 0.0.0.0/0 через 44.44.44.44. Получение и установка default route подтверждены итоговой проверкой ниже.

### Итоговая проверка магистрали на GW-CORE

В vtysh выполняем:

```text
show isis neighbor
show ip route isis
show bgp ipv4 unicast summary
show bgp ipv4 unicast
```

<p align="center"><img src="images/module-B/04/gw-core-backbone-check.png" width="850" /></p>

Подтверждены три IS-IS-соседа L2 Up, три маршрута до Loopback соседей, три установленные iBGP-сессии и один отправленный префикс каждому соседу. По сообщениям EcoRouterOS подтверждено установление остальных трёх сессий Full Mesh. Неактивные IS-IS-маршруты к непосредственно подключённым сетям нормальны: предпочтительны connected-маршруты. Установка default route на GW-2 и GW-3 подтверждена итоговыми снимками ниже. NAT, клиентские PA/PI-анонсы и проверка VLAN остаются на последующие этапы.

### Завершение задания 2 — итоговая проверка GW-2 и GW-3

На каждом маршрутизаторе выполняем:

```text
show ip bgp summary
show ip route bgp
```

GW-2:

<p align="center"><img src="images/module-B/04/gw-2-bgp-final.png" width="850" /></p>

GW-3:

<p align="center"><img src="images/module-B/04/gw-3-bgp-final.png" width="850" /></p>

| Устройство | BGP Next Hop | Рекурсивный следующий узел |
|---|---|---|
| GW-1 | 44.44.44.44 | 84.212.78.1 |
| GW-2 | 44.44.44.44 | 63.27.18.1 |
| GW-3 | 44.44.44.44 | 34.95.33.1 |

На GW-2 и GW-3 подтверждены три Established-сессии на каждом и установленный маршрут B* 0.0.0.0/0 [200/0]. Все шесть уникальных iBGP-сессий подтверждены на этапе проверки. Пункт 2.7 выполнен; задание 2 закрыто для текущей магистральной конфигурации. При последующем добавлении клиентских префиксов повторно проверим фильтры. На GW-3 зафиксировано кратковременное переключение клиентского te1 DOWN/UP; проверка клиентского сегмента ещё предстоит. Доступ в Интернет клиентских сетей не подтверждён, NAT ещё не настроен.

## Этап 5. PA-маршрутизация и NAT (пункты 4, 6)

### Задание

> 4. Настройка оптимальной адресации для клиентских маршрутизаторов и хостов из PA-диапазона 78.23.0.0/24 с учётом максимального количества полезных IPv4-адресов:
> 4.1. COD-GW – 6 адресов;
> 4.2. ZSPD-FW – 30 адресов;
> 4.3. PROVIDER-GW - 62 адреса.
>
> 6. Настройка технологии трансляции адресов на устройствах:
> 6.1. На GW-CORE обеспечьте трансляцию PA-диапазона 78.23.0.0/16 и PI-диапазона 212.78.93.0/24 для предоставления доступа в сеть Интернет;
> 6.2. Использование технологии допускается только на COD-GW и GW-CORE;

Участник работает внутри предоставленных ВМ; изменять конфигурацию гипервизора нельзя. Для адресации используем /24, для NAT — /16 согласно заданию.

| Сегмент | Сеть | Полезных адресов | Шлюз |
|---|---|---:|---|
| COD | 78.23.0.96/29 | 6 | 78.23.0.97 |
| ZSPD | 78.23.0.64/27 | 30 | 78.23.0.65 |
| PROVIDER | 78.23.0.0/26 | 62 | 78.23.0.1 |

### GW-1: анонс PA

Prefix-list разрешает только точный локальный префикс, route-map ограничивает исходящие анонсы; network вводит сеть в BGP.

```text
enable
configure terminal
ip prefix-list PA-OUT seq 5 permit 78.23.0.96/29
route-map PA-OUT permit 10
 match ip address prefix-list PA-OUT
exit
router bgp 64499
 network 78.23.0.96/29
 neighbor 44.44.44.44 route-map PA-OUT out
 neighbor 22.22.22.22 route-map PA-OUT out
 neighbor 33.33.33.33 route-map PA-OUT out
exit
end
write memory
show ip bgp
show ip prefix-list PA-OUT
```

<p align="center"><img src="images/module-B/06/gw-1-pa-bgp.png" width="850" /></p>

### GW-2: анонс PA

Prefix-list разрешает только точный локальный префикс, route-map ограничивает исходящие анонсы; network вводит сеть в BGP.

```text
enable
configure terminal
ip prefix-list PA-OUT seq 5 permit 78.23.0.64/27
route-map PA-OUT permit 10
 match ip address prefix-list PA-OUT
exit
router bgp 64499
 network 78.23.0.64/27
 neighbor 44.44.44.44 route-map PA-OUT out
 neighbor 11.11.11.11 route-map PA-OUT out
 neighbor 33.33.33.33 route-map PA-OUT out
exit
end
write memory
show ip bgp
show ip prefix-list PA-OUT
```

<p align="center"><img src="images/module-B/06/gw-2-pa-bgp.png" width="850" /></p>

### GW-3: анонс PA

Prefix-list разрешает только точный локальный префикс, route-map ограничивает исходящие анонсы; network вводит сеть в BGP.

```text
enable
configure terminal
ip prefix-list PA-OUT seq 5 permit 78.23.0.0/26
route-map PA-OUT permit 10
 match ip address prefix-list PA-OUT
exit
router bgp 64499
 network 78.23.0.0/26
 neighbor 44.44.44.44 route-map PA-OUT out
 neighbor 11.11.11.11 route-map PA-OUT out
 neighbor 22.22.22.22 route-map PA-OUT out
exit
end
write memory
show ip bgp
show ip prefix-list PA-OUT
```

<p align="center"><img src="images/module-B/06/gw-3-pa-bgp.png" width="850" /></p>

### GW-CORE: входящие фильтры

В vtysh разрешаем от каждого соседа только его PA-сеть. Фильтр DEFAULT-OUT сохраняем.

```text
configure terminal
ip prefix-list GW1-IN seq 5 permit 78.23.0.96/29
ip prefix-list GW2-IN seq 5 permit 78.23.0.64/27
ip prefix-list GW3-IN seq 5 permit 78.23.0.0/26
router bgp 64499
 address-family ipv4 unicast
  neighbor 11.11.11.11 prefix-list GW1-IN in
  neighbor 22.22.22.22 prefix-list GW2-IN in
  neighbor 33.33.33.33 prefix-list GW3-IN in
 exit-address-family
exit
end
write memory
```

<p align="center"><img src="images/module-B/06/gw-core-pa-bgp-config.png" width="850" /></p>


Мягко обновляем входящие маршруты и проверяем RIB:

```text
clear bgp ipv4 unicast 11.11.11.11 soft in
clear bgp ipv4 unicast 22.22.22.22 soft in
clear bgp ipv4 unicast 33.33.33.33 soft in
show bgp ipv4 unicast summary
show bgp ipv4 unicast
show ip route bgp
```

<p align="center"><img src="images/module-B/06/gw-core-pa-bgp-check.png" width="850" /></p>


Получены три PA-префикса, по одному от каждого соседа. Позднее расширим фильтры для PI и необходимых OSPF-маршрутов.

### GW-CORE: NAT через nftables

Выходим из vtysh. Выполняем от root:

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
apt-get install -y nftables
nft list ruleset
systemctl cat nftables
```

<p align="center"><img src="images/module-B/06/gw-core-nftables-service.png" width="850" /></p>


На данном стенде исходный ruleset пуст, служба использует /etc/nftables/nftables.nft. Создаём отдельную таблицу NAT. Masquerade использует текущий DHCP-адрес ens18; правила ограничены исходящим внешним интерфейсом.

```bash
mkdir -p /etc/nftables
cat > /etc/nftables/ssa-nat.nft <<'EOF'
table ip ssa_nat {
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;
        oifname "ens18" ip saddr 78.23.0.0/16 counter masquerade
        oifname "ens18" ip saddr 212.78.93.0/24 counter masquerade
    }
}
EOF
nft -c -f /etc/nftables/ssa-nat.nft
nft -f /etc/nftables/ssa-nat.nft
cat /etc/nftables/ssa-nat.nft
nft list table ip ssa_nat
sysctl net.ipv4.ip_forward
```

<p align="center"><img src="images/module-B/06/gw-core-nat-config.png" width="850" /></p>


### ZSPD-SW: временный VLAN для установки пакетов

Создаём внутри гостевой ОС временный VLAN 17, без изменений PVE. IP 78.23.0.67 выбран для управления ZSPD-SW. Позднее переносим его в OVS.

```bash
ip link set ens18 up
ip link add link ens18 name ens18.17 type vlan id 17
ip link set ens18.17 up
ip address add 78.23.0.67/27 dev ens18.17
ip route replace default via 78.23.0.65
ip -br a
ip route
ping -c 4 78.23.0.65
ping -c 4 44.44.44.44
```

<p align="center"><img src="images/module-B/06/zspd-sw-vlan-check.png" width="850" /></p>


До внешнего теста счётчики NAT нулевые:

<p align="center"><img src="images/module-B/06/gw-core-nat-before-test.png" width="850" /></p>


На ZSPD-SW проверяем внешний адрес:

```bash
ping -c 4 77.88.8.8
```

<p align="center"><img src="images/module-B/06/zspd-sw-internet-check.png" width="850" /></p>


На GW-CORE:

```bash
nft list table ip ssa_nat
```

<p align="center"><img src="images/module-B/06/gw-core-nat-check.png" width="850" /></p>


Получены 3 ответа из 3; счётчик PA увеличился. NAT-цепочка обрабатывает первый пакет отслеживаемого соединения, поэтому счётчик не обязан совпадать с числом ICMP-пакетов.

### Постоянная загрузка NAT

Сохраняем резервную копию и проверяем основной файл. На исходном стенде других действующих правил не было. Если имеются сторонние правила, сначала обеспечьте их сохранение: перезапуск службы может очистить весь ruleset.

```bash
cp -a /etc/nftables/nftables.nft /root/nftables.nft.bak
cat /etc/nftables/nftables.nft
```

Если файл ещё не включает ssa-nat.nft напрямую или через маску, добавляем include один раз:

```bash
echo 'include "/etc/nftables/ssa-nat.nft"' >> /etc/nftables/nftables.nft
nft -c -f /etc/nftables/nftables.nft
```

Только при успешной проверке:

```bash
nft delete table ip ssa_nat
systemctl enable nftables
systemctl restart nftables
```

<p align="center"><img src="images/module-B/06/gw-core-nat-persistent-config.png" width="850" /></p>


```bash
cat /etc/nftables/nftables.nft
systemctl is-enabled nftables
systemctl is-active nftables
nft list table ip ssa_nat
```

<p align="center"><img src="images/module-B/06/gw-core-nat-persistent.png" width="850" /></p>


После перезапуска службы пользователь подтвердил повторный успешный ping 77.88.8.8 с ZSPD-SW. Правила загружаются службой, автозагрузка включена. Полная перезагрузка ОС и NAT PI-диапазона ещё не проверены. DNS, постоянная коммутация и NAT на COD-GW остаются открытыми задачами.

## Этап 6. Инфраструктурные сервисы GW-CORE

### 6.1. DNS (пункт 7.1)

> 7.1. Настройте GW-CORE в качестве DNS сервера:
> 7.1.1. DNS сервер должен быть доступен только по адресам 127.0.0.1 и dummy/loopback интерфейса;
> 7.1.2. DNS-сервер должен обслуживать зону ssa.prof:
> 7.1.2.1. Обеспечьте определение имён в соответствии с таблицей 8.
> 7.1.3. В качестве DNS сервера пересылки используйте 77.88.8.8;
> 7.1.4. Все устройства, где требуется выход Интернет и нет особых требований, должны использовать данный сервер в качестве основного DNS.

На GW-CORE от root устанавливаем пакеты сразу для DNS, NTP и SSH:

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
apt-get install -y bind bind-utils chrony openssh-server
rpm -q bind bind-utils chrony openssh-server
```

<p align="center"><img src="images/module-B/07/gw-core-services-install.png" width="850" /></p>


Сохраняем конфигурацию и изучаем исходные файлы:

```bash
cp -a /etc/bind /root/bind-backup-$(date +%F-%H%M%S)
ls -l /etc/bind/
cat /etc/named.conf
cat /etc/bind/options.conf
cat /etc/bind/local.conf
control bind-chroot
nano /etc/bind/options.conf
```

В существующем блоке options заменяем соответствующие директивы (не дублируем их, остальные параметры сохраняем):

```text
listen-on { 127.0.0.1; 44.44.44.44; };
listen-on-v6 { none; };
recursion yes;
forward only;
forwarders { 77.88.8.8; };
allow-query { any; };
allow-recursion {
    localhost;
    78.23.0.0/16;
    212.78.93.0/24;
    192.168.10.0/24;
    192.168.20.0/24;
    84.212.78.0/27;
    63.27.18.0/23;
    34.95.33.0/24;
    11.11.11.11;
    22.22.22.22;
    33.33.33.33;
    55.55.55.55;
};
```

<p align="center"><img src="images/module-B/07/gw-core-dns-options.png" width="850" /></p>


listen-on ограничивает адреса прослушивания, forward only направляет внешние запросы указанному серверу, allow-recursion ограничивает рекурсию конкурсными сетями. При изменении плана адресации актуализируем ACL.

### Создание зоны ssa.prof

```bash
grep -E 'directory' /etc/bind/options.conf
ls -ld /var/lib/bind/zone
cat > /var/lib/bind/zone/ssa.prof <<'EOF'
$TTL 86400
@ IN SOA gw-core.ssa.prof. root.ssa.prof. (
    2026121001
    3600
    1800
    604800
    86400
)
@           IN NS gw-core.ssa.prof.
gw-core     IN A 44.44.44.44
gw-1        IN A 11.11.11.11
gw-2        IN A 22.22.22.22
gw-3        IN A 33.33.33.33
cod-gw      IN A 55.55.55.55
provider-gw IN A 78.23.0.2
provider-sw IN A 78.23.0.3
zspd-fw     IN A 78.23.0.66
zspd-sw     IN A 78.23.0.67
pub         IN A 212.78.93.2
EOF
cat >> /etc/bind/local.conf <<'EOF'

zone "ssa.prof" {
    type master;
    file "ssa.prof";
    allow-update { none; };
};
EOF
```

<p align="center"><img src="images/module-B/07/gw-core-dns-zone.png" width="850" /></p>


Записи для ещё не настроенных устройств соответствуют плану адресации, но не подтверждают их доступность. При изменении адресов обновляем записи и увеличиваем serial SOA.

### Проверка конфигурации и устранение ошибки RNDC

```bash
named-checkconf
named-checkzone ssa.prof /var/lib/bind/zone/ssa.prof
```

<p align="center"><img src="images/module-B/07/gw-core-dns-rndc-error.png" width="850" /></p>


На исходном стенде зона прошла проверку, но named-checkconf сообщил, что rndc-key должен содержать secret и algorithm. При такой ошибке генерируем новый ключ:

```bash
cp -a /etc/bind/rndc.key /root/rndc.key.bak
rndc-confgen -a -c /etc/bind/rndc.key
chown root:named /etc/bind/rndc.key
chmod 640 /etc/bind/rndc.key
named-checkconf
```

<p align="center"><img src="images/module-B/07/gw-core-dns-rndc-fix.png" width="850" /></p>


Содержимое секретного ключа в отчёт не включаем. Если ключ уже исправен, повторная генерация не нужна.

Проверяем расположение зоны и chroot:

```bash
ls -ld /etc/bind/zone /var/lib/bind/zone
readlink -f /etc/bind/zone
control bind-chroot
ls -l /etc/bind/zone/ssa.prof
named-checkconf -z
```

<p align="center"><img src="images/module-B/07/gw-core-dns-chroot-check.png" width="850" /></p>


На ALT Server 11 /etc/bind/zone — символическая ссылка на /var/lib/bind/zone; chroot включён, зона загружается. Менять directory не требуется.

### Запуск и проверка BIND

Только после успешной проверки:

```bash
systemctl enable --now bind
systemctl restart bind
systemctl is-active bind
systemctl is-enabled bind
ss -lntup | grep ':53'
rndc status
```

<p align="center"><img src="images/module-B/07/gw-core-dns-service.png" width="850" /></p>


BIND active и enabled, TCP/UDP 53 прослушиваются только на 127.0.0.1 и 44.44.44.44. RNDC сообщает, что сервер работает.

```bash
dig @127.0.0.1 gw-core.ssa.prof +short
dig @44.44.44.44 gw-1.ssa.prof +short
dig @44.44.44.44 gw-2.ssa.prof +short
dig @44.44.44.44 gw-3.ssa.prof +short
dig @44.44.44.44 zspd-sw.ssa.prof +short
dig @44.44.44.44 ya.ru +short
```

<p align="center"><img src="images/module-B/07/gw-core-dns-check.png" width="850" /></p>


Локальные записи и внешнее разрешение проверены на GW-CORE. Пункты 7.1.1–7.1.3 настроены; проверка DNS с удалённого клиента и назначение DNS остальным устройствам (7.1.4) предстоят. NTP и SSH пока не настроены, пакеты установлены.

### 6.2. NTP на GW-CORE (пункт 9.1)

> 9.1. В качестве сервера времени должен выступать GW-CORE
> 9.1.1. Используйте стратум 5;
> 9.1.2. Используйте 127.0.0.1 в качестве внешнего сервера синхронизации времени;
> 9.1.3. Используйте московский часовой пояс.

Пакет chrony уже установлен на этапе DNS. От root на GW-CORE:

```bash
timedatectl set-timezone Europe/Moscow
timedatectl
```

<p align="center"><img src="images/module-B/09/gw-core-ntp-timezone.png" width="850" /></p>


Сохраняем исходную конфигурацию, включаем серверный режим ALT и отключаем штатные внешние источники:

```bash
cp -a /etc/chrony.conf /root/chrony.conf.bak
control chrony server
sed -i -E 's/^[[:space:]]*(pool|server|peer)[[:space:]]/#&/' /etc/chrony.conf
nano /etc/chrony.conf
```

Добавляем или заменяем соответствующие директивы, остальные штатные параметры сохраняем:

```text
server 127.0.0.1
local stratum 5
allow 78.23.0.0/16
allow 212.78.93.0/24
allow 192.168.10.0/24
allow 192.168.20.0/24
allow 84.212.78.0/27
allow 63.27.18.0/23
allow 34.95.33.0/24
allow 11.11.11.11
allow 22.22.22.22
allow 33.33.33.33
allow 55.55.55.55
```

<p align="center"><img src="images/module-B/09/gw-core-ntp-config-edit.png" width="850" /></p>


```bash
control chrony
grep -Ev '^#|^$' /etc/chrony.conf
```

<p align="center"><img src="images/module-B/09/gw-core-ntp-config.png" width="850" /></p>


На промежуточном скриншоте видна штатная директива allow all; она будет удалена ниже для ограничения доступа.

```bash
systemctl enable --now chronyd
systemctl restart chronyd
systemctl is-active chronyd
systemctl is-enabled chronyd
timedatectl
chronyc tracking
chronyc sources -v
ss -lunp | grep ':123'
```

<p align="center"><img src="images/module-B/09/gw-core-ntp-check.png" width="850" /></p>


Служба active и enabled, часовой пояс Europe/Moscow, Stratum 5, Leap status Normal. Reference ID 7F7F0101 указывает на локальный режим. Адрес 127.0.0.1 указан по заданию, но не является независимым источником времени; local stratum 5 позволяет обслуживать клиентов автономно. System clock synchronized: no и недоступный localhost в sources не означают отказ локального NTP-сервера.

Удаляем избыточную директиву и повторно проверяем:

```bash
sed -i -E '/^[[:space:]]*allow[[:space:]]+all[[:space:]]*$/d' /etc/chrony.conf
systemctl restart chronyd
grep -Ev '^#|^$' /etc/chrony.conf
chronyc tracking
```

<p align="center"><img src="images/module-B/09/gw-core-ntp-final.png" width="850" /></p>


Stratum 5 сохранён после изменения конфигурации. При изменении плана адресации актуализируем allow. Проверка синхронизации удалённого клиента предстоит.

### 6.3. SSH на GW-CORE (часть пункта 1.3)

Пользователь master и sudo без пароля уже настроены. Проверяем SSH:

```bash
systemctl enable --now sshd
sshd -t
sshd -T | grep -E '^(passwordauthentication|permitrootlogin|port|allowusers)'
ssh master@44.44.44.44
```

При первом подключении проверяем отпечаток ключа сервера, подтверждаем его и вводим пароль master. В SSH-сессии:

```bash
whoami
sudo -n whoami
hostname -f
exit
```

<p align="center"><img src="images/module-B/09/gw-core-ssh-check.png" width="850" /></p>


Подтверждены парольная аутентификация master, sudo без пароля и имя gw-core.ssa.prof. На стенде PermitRootLogin without-password оставлен без изменений: вход root по паролю запрещён. Локальный тест пройден; доступ по доменным именам с COD-ADMIN проверим после настройки сети COD. Скриншот SSH хранится в фактической папке загрузки 09.

## Этап 7. ZSPD-SW: DNS и Open vSwitch

> 3.2. ZSPD-SW:
> 3.2.1. Разрешите на магистральных каналах только используемые VLAN;
> 3.2.2. Создайте интерфейс управления:
> 3.2.2.1. Для интерфейса управления используйте сеть ISP (таблица 7)

Таблица 7 определяет ISP как VLAN 17. На ZSPD-SW (10006) используем ens18 как trunk VLAN 17 к GW-2, ens19 как access VLAN 17 к ZSPD-FW, MGMT как внутренний порт VLAN 17 с 78.23.0.67/27. Шлюз 78.23.0.65, DNS 44.44.44.44. Все действия выполняются внутри ВМ.

### 7.1. Проверка временной связности и DNS

```bash
hostname -f
ip -br a
ip route
ping -c 3 44.44.44.44
ping -c 3 77.88.8.8
cat /etc/resolv.conf
```

<p align="center"><img src="images/module-B/07/zspd-sw-connectivity-before.png" width="850" /></p>


Временный VLAN ens18.17 настроен на предыдущем этапе. Первый тест GW-CORE показал одну потерю из трёх; последующие проверки успешны. Временно назначаем DNS до создания постоянного MGMT:

```bash
cp -a /etc/resolv.conf /root/resolv.conf.bak
cat > /etc/resolv.conf <<'EOF'
search ssa.prof
nameserver 44.44.44.44
EOF
cat /etc/resolv.conf
getent hosts gw-core.ssa.prof
getent hosts gw-2.ssa.prof
getent hosts zspd-sw.ssa.prof
getent hosts ya.ru
ping -c 3 gw-core.ssa.prof
ping -c 3 ya.ru
```

<p align="center"><img src="images/module-B/07/zspd-sw-dns-check.png" width="850" /></p>


Резолвинг и доступ в Интернет подтверждены. getent может возвращать локальные IPv6-адреса собственного имени; запись A проверяем позднее непосредственно через dig. resolv.conf управляется resolvconf, поэтому постоянные настройки помещаем в ETCNet.

### 7.2. Установка пакетов

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
```

<p align="center"><img src="images/module-B/03/zspd-sw-apt-error.png" width="850" /></p>


Если возникает ошибка xz: Compressed data is corrupt, очищаем индексы и повторяем обновление (при отсутствии других работающих процессов APT):

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get clean
find /var/lib/apt/lists/ -type f ! -name lock -delete
apt-get update
```

После успешного обновления:

```bash
apt-get install -y openvswitch sudo chrony openssh-server bind-utils
rpm -q openvswitch sudo chrony openssh-server bind-utils
systemctl daemon-reload
```

<p align="center"><img src="images/module-B/03/zspd-sw-services-install.png" width="850" /></p>


```bash
systemctl enable --now openvswitch
systemctl is-active openvswitch
systemctl is-enabled openvswitch
ovs-vsctl --version
ovs-vsctl show
```

<p align="center"><img src="images/module-B/03/zspd-sw-ovs-install.png" width="850" /></p>


OVS 3.7.1, служба active и enabled. Проверяем ETCNet:

```bash
ls -la /etc/net/ifaces/
ls -la /etc/net/ifaces/ens18/
ls -la /etc/net/ifaces/ens19/
ls /etc/net/scripts/ | grep -Ei 'ovs|openvswitch'
ip -br link
ovs-vsctl show
```

<p align="center"><img src="images/module-B/03/zspd-sw-network-before.png" width="850" /></p>


Каталог ens19 отсутствует на исходном стенде; это нормально. Штатные скрипты ETCNet для OVS присутствуют.

### 7.3. Постоянная конфигурация ETCNet

Из консоли ВМ от root:

```bash
cp -a /etc/net /root/net-backup-$(date +%F-%H%M%S)
mkdir -p /etc/net/ifaces/{ens18,ens19,ZSPD-SW,MGMT}
cat > /etc/net/ifaces/ens18/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
cp /etc/net/ifaces/ens18/options /etc/net/ifaces/ens19/options
cat > /etc/net/ifaces/ZSPD-SW/options <<'EOF'
TYPE=ovsbr
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
HOST='ens18 ens19'
OVS_REMOVE=yes
EOF
```

<p align="center"><img src="images/module-B/03/zspd-sw-etcnet-physical-config.png" width="850" /></p>


Физические порты не имеют IPv4. HOST задаёт порты моста. OVS_REMOVE позволяет удалять мост при остановке интерфейса. VLAN-политика применяется через ifup-post при поднятии моста:

```bash
cat > /etc/net/ifaces/ZSPD-SW/ifup-post <<'EOF'
#!/bin/sh
ovs-vsctl set Port ens18 vlan_mode=trunk trunks=17
ovs-vsctl set Port ens19 vlan_mode=access tag=17
EOF
chmod +x /etc/net/ifaces/ZSPD-SW/ifup-post
cat > /etc/net/ifaces/MGMT/options <<'EOF'
TYPE=ovsport
BRIDGE=ZSPD-SW
VID=17
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
echo '78.23.0.67/27' > /etc/net/ifaces/MGMT/ipv4address
echo 'default via 78.23.0.65' > /etc/net/ifaces/MGMT/ipv4route
cat > /etc/net/ifaces/MGMT/resolv.conf <<'EOF'
search ssa.prof
nameserver 44.44.44.44
EOF
```

<p align="center"><img src="images/module-B/03/zspd-sw-etcnet-vlan-mgmt-config.png" width="850" /></p>


VID=17 назначает VLAN внутреннему порту; IP, маршрут и DNS сохраняются в штатных файлах интерфейса. Проверяем:

```bash
cat /etc/net/ifaces/ZSPD-SW/options
cat /etc/net/ifaces/ZSPD-SW/ifup-post
cat /etc/net/ifaces/MGMT/options
cat /etc/net/ifaces/MGMT/ipv4address
cat /etc/net/ifaces/MGMT/ipv4route
cat /etc/net/ifaces/MGMT/resolv.conf
```

<p align="center"><img src="images/module-B/03/zspd-sw-etcnet-config.png" width="850" /></p>


### 7.4. Применение и проверка

Только из консоли ВМ, не из SSH:

```bash
ip link delete ens18.17
systemctl restart network
ovs-vsctl show
ip -br a
ip route
cat /etc/resolv.conf
```

<p align="center"><img src="images/module-B/03/zspd-sw-ovs-config.png" width="850" /></p>


Мост ZSPD-SW содержит ens18 trunks [17], ens19 tag 17, MGMT tag 17 type internal. Адрес и default route перенесены на MGMT; DNS сформирован resolvconf.

```bash
ping -c 3 78.23.0.65
ping -c 3 44.44.44.44
ping -c 3 77.88.8.8
ping -c 3 ya.ru
dig @44.44.44.44 zspd-sw.ssa.prof A +short
dig @44.44.44.44 gw-core.ssa.prof A +short
```

<p align="center"><img src="images/module-B/03/zspd-sw-ovs-connectivity.png" width="850" /></p>


Все четыре ping — без потерь, записи A соответствуют плану. Пункты 3.2.1 и 3.2.2 настроены, DNS с удалённого клиента подтверждён. Передача пользовательского трафика через ens19 будет проверена после настройки Ideco. Полная перезагрузка, master, SSH и NTP на ZSPD-SW ещё предстоят.

### 7.5. ZSPD-SW: административная учётная запись и SSH (пункты 1.2, 1.3)

> 1.2. На устройствах COD-*, GW-*, PROVIDER-*, ZSPD-SW добавьте административную учетную запись master с паролем P@ssw0rd.

> 1.3. Обеспечьте административный доступ по протоколу SSH:
> 1.3.1. Для доступа используйте доменные имена согласно таблице 8;
> 1.3.2. Требуется возможность подключения к сетевым устройствам с COD-ADMIN:
> 1.3.2.1. Используйте встроенную консоль (cmd);
> 1.3.2.2. Используйте учётную запись master.

На ZSPD-SW от root создаём пользователя (если отсутствует), устанавливаем пароль из задания и добавляем его в wheel:

```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
```

Вводим конкурсный пароль дважды. Предупреждение о слабом пароле на стенде не помешало его установке; для реальных систем следует использовать уникальные стойкие пароли.

```bash
usermod -aG wheel master
control sudo wheelonly
```

<p align="center"><img src="images/module-B/01/zspd-sw-master-create.png" width="850" /></p>


```bash
id master
getent group wheel
control sudo
visudo -c
```

<p align="center"><img src="images/module-B/01/zspd-sw-sudo-error.png" width="850" /></p>


На исходном стенде обнаружены некорректные права файла /etc/sudoers.d/99-sudopw (требуется режим 0400). Членства в wheel и режима wheelonly оказалось недостаточно для выдачи прав sudo.

Промежуточная проверка SSH:

```bash
systemctl enable --now sshd
sshd -t
sshd -T | grep -E '^(passwordauthentication|permitrootlogin|port|allowusers)'
ssh master@zspd-sw.ssa.prof
```

В сессии master:

```bash
whoami
sudo whoami
```

<p align="center"><img src="images/module-B/01/zspd-sw-ssh-sudo-error.png" width="850" /></p>


Вход по SSH успешен, но sudo сообщает master is not in the sudoers file. Первое локальное подключение по имени использовало IPv6 link-local; окончательный тест выполняем через IPv4.

Выходим из SSH командой exit. От root в консоли исправляем права и явно выдаём master административные полномочия с запросом пароля (для ZSPD-SW выбран парольный режим, отдельного требования о режиме sudo для этого узла нет):

```bash
chmod 0400 /etc/sudoers
chmod 0400 /etc/sudoers.d/99-sudopw
chown root:root /etc/sudoers.d/99-sudopw
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
```

<p align="center"><img src="images/module-B/01/zspd-sw-sudo-fix-config.png" width="850" /></p>


```bash
id master
control sudo
ls -l /etc/sudoers.d/
visudo -c
sudo -l -U master
```

<p align="center"><img src="images/module-B/01/zspd-sw-sudo-fix.png" width="850" /></p>


Все три файла успешно проверены. Предупреждение unused User_Alias WHEEL_USERS не препятствует работе; sudo -l -U master показывает (ALL : ALL) PASSWD: ALL.

Повторяем SSH по IPv4:

```bash
ssh -4 master@zspd-sw.ssa.prof
```

Вводим конкурсный пароль. Затем внутри SSH-сессии последовательно:

```bash
whoami
sudo -k
sudo whoami
hostname -f
```

При запросе sudo вводим пароль master. Получены master, root и zspd-sw.ssa.prof.


<p align="center"><img src="images/module-B/01/zspd-sw-ssh-check.png" width="850" /></p>


Выходим командой exit. Учётная запись master и локальный SSH-тест подтверждены. Доступ с COD-ADMIN проверим после настройки COD. NTP и контрольная перезагрузка ZSPD-SW ещё предстоят.

### 7.6. ZSPD-SW: синхронизация времени (пункт 9.2)

> 9.2. Устройства PROVIDER-* и ZSPD-* должны синхронизировать время с GW-CORE:
> 9.2.1. Используйте московский часовой пояс;
> 9.2.2. Используйте chrony где это возможно.

На ZSPD-SW от root настраиваем клиентский режим Chrony, отключаем прежние источники и серверные директивы:

```bash
timedatectl set-timezone Europe/Moscow
cp -a /etc/chrony.conf /root/chrony.conf.bak
control chrony client
sed -i -E 's/^[[:space:]]*(pool|server|peer|local|allow)[[:space:]]/#&/' /etc/chrony.conf
echo 'server 44.44.44.44 iburst' >> /etc/chrony.conf
control chrony
grep -Ev '^#|^$' /etc/chrony.conf
```

<p align="center"><img src="images/module-B/09/zspd-sw-ntp-config.png" width="850" /></p>


```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc waitsync 30
timedatectl
chronyc sources -n -v
chronyc tracking
systemctl is-active chronyd
systemctl is-enabled chronyd
```

<p align="center"><img src="images/module-B/09/zspd-sw-ntp-check.png" width="850" /></p>


Источник 44.44.44.44 выбран (^*), его Stratum 5, локальный Stratum 6, Leap status Normal, System clock synchronized: yes. Часовой пояс Europe/Moscow, служба active и enabled. Подтверждена работа NTP GW-CORE с удалённого клиента.

### 7.7. Контрольная перезагрузка ZSPD-SW

Из консоли ВМ:

```bash
reboot
```

После загрузки входим от root:

```bash
uptime
hostname -f
ovs-vsctl show
ip -br a
ip route
cat /etc/resolv.conf
systemctl is-active openvswitch chronyd sshd
```

<p align="center"><img src="images/module-B/03/zspd-sw-after-reboot.png" width="850" /></p>


Мост ZSPD-SW, trunk ens18 VLAN 17, access ens19 VLAN 17, MGMT 78.23.0.67/27, маршрут по умолчанию через 78.23.0.65 и DNS 44.44.44.44 сохранились. Все три службы active.

```bash
ping -c 3 78.23.0.65
ping -c 3 gw-core.ssa.prof
ping -c 3 ya.ru
dig @44.44.44.44 zspd-sw.ssa.prof A +short
chronyc sources -n
```

<p align="center"><img src="images/module-B/03/zspd-sw-final-check.png" width="850" /></p>


Все три ping без потерь, DNS возвращает 78.23.0.67, источник NTP снова выбран (^*). Локальная настройка ZSPD-SW и сохранение конфигурации после перезагрузки подтверждены. Проверка передачи трафика через ens19 до ZSPD-FW и SSH с COD-ADMIN остаётся на последующие этапы. Следующий этап — PROVIDER-SW и PROVIDER-GW (VLAN 25 и LACP).

## Этап 8. PROVIDER-SW и PROVIDER-GW: VLAN 25 и LACP

> 3.3. PROVIDER-SW:
> 3.3.1. Разрешите на магистральных каналах только используемые VLAN.
> 3.4. Агрегируйте каналы между PROVIDER-GW и PROVIDER-SW.
> 3.4.1. Используйте протокол LACP.
> 3.4.2. Создайте интерфейс управления:
> 3.4.2.1. Для интерфейса управления используйте сеть ISP (таблица 6).

Все действия участника выполняются внутри ВМ. Гипервизор должен обеспечивать прозрачную передачу LACPDU; подготовка площадки описана отдельно в [00-stand.md](00-stand.md).

| Узел | Интерфейс | Адрес |
|---|---|---|
| GW-3 | VLAN 25 | 78.23.0.1/26 |
| PROVIDER-GW (10004) | ISP на ae.0, VLAN 25 | 78.23.0.2/26 |
| PROVIDER-SW (10005) | MGMT, VLAN 25 | 78.23.0.3/26 |

ens18 коммутатора подключён к GW-3; ens19 и ens20 — к te0 и te1 PROVIDER-GW соответственно. Шлюз 78.23.0.1, DNS и NTP 44.44.44.44.

### 8.1. Подготовка PROVIDER-SW

От root:

```bash
hostname -f
ip -br a
ip -br link
ip route
cat /etc/resolv.conf
```

<p align="center"><img src="images/module-B/03/provider-sw-network-before.png" width="850" /></p>


Временный VLAN для установки пакетов, без изменения гипервизора:

```bash
ip link set ens18 up
ip link add link ens18 name ens18.25 type vlan id 25
ip link set ens18.25 up
ip address add 78.23.0.3/26 dev ens18.25
ip route replace default via 78.23.0.1
cat > /etc/resolv.conf <<'EOF'
search ssa.prof
nameserver 44.44.44.44
EOF
ip -br a
ip route
ping -c 3 78.23.0.1
ping -c 3 44.44.44.44
ping -c 3 ya.ru
```

<p align="center"><img src="images/module-B/06/provider-sw-temporary-vlan.png" width="850" /></p>


<p align="center"><img src="images/module-B/06/provider-sw-internet-check.png" width="850" /></p>


Все три ping без потерь. При необходимости очищаем индексы APT (если нет других процессов APT), как на ZSPD-SW:

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get clean
find /var/lib/apt/lists/ -type f ! -name lock -delete
apt-get update
apt-get install -y openvswitch sudo chrony openssh-server bind-utils
systemctl daemon-reload
systemctl enable --now openvswitch
```

<p align="center"><img src="images/module-B/03/provider-sw-packages-install.png" width="850" /></p>

```bash
rpm -q openvswitch sudo chrony openssh-server bind-utils
systemctl is-active openvswitch
systemctl is-enabled openvswitch
ovs-vsctl show
cat /etc/net/scripts/create-ovsbond
```

<p align="center"><img src="images/module-B/03/provider-sw-services-install.png" width="850" /></p>


<p align="center"><img src="images/module-B/03/provider-sw-ovsbond-script.png" width="850" /></p>

OVS 3.7.1. Скрипт ETCNet передаёт HOST, BRIDGE и OVS_OPTIONS в ovs-vsctl add-bond.

На PROVIDER-GW проверяем исходное состояние:
```text
enable
show port brief
show ip interface brief
show running-config
```

<p align="center"><img src="images/module-B/03/provider-gw-network-before.png" width="850" /></p>


### 8.2. Постоянная конфигурация ETCNet

На PROVIDER-SW из консоли root:

```bash
cp -a /etc/net /root/net-backup-$(date +%F-%H%M%S)
mkdir -p /etc/net/ifaces/{ens18,ens19,ens20,PROVIDER-SW,MGMT,bond0}
cat > /etc/net/ifaces/ens18/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
cp /etc/net/ifaces/ens18/options /etc/net/ifaces/ens19/options
cp /etc/net/ifaces/ens18/options /etc/net/ifaces/ens20/options
cat > /etc/net/ifaces/PROVIDER-SW/options <<'EOF'
TYPE=ovsbr
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
HOST='ens18'
OVS_REMOVE=yes
EOF
cat > /etc/net/ifaces/PROVIDER-SW/ifup-post <<'EOF'
#!/bin/sh
ovs-vsctl set Port ens18 vlan_mode=trunk trunks=25
EOF
chmod +x /etc/net/ifaces/PROVIDER-SW/ifup-post
cat > /etc/net/ifaces/bond0/options <<'EOF'
TYPE=ovsbond
BRIDGE=PROVIDER-SW
HOST='ens19 ens20'
BOOTPROTO=static
CONFIG_IPV4=no
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
OVS_OPTIONS='bond_mode=balance-tcp lacp=active other_config:lacp-time=fast vlan_mode=trunk trunks=25'
EOF
```

<p align="center"><img src="images/module-B/03/provider-sw-etcnet-bond-create.png" width="850" /></p>

В HOST моста включаем только ens18. Два остальных порта принадлежат bond0. balance-tcp обеспечивает распределение потоков, lacp=active — активное согласование, lacp-time=fast — быстрый обмен служебными кадрами. На обоих магистральных портах разрешён только VLAN 25.

```bash
cat > /etc/net/ifaces/MGMT/options <<'EOF'
TYPE=ovsport
BRIDGE=PROVIDER-SW
VID=25
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
echo '78.23.0.3/26' > /etc/net/ifaces/MGMT/ipv4address
echo 'default via 78.23.0.1' > /etc/net/ifaces/MGMT/ipv4route
cat > /etc/net/ifaces/MGMT/resolv.conf <<'EOF'
search ssa.prof
nameserver 44.44.44.44
EOF
```

<p align="center"><img src="images/module-B/03/provider-sw-mgmt-create.png" width="850" /></p>

```bash
cat /etc/net/ifaces/PROVIDER-SW/options
cat /etc/net/ifaces/PROVIDER-SW/ifup-post
cat /etc/net/ifaces/bond0/options
cat /etc/net/ifaces/MGMT/options
cat /etc/net/ifaces/MGMT/ipv4address
cat /etc/net/ifaces/MGMT/ipv4route
cat /etc/net/ifaces/MGMT/resolv.conf
```

<p align="center"><img src="images/module-B/03/provider-sw-etcnet-config.png" width="850" /></p>

Применяем только из консоли ВМ:
```bash
ip link delete ens18.25
systemctl restart network
ovs-vsctl show
ip -br a
ip route
cat /etc/resolv.conf
```

<p align="center"><img src="images/module-B/03/provider-sw-ovs-config.png" width="850" /></p>

```bash
ovs-vsctl list Port bond0
ovs-appctl bond/show bond0
ovs-appctl lacp/show bond0
```

<p align="center"><img src="images/module-B/03/provider-sw-lacp-before.png" width="850" /></p>


<p align="center"><img src="images/module-B/03/provider-sw-lacp-before-detail.png" width="850" /></p>

До согласования с маршрутизатором состояние configured/defaulted detached и may_enable false ожидаемо.

### 8.3. PROVIDER-GW: настройка LACP и адресации

В Rose команда port-channel в глобальной конфигурации не поддерживается. Подсказка port te0 → ? показывает group.

<p align="center"><img src="images/module-B/03/provider-gw-port-channel-error.png" width="850" /></p>

Рабочий синтаксис:
```text
enable
configure terminal
port ae.0
 lacp enable
 lacp mode active
 lacp period fast
exit
port te0
 group ae.0
exit
port te1
 group ae.0
exit
end
show port brief
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-config.png" width="850" /></p>

```text
configure terminal
interface ISP
 description UPLINK-TO-PROVIDER-SW
 ip address 78.23.0.2/26
exit
port ae.0
 service-instance ISP
  encapsulation dot1q 25
  rewrite pop 1
  connect ip interface ISP
 exit
exit
ip route 0.0.0.0/0 78.23.0.1
end
write memory
show port brief
show ip interface brief
show ip route
```

<p align="center"><img src="images/module-B/03/provider-gw-network-config.png" width="850" /></p>


### 8.4. Диагностика отсутствия LACP

На исходном стенде физические порты UP, но LACP DOWN и ISP down; ping не проходит:

<p align="center"><img src="images/module-B/03/provider-gw-connectivity-error.png" width="850" /></p>

```text
show counters lacp
show lacp neighbor
show lacp internal
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-diagnostic.png" width="850" /></p>

На PROVIDER-SW:
```bash
ovs-appctl lacp/show bond0
ovs-appctl bond/show bond0
```

<p align="center"><img src="images/module-B/03/provider-sw-lacp-diagnostic.png" width="850" /></p>

При отсутствии tcpdump устанавливаем его:
```bash
rpm -q tcpdump
apt-get install -y tcpdump
timeout 15 tcpdump -Q out -eni ens19 'ether proto 0x8809'
timeout 15 tcpdump -Q in -eni ens19 'ether proto 0x8809'
timeout 15 tcpdump -Q out -eni ens20 'ether proto 0x8809'
timeout 15 tcpdump -Q in -eni ens20 'ether proto 0x8809'
```

<p align="center"><img src="images/module-B/03/provider-sw-lacp-tcpdump.png" width="850" /></p>

На нашем стенде обнаружен исходящий LACPDU на ens20, входящих кадров нет, счётчики EcoRouterOS нулевые. Причиной оказалась фильтрация служебных кадров виртуальными мостами PVE. Организатор разрешил их передачу (см. 00-stand.md). Участник не меняет гипервизор: при такой неисправности обращается к техническому эксперту.

### 8.5. Проверка согласования и связности

После устранения инфраструктурной проблемы, без замены гостевой конфигурации:
```text
show port brief
show counters lacp
show lacp neighbor
show lacp internal
show ip interface brief
show ip route
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-negotiated.png" width="850" /></p>


<p align="center"><img src="images/module-B/03/provider-gw-routes-up.png" width="850" /></p>

Оба порта LACP UP, FA, bndl; счётчики 49/49 на каждом порту; ISP up, connected и default routes установлены.

На PROVIDER-SW:
```bash
ovs-appctl bond/show bond0
ovs-appctl lacp/show bond0
ping -c 4 78.23.0.2
```

<p align="center"><img src="images/module-B/03/provider-sw-bond-negotiated.png" width="850" /></p>


<p align="center"><img src="images/module-B/03/provider-sw-lacp-negotiated.png" width="850" /></p>


<p align="center"><img src="images/module-B/03/provider-sw-ping-gw.png" width="850" /></p>

Оба участника enabled, current attached, synchronized, collecting, distributing; lacp_status negotiated. Ping 4/4.
На PROVIDER-GW (каждый ping остановить Ctrl+C):
```text
ping 78.23.0.3
ping 78.23.0.1
ping 44.44.44.44
ping 77.88.8.8
```

<p align="center"><img src="images/module-B/03/provider-gw-connectivity.png" width="850" /></p>

Все четыре теста без потерь, в том числе Интернет через GW-CORE.

### 8.6. Проверка отказоустойчивости

В консоли PROVIDER-GW отключаем только один порт:
```text
configure terminal
port te0
 shutdown
exit
end
show port brief
ping 78.23.0.3
ping 44.44.44.44
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-disable-te0.png" width="850" /></p>


<p align="center"><img src="images/module-B/03/provider-gw-lacp-failover-te0.png" width="850" /></p>

ae.0 UP, ping 5/5 и 2/2. Восстанавливаем te0:
```text
configure terminal
port te0
 no shutdown
exit
end
show port brief
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-enable-te0.png" width="850" /></p>

Перед отключением второго порта обязательно убеждаемся, что te0 снова LACP UP (согласование занимает некоторое время).
```text
configure terminal
port te1
 shutdown
exit
end
show port brief
ping 78.23.0.3
ping 44.44.44.44
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-failover-te1.png" width="850" /></p>

ae.0 UP, оба ping 2/2. Восстанавливаем и сохраняем:
```text
configure terminal
port te1
 no shutdown
exit
end
write memory
show port brief
show counters lacp
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-restored.png" width="850" /></p>

После согласования:
```text
show port brief
show lacp internal
```

<p align="center"><img src="images/module-B/03/provider-gw-lacp-final.png" width="850" /></p>

Оба порта UP, FA, bndl, 0x3F. Отказоустойчивость подтверждена последовательными проверками связности после отключения каждого порта; непрерывный ping в момент переключения не проводился. Постоянство OVS после перезагрузки, административные учётные записи, SSH, NTP и DNS маршрутизатора ещё предстоят.

### 8.7. PROVIDER-SW: административная учётная запись и SSH (1.2–1.3)

На PROVIDER-SW от root:
```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
```
Вводим конкурсный пароль P@ssw0rd дважды. Назначаем права с запросом пароля sudo, как на ZSPD-SW:
```bash
usermod -aG wheel master
control sudo wheelonly
chmod 0400 /etc/sudoers
chmod 0400 /etc/sudoers.d/99-sudopw
chown root:root /etc/sudoers.d/99-sudopw
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
```

<p align="center"><img src="images/module-B/01/provider-sw-master-create.png" width="850" /></p>

```bash
id master
control sudo
ls -l /etc/sudoers.d/
visudo -c
sudo -l -U master
```

<p align="center"><img src="images/module-B/01/provider-sw-master-config.png" width="850" /></p>

Все файлы parsed OK; предупреждение об unused User_Alias не препятствует работе. Правило PASSWD: ALL подтверждено.
```bash
systemctl enable --now sshd
sshd -t
sshd -T | grep -E '^(passwordauthentication|permitrootlogin|port|allowusers)'
ssh -4 master@provider-sw.ssa.prof
```
При первом подключении проверяем отпечаток ключа и вводим пароль. В SSH-сессии последовательно:
```bash
whoami
sudo -k
sudo whoami
hostname -f
exit
```

<p align="center"><img src="images/module-B/01/provider-sw-ssh-check.png" width="850" /></p>

Вход по IPv4 78.23.0.3 успешен, sudo возвращает root после ввода пароля. Проверка с COD-ADMIN предстоит.

### 8.8. PROVIDER-SW: NTP (9.2)

```bash
timedatectl set-timezone Europe/Moscow
cp -a /etc/chrony.conf /root/chrony.conf.bak
control chrony client
sed -i -E 's/^[[:space:]]*(pool|server|peer|local|allow)[[:space:]]/#&/' /etc/chrony.conf
echo 'server 44.44.44.44 iburst' >> /etc/chrony.conf
control chrony
grep -Ev '^#|^$' /etc/chrony.conf
```

<p align="center"><img src="images/module-B/09/provider-sw-ntp-config.png" width="850" /></p>

```bash
systemctl enable --now chronyd
systemctl restart chronyd
chronyc waitsync 30
timedatectl
chronyc sources -n -v
chronyc tracking
systemctl is-active chronyd
systemctl is-enabled chronyd
```

<p align="center"><img src="images/module-B/09/provider-sw-ntp-check.png" width="850" /></p>

Источник 44.44.44.44 выбран (^*), Stratum источника 5, клиента 6, Leap status Normal, System clock synchronized yes, Europe/Moscow. Служба active и enabled.

### 8.9. Контрольная перезагрузка PROVIDER-SW

Из консоли гостевой ОС:
```bash
reboot
```
После загрузки:
```bash
uptime
hostname -f
ovs-vsctl show
ip -br a
ip route
cat /etc/resolv.conf
systemctl is-active openvswitch chronyd sshd
```

<p align="center"><img src="images/module-B/03/provider-sw-after-reboot.png" width="850" /></p>

Мост PROVIDER-SW, trunk ens18 и bond0 VLAN 25, MGMT 78.23.0.3/26, шлюз 78.23.0.1 и DNS 44.44.44.44 сохранены; все три службы active.
```bash
ovs-appctl bond/show bond0
```

<p align="center"><img src="images/module-B/03/provider-sw-lacp-after-reboot.png" width="850" /></p>

LACP negotiated, ens19 и ens20 enabled.
```bash
ping -c 3 78.23.0.2
ping -c 3 78.23.0.1
ping -c 3 gw-core.ssa.prof
ping -c 3 ya.ru
chronyc sources -n
```

<p align="center"><img src="images/module-B/03/provider-sw-final-check.png" width="850" /></p>

Все четыре ping 3/3 без потерь; NTP снова выбран (^*). Локальная настройка PROVIDER-SW и сохранение после перезагрузки гостевой ОС подтверждены. Полное выключение ВМ с пересозданием TAP и автоматическое восстановление масок LACP гипервизора остаются отдельной проверкой организатора. Далее — административная настройка PROVIDER-GW.

### 8.10. PROVIDER-GW: DNS

```text
enable
configure terminal
ip name-server 44.44.44.44
ip domain-lookup
ip domain-name ssa.prof
end
write memory
```

<p align="center"><img src="images/module-B/07/provider-gw-dns-config.png" width="850" /></p>

```text
ping gw-core.ssa.prof
ping provider-sw.ssa.prof
ping ya.ru
```

<p align="center"><img src="images/module-B/07/provider-gw-dns-check.png" width="850" /></p>

Внутренние имена разрешаются корректно. Внешнее имя ya.ru разрешается в IPv6, для которого выход в Интернет не настроен. Команда ping ip ya.ru на Rose также выбирает IPv6.

<p align="center"><img src="images/module-B/07/provider-gw-dns-ipv6-retry.png" width="850" /></p>

```text
ping 5.255.255.242
ping 77.88.8.8
ping gw-core.ssa.prof
ping provider-sw.ssa.prof
```

<p align="center"><img src="images/module-B/07/provider-gw-ipv4-internet-check.png" width="850" /></p>

Все четыре IPv4-теста успешны. Публичное PTR-имя для 78.23.0.3 не означает ошибку внутренней A-записи.

### 8.11. PROVIDER-GW: NTP (9.2)

```text
configure terminal
ntp server 44.44.44.44
ntp timezone UTC+3
end
write memory
show ntp ?
show ntp timezone
```

<p align="center"><img src="images/module-B/09/provider-gw-ntp-config.png" width="850" /></p>

```text
show ntp status
show ntp date
show ntp timezone
```

<p align="center"><img src="images/module-B/09/provider-gw-ntp-check.png" width="850" /></p>

Источник 44.44.44.44 выбран (* best), Stratum источника 5, NTPv4, Europe/Moscow.

### 8.12. PROVIDER-GW: master и защищённое хранение паролей (1.2)

Встроенная подсказка username master ? показывает <cr>. Команда ip ssh не поддерживается, настройка line vty под исходной учётной записью admin запрещена.

<p align="center"><img src="images/module-B/01/provider-gw-cli-user-ssh-help.png" width="850" /></p>


<p align="center"><img src="images/module-B/01/provider-gw-cli-global-help.png" width="850" /></p>

Рабочий синтаксис создания пользователя:
```text
configure terminal
username master
password P@ssw0rd
role admin
exit
end
write memory
```

<p align="center"><img src="images/module-B/01/provider-gw-master-config.png" width="850" /></p>

```text
show running-config
```

<p align="center"><img src="images/module-B/01/provider-gw-running-config-1.png" width="850" /></p>


<p align="center"><img src="images/module-B/03/provider-gw-running-config-2.png" width="850" /></p>


### 8.13. PROVIDER-GW: SSH и профиль безопасности (1.3)

На PROVIDER-SW первоначальный тест:
```bash
ssh -4 master@provider-gw.ssa.prof
```

<p align="center"><img src="images/module-B/01/provider-gw-ssh-before.png" width="850" /></p>

Соединение зависает до запроса пароля. На маршрутизаторе:
```text
show security-profile
show ip vrf
```

<p align="center"><img src="images/module-B/01/provider-gw-security-before.png" width="850" /></p>

Стандартный профиль default запрещает TCP 22, TCP 23, TCP 161, UDP 22, UDP 23 и UDP 161. Создаём отдельный IPv4-профиль, разрешающий SSH и сохраняющий остальные запреты:
```text
configure terminal
security-profile 1
 rule 0 permit tcp any any eq 22
 rule 1 deny tcp any any eq 23
 rule 2 deny tcp any any eq 161
 rule 3 deny udp any any eq 22
 rule 4 deny udp any any eq 23
 rule 5 deny udp any any eq 161
exit
security 1
end
```
```text
show security-profile
show ip vrf
```

<p align="center"><img src="images/module-B/01/provider-gw-security-config.png" width="850" /></p>


<p align="center"><img src="images/module-B/01/provider-gw-security-vrf-check.png" width="850" /></p>

Профиль 1 назначен VRF default, завершающее permit any any any присутствует. IPv6-профиль не изменён. На COD-GW позднее понадобится UDP 161 для Zabbix (14.4.6.1), на остальных EcoRouter пока достаточно SSH. Доступ SSH разрешён с любых IPv4-адресов конкурсного стенда; при эксплуатации вне изолированной лаборатории следует ограничить источники.

На PROVIDER-SW:
```bash
ssh -4 -o ConnectTimeout=10 master@provider-gw.ssa.prof
```
После проверки отпечатка и ввода конкурсного пароля:
```text
enable
show ip interface brief
show port brief
configure terminal
end
```

<p align="center"><img src="images/module-B/01/provider-gw-ssh-check.png" width="850" /></p>

Подтверждён реальный удалённый вход под master с административными полномочиями. Проверка с COD-ADMIN ещё предстоит.

Включаем защищённое хранение паролей:
```text
configure terminal
service password-encryption
end
write memory
show running-config
show users localdb
```

<p align="center"><img src="images/module-B/01/provider-gw-password-encryption.png" width="850" /></p>


<p align="center"><img src="images/module-B/01/provider-gw-users-localdb.png" width="850" /></p>

Подтверждены service password-encryption и роль admin у master. Фактический формат хранимых паролей отдельно не отображён. Встроенный admin на PROVIDER-GW оставляем: пункт 1.2.5 требует его деактивации только на GW-1, GW-2, GW-3.

### 8.14. Итоговая проверка PROVIDER-GW

```text
show port brief
show lacp internal
show ip interface brief
show ip route
show ntp status
show ntp timezone
write memory
```

<p align="center"><img src="images/module-B/03/provider-gw-final-check.png" width="850" /></p>

Оба порта LACP UP и bndl, ISP up, маршруты присутствуют. NTP подтверждён отдельным скриншотом выше. В ходе работы наблюдались кратковременные изменения состояния линков; длительная проверка стабильности не проводилась. Контрольная перезагрузка PROVIDER-GW по решению автора руководства пропущена; сохранение после перезапуска отдельно не подтверждено. Все действия участника выполнены внутри ВМ. Следующий этап — административная настройка GW-1, GW-2 и GW-3.

## Этап 9. Административная настройка GW-1, GW-2, GW-3

### 9.1. GW-1, GW-2, GW-3: master и SSH (1.2–1.3)

На каждом маршрутизаторе из консоли:
```text
enable
configure terminal
service password-encryption
username master
 password <пароль из задания>
 role admin
exit
ip name-server 44.44.44.44
ip domain-lookup
ip domain-name ssa.prof
security-profile 1
 rule 0 permit tcp any any eq 22
 rule 1 deny tcp any any eq 23
 rule 2 deny tcp any any eq 161
 rule 3 deny udp any any eq 22
 rule 4 deny udp any any eq 23
 rule 5 deny udp any any eq 161
exit
security 1
end
write memory
```

<p align="center"><img src="images/module-B/01/gw-1-admin-config.png" width="850" /></p>

<p align="center"><img src="images/module-B/01/gw-2-admin-config.png" width="850" /></p>

<p align="center"><img src="images/module-B/01/gw-3-admin-config.png" width="850" /></p>

Команды приняты на всех трёх маршрутизаторах. Встроенный admin пока не деактивируем: сначала выполнить 9.2–9.3, проверить вход и административный доступ master.

### 9.2. GW-CORE: закрепление системного DNS

```bash
cat > /etc/net/ifaces/ens18/resolv.conf <<'EOF'
search ssa.prof
nameserver 127.0.0.1
EOF
ps -ef | grep -E '[d]hcpcd|[d]hclient'
grep -RiE 'DHCP.*(DNS|RESOLV|ARGS)' /etc/net/options.d/
```

Подтверждён dhcpcd на ens18. Сохраняем резервную копию и отключаем обработчик DNS для этого интерфейса (однократно):
```bash
cp -a /etc/dhcpcd.conf /root/dhcpcd.conf.bak
cat >> /etc/dhcpcd.conf <<'EOF'

interface ens18
nohook resolv.conf
EOF
tail -n 10 /etc/dhcpcd.conf
cat /etc/net/ifaces/ens18/resolv.conf
cat /etc/resolv.conf
```

<p align="center"><img src="images/module-B/07/gw-core-dns-persistent-config.png" width="850" /></p>

Файлы настроены. Текущее содержимое /etc/resolv.conf и разрешение имён проверить в 9.3. Перезапуск DHCP-клиента и проверка обновления аренды не проводились.

### 9.3. GW-CORE: исправление системного DNS, проверка SSH и деактивация admin

При проверке SSH по FQDN с GW-CORE получена ошибка Could not resolve hostname. BIND при этом работает: прямые запросы к 127.0.0.1 и 44.44.44.44 возвращают 11.11.11.11. Причина — системный resolv.conf использует внешний DNS 10.0.1.10, который не знает внутреннюю зону ssa.prof.

Диагностика от root на GW-CORE:

```bash
cat /etc/resolv.conf
systemctl is-active bind
dig @127.0.0.1 gw-1.ssa.prof A +short
dig @44.44.44.44 gw-1.ssa.prof A +short
getent ahostsv4 gw-1.ssa.prof
```

Проверенное временное исправление:

```bash
cp -a /etc/resolv.conf /root/resolv.conf.bak
cat > /etc/resolv.conf <<'EOF'
search ssa.prof
nameserver 127.0.0.1
EOF
```

Проверка:

```bash
cat /etc/resolv.conf
getent ahostsv4 gw-1.ssa.prof
getent ahostsv4 gw-2.ssa.prof
getent ahostsv4 gw-3.ssa.prof
getent ahostsv4 ya.ru
```

Получены 11.11.11.11, 22.22.22.22, 33.33.33.33 и внешние IPv4-адреса ya.ru. SSH с GW-CORE под master по всем трём FQDN успешно установлен:

```bash
ssh -4 -o ConnectTimeout=10 master@gw-1.ssa.prof
# После проверки входа: exit
ssh -4 -o ConnectTimeout=10 master@gw-2.ssa.prof
# После проверки входа: exit
ssh -4 -o ConnectTimeout=10 master@gw-3.ssa.prof
```

На каждом маршрутизаторе подтверждена аутентификация, но вход в enable и режим конфигурации в этих сессиях пока не показан. Встроенный admin пока не деактивируем.

Проверка ETCNet:

```bash
cat /etc/net/ifaces/ens18/options
ls -la /etc/net/ifaces/ens18/
cat /etc/net/ifaces/dummy.0/options
```

ens18 использует BOOTPROTO=dhcp, dummy.0 — static. /etc/resolv.conf генерируется resolvconf, поэтому ручная запись может быть перезаписана при обновлении DHCP-аренды. Закрепление DNS описано в 9.2; его сохранение после обновления DHCP-аренды ещё не проверено. Скриншоты диагностики и исправления:

<p align="center"><img src="images/module-B/07/gw-core-ssh-dns-error.png" width="850" /></p>

<p align="center"><img src="images/module-B/07/gw-core-local-dns-error.png" width="850" /></p>

<p align="center"><img src="images/module-B/07/gw-core-local-dns-config.png" width="850" /></p>

<p align="center"><img src="images/module-B/07/gw-core-local-dns-fixed.png" width="850" /></p>

<p align="center"><img src="images/module-B/07/gw-core-dns-etcnet-check.png" width="850" /></p>


<p align="center"><img src="images/module-B/01/gw-routers-ssh-check.png" width="850" /></p>

После выполнения 9.1 и исправления DNS на GW-CORE проверен вход под master по всем трём FQDN. Перед отключением admin необходимо проверить доступ master к enable и configure terminal, сохраняя рабочую сессию.

```text
enable
configure terminal
username admin
 deactivate
exit
end
write memory
show users localdb
```

<p align="center"><img src="images/module-B/01/gw-1-admin-deactivated.png" width="850" /></p>

<p align="center"><img src="images/module-B/01/gw-2-admin-deactivated.png" width="850" /></p>

<p align="center"><img src="images/module-B/01/gw-3-admin-deactivated.png" width="850" /></p>

На всех трёх устройствах подтверждены admin (deactivated), роль admin у master и запись конфигурации. Повторный вход после деактивации, отдельная итоговая проверка BGP и перезагрузка по решению автора руководства не проводились. Фактический формат хранимых паролей отдельно не проверялся. Гипервизор не изменялся.

## Этап 10. ЦОД: адресация, OSPF, eBGP и NAT

### 10.1. Исходное состояние и адресация
COD-GW: te0 и te1, COD-SW-CORE: ens18–ens23. Все изменения внутри ВМ.

![cod-gw-network-before-1](images/module-B/05/cod-gw-network-before-1.png)

![cod-gw-network-before-2](images/module-B/05/cod-gw-network-before-2.png)

![cod-sw-core-network-before](images/module-B/03/cod-sw-core-network-before.png)

На COD-GW:

```text
enable
configure terminal
interface ISP
 description UPLINK-TO-GW-1
 ip address 78.23.0.98/29
exit
interface COD
 description VLAN-10-COD
 ip address 192.168.10.1/24
exit
interface DATA
 description VLAN-20-DATA
 ip address 192.168.20.1/24
exit
interface PUBLIC
 description VLAN-30-PUBLIC
 ip address 212.78.93.1/24
exit
interface loopback.1
 ip address 55.55.55.55/32
exit
end
```


![cod-gw-interfaces-create](images/module-B/05/cod-gw-interfaces-create.png)


```text
configure terminal
port te0
 description UPLINK-TO-GW-1
 service-instance ISP
  encapsulation untagged
  connect ip interface ISP
 exit
exit
end
```


![cod-gw-isp-config](images/module-B/05/cod-gw-isp-config.png)


```text
configure terminal
port te1
 description TRUNK-TO-COD-SW-CORE
 service-instance COD
  encapsulation dot1q 10
  rewrite pop 1
  connect ip interface COD
 exit
 service-instance DATA
  encapsulation dot1q 20
  rewrite pop 1
  connect ip interface DATA
 exit
 service-instance PUBLIC
  encapsulation dot1q 30
  rewrite pop 1
  connect ip interface PUBLIC
 exit
exit
end
write memory
show port brief
show ip interface brief
show ip route
ping 78.23.0.97
```


![cod-gw-trunk-config](images/module-B/05/cod-gw-trunk-config.png)

![cod-gw-addressing-check](images/module-B/05/cod-gw-addressing-check.png)

### 10.2. OSPF (5.3–5.5)
На COD-GW:

```text
configure terminal
router ospf 1
 ospf router-id 55.55.55.55
 passive-interface default
 no passive-interface ISP
 network 78.23.0.96 0.0.0.7 area 0
 network 55.55.55.55 0.0.0.0 area 0
exit
end
write memory
show ip ospf
show ip ospf interface
```


![cod-gw-ospf-config](images/module-B/05/cod-gw-ospf-config.png)

![cod-gw-ospf-process](images/module-B/05/cod-gw-ospf-process.png)

![cod-gw-ospf-interface](images/module-B/05/cod-gw-ospf-interface.png)

На GW-1:

```text
configure terminal
router ospf 1
 ospf router-id 11.11.11.11
 passive-interface default
 no passive-interface COD
 network 78.23.0.96 0.0.0.7 area 0
 network 11.11.11.11 0.0.0.0 area 0
exit
end
write memory
```


![gw-1-ospf-config](images/module-B/05/gw-1-ospf-config.png)

![gw-1-ospf-initial-check](images/module-B/05/gw-1-ospf-initial-check.png)

При первоначальном Broadcast соседство Full, но маршрут на GW-1 временно отсутствовал. Настроен P2P на обоих концах. На GW-1:

```text
configure terminal
interface COD
 ip ospf network point-to-point
exit
end
write memory
```


![gw-1-ospf-p2p-config-reconstruction](images/module-B/05/gw-1-ospf-p2p-config-reconstruction.png)

На COD-GW:

```text
configure terminal
interface ISP
 ip ospf network point-to-point
exit
end
write memory
```


![cod-gw-ospf-p2p-config-reconstruction](images/module-B/05/cod-gw-ospf-p2p-config-reconstruction.png)

Иллюстрации с суффиксом reconstruction — реконструкции по командам или текстовым выводам, не оригинальные снимки. Диагностика: show ip ospf database router, show ip route database. Получены оба /32; на GW-1 маршрут выбран и установлен в FIB. Точная причина первоначального отсутствия маршрута не установлена; наблюдались кратковременные падения физических портов.

```text
show ip ospf neighbor
show ip route ospf
```

На GW-1 ping 55.55.55.55, на COD-GW ping 11.11.11.11. Оба успешны.

![gw-1-ospf-final-check](images/module-B/05/gw-1-ospf-final-check.png)

![cod-gw-ospf-final-check](images/module-B/05/cod-gw-ospf-final-check.png)

### 10.3. eBGP и фильтрация (5.3.3, 5.4–5.6)
COD-GW получает только default, анонсирует только PUBLIC. На COD-GW:

```text
configure terminal
ip prefix-list DEFAULT-ONLY seq 5 permit 0.0.0.0/0
ip prefix-list PUBLIC-ONLY seq 5 permit 212.78.93.0/24
route-map ISP-IN permit 10
 match ip address prefix-list DEFAULT-ONLY
exit
route-map ISP-OUT permit 10
 match ip address prefix-list PUBLIC-ONLY
exit
end
```


![cod-gw-bgp-filters](images/module-B/05/cod-gw-bgp-filters.png)


```text
configure terminal
router bgp 65005
 bgp router-id 55.55.55.55
 network 212.78.93.0/24
 neighbor 11.11.11.11 remote-as 64499
 neighbor 11.11.11.11 update-source loopback.1
 neighbor 11.11.11.11 ebgp-multihop 2
 neighbor 11.11.11.11 route-map ISP-IN in
 neighbor 11.11.11.11 route-map ISP-OUT out
exit
end
write memory
```


![cod-gw-ebgp-config](images/module-B/05/cod-gw-ebgp-config.png)

На GW-1:

```text
configure terminal
ip prefix-list COD-LOOPBACK seq 5 permit 55.55.55.55/32
ip prefix-list COD-PUBLIC seq 5 permit 212.78.93.0/24
route-map OSPF-TO-BGP permit 10
 match ip address prefix-list COD-LOOPBACK
exit
route-map COD-IN permit 10
 match ip address prefix-list COD-PUBLIC
exit
route-map COD-OUT permit 10
 match ip address prefix-list DEFAULT-ONLY
exit
ip prefix-list PA-OUT seq 10 permit 55.55.55.55/32
ip prefix-list PA-OUT seq 15 permit 212.78.93.0/24
router bgp 64499
 redistribute ospf route-map OSPF-TO-BGP
 neighbor 55.55.55.55 remote-as 65005
 neighbor 55.55.55.55 update-source loopback.0
 neighbor 55.55.55.55 ebgp-multihop 2
 neighbor 55.55.55.55 route-map COD-IN in
 neighbor 55.55.55.55 route-map COD-OUT out
 neighbor 44.44.44.44 next-hop-self
 neighbor 22.22.22.22 next-hop-self
 neighbor 33.33.33.33 next-hop-self
exit
end
write memory
```


![gw-1-cod-ebgp-config](images/module-B/05/gw-1-cod-ebgp-config.png)

На GW-CORE (vtysh):

```text
configure terminal
ip prefix-list GW1-IN seq 10 permit 55.55.55.55/32
ip prefix-list GW1-IN seq 15 permit 212.78.93.0/24
end
write memory
clear bgp ipv4 unicast 11.11.11.11 soft in
show ip prefix-list GW1-IN
show bgp ipv4 unicast
show ip route bgp
```


![gw-core-cod-bgp-config-reconstruction](images/module-B/05/gw-core-cod-bgp-config-reconstruction.png)

![gw-core-cod-bgp-routes](images/module-B/05/gw-core-cod-bgp-routes.png)

Проверка на GW-1 и COD-GW:

```text
show ip bgp summary
show ip bgp
show ip route
```


![gw-1-cod-bgp-check-reconstruction](images/module-B/05/gw-1-cod-bgp-check-reconstruction.png)

![cod-gw-bgp-check-reconstruction](images/module-B/05/cod-gw-bgp-check-reconstruction.png)

![cod-gw-internet-check](images/module-B/05/cod-gw-internet-check.png)

Временная потеря IS-IS и iBGP GW-1 привела к исчезновению трёх префиксов на GW-CORE. Соседства восстановились без изменения конфигурации. Причина флапов физического канала не установлена.

![gw-core-bgp-route-loss](images/module-B/05/gw-core-bgp-route-loss.png)

![gw-core-bgp-neighbor-diagnostic](images/module-B/05/gw-core-bgp-neighbor-diagnostic.png)

![gw-core-link-diagnostic](images/module-B/05/gw-core-link-diagnostic.png)

Итог: на GW-CORE шесть префиксов BGP, три соседства, от GW-1 три префикса, PUBLIC с AS-PATH 65005. Частные подсети не анонсируются. На COD-GW default по eBGP, Интернет подтверждён.

![gw-core-cod-bgp-final-check](images/module-B/05/gw-core-cod-bgp-final-check.png)

### 10.4. NAT на COD-GW (6.2)

```text
configure terminal
interface ISP
 ip nat outside
exit
interface COD
 ip nat inside
exit
interface DATA
 ip nat inside
exit
ip nat pool COD-NAT 192.168.10.1-192.168.10.254
ip nat pool DATA-NAT 192.168.20.1-192.168.20.254
ip nat source dynamic inside pool COD-NAT overload interface ISP
ip nat source dynamic inside pool DATA-NAT overload interface ISP
end
write memory
show running-config
show ip nat translations
```


![cod-gw-nat-config](images/module-B/06/cod-gw-nat-config.png)

![cod-gw-nat-config-check-reconstruction](images/module-B/06/cod-gw-nat-config-check-reconstruction.png)

PUBLIC не включён в NAT на COD-GW. В running-config правила отображаются как inside-to-outside. На COD-SW-CORE временная адресация для установки пакетов:
```bash
ip link set ens18 up
ip link add link ens18 name ens18.10 type vlan id 10
ip link set ens18.10 up
ip address add 192.168.10.2/24 dev ens18.10
ip route replace default via 192.168.10.1
cat > /etc/resolv.conf <<'EOF'
search cod.ssa.prof
nameserver 44.44.44.44
EOF
ip -br a
ip route
ping -c 4 192.168.10.1
ping -c 4 78.23.0.97
ping -c 4 44.44.44.44
ping -c 4 77.88.8.8
ping -4 -c 4 ya.ru
```

![cod-sw-core-temporary-config](images/module-B/03/cod-sw-core-temporary-config.png)

![cod-sw-core-temporary-network](images/module-B/03/cod-sw-core-temporary-network.png)

![cod-sw-core-temporary-dns-check](images/module-B/03/cod-sw-core-temporary-dns-check.png)

На COD-GW show ip nat translations подтверждает ICMP и UDP с 192.168.10.2 в 78.23.0.98. После истечения времени жизни записи таблица может быть пустой.

![cod-gw-nat-translations-check](images/module-B/06/cod-gw-nat-translations-check.png)

NAT VLAN 10 проверен, VLAN 20 и отсутствие трансляции PUBLIC фактическим трафиком ещё не проверены. OVS на COD-SW-CORE пока не установлен.

### 10.5. Постоянная конфигурация COD-SW-CORE

На COD-SW-CORE от root. Временный VLAN уже обеспечивает Интернет. Гипервизор не изменяем.

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
apt-get install -y openvswitch sudo openssh-server bind-utils
systemctl daemon-reload
systemctl enable --now openvswitch
rpm -q openvswitch sudo openssh-server bind-utils
systemctl is-active openvswitch
systemctl is-enabled openvswitch
ovs-vsctl --version
ovs-vsctl show
```


![cod-sw-core-ovs-install](images/module-B/03/cod-sw-core-ovs-install.png)


```bash
cp -a /etc/net /root/net-backup-$(date +%F-%H%M%S)
mkdir -p /etc/net/ifaces/{ens18,ens19,ens20,ens21,ens22,ens23,COD-SW-CORE,MGMT}
for i in ens18 ens19 ens20 ens21 ens22 ens23; do
cat > /etc/net/ifaces/$i/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
done
cat > /etc/net/ifaces/COD-SW-CORE/options <<'EOF'
TYPE=ovsbr
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
HOST='ens18 ens19 ens20 ens21 ens22 ens23'
OVS_REMOVE=yes
EOF
```


![cod-sw-core-etcnet-bridge-config](images/module-B/03/cod-sw-core-etcnet-bridge-config.png)

Итоговый корректный сценарий VLAN:

```bash
cat > /etc/net/ifaces/COD-SW-CORE/ifup-post <<'EOF'
#!/bin/sh
ovs-vsctl set Port ens18 vlan_mode=trunk trunks=10,20,30
ovs-vsctl set Port ens19 vlan_mode=access tag=10
ovs-vsctl set Port ens20 vlan_mode=access tag=20
ovs-vsctl set Port ens21 vlan_mode=access tag=10
ovs-vsctl set Port ens22 vlan_mode=access tag=30
ovs-vsctl set Port ens23 vlan_mode=access tag=10
EOF
chmod +x /etc/net/ifaces/COD-SW-CORE/ifup-post
```


![cod-sw-core-vlan-config-before-fix](images/module-B/03/cod-sw-core-vlan-config-before-fix.png)

На исходном снимке была опечатка в строке ens21; выше приведён исправленный вариант.

```bash
cat > /etc/net/ifaces/MGMT/options <<'EOF'
TYPE=ovsport
BRIDGE=COD-SW-CORE
VID=10
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
echo '192.168.10.2/24' > /etc/net/ifaces/MGMT/ipv4address
echo 'default via 192.168.10.1' > /etc/net/ifaces/MGMT/ipv4route
cat > /etc/net/ifaces/MGMT/resolv.conf <<'EOF'
search cod.ssa.prof
nameserver 44.44.44.44
EOF
```


![cod-sw-core-mgmt-config](images/module-B/03/cod-sw-core-mgmt-config.png)


![cod-sw-core-etcnet-config-check-before-fix](images/module-B/03/cod-sw-core-etcnet-config-check-before-fix.png)

Применение из консоли ВМ:

```bash
ip link delete ens18.10
systemctl restart network
ovs-vsctl show
ip -br a
ip route
cat /etc/resolv.conf
```


![cod-sw-core-ovs-config-before-fix](images/module-B/03/cod-sw-core-ovs-config-before-fix.png)


```bash
ping -c 3 192.168.10.1
ping -c 3 78.23.0.97
ping -c 3 44.44.44.44
ping -c 3 77.88.8.8
ping -4 -c 3 ya.ru
```


![cod-sw-core-ovs-connectivity](images/module-B/03/cod-sw-core-ovs-connectivity.png)

Исправление опечатки ens21 без перезапуска сети:

```bash
sed -i '/ovs-vsctl set Port ens21/c\ovs-vsctl set Port ens21 vlan_mode=access tag=10' /etc/net/ifaces/COD-SW-CORE/ifup-post
ovs-vsctl set Port ens21 vlan_mode=access tag=10
cat /etc/net/ifaces/COD-SW-CORE/ifup-post
ovs-vsctl --columns=name,vlan_mode,tag,trunks list Port
```


![cod-sw-core-vlan-fix](images/module-B/03/cod-sw-core-vlan-fix.png)

### 10.6. COD-SW-CORE: master, sudo и SSH

```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
usermod -aG wheel master
control sudo wheelonly
chmod 0400 /etc/sudoers
chmod 0400 /etc/sudoers.d/99-sudopw
chown root:root /etc/sudoers.d/99-sudopw
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
```


![cod-sw-core-master-config](images/module-B/03/cod-sw-core-master-config.png)


```bash
id master
control sudo
ls -l /etc/sudoers.d/
visudo -c
sudo -l -U master
```


![cod-sw-core-sudo-check](images/module-B/03/cod-sw-core-sudo-check.png)


```bash
systemctl enable --now sshd
sshd -t
sshd -T | grep -E '^(passwordauthentication|permitrootlogin|port|allowusers)'
ssh -4 master@192.168.10.2
```


![cod-sw-core-sshd-config](images/module-B/03/cod-sw-core-sshd-config.png)

Внутри SSH-сессии:

```bash
whoami
sudo -k
sudo whoami
hostname -f
exit
```


![cod-sw-core-ssh-check](images/module-B/03/cod-sw-core-ssh-check.png)


```bash
hostname -f
ovs-vsctl show
ip -br a
ip route
cat /etc/resolv.conf
systemctl is-active openvswitch sshd
systemctl is-enabled openvswitch sshd
```


![cod-sw-core-final-ovs-check](images/module-B/03/cod-sw-core-final-ovs-check.png)


![cod-sw-core-final-network-check](images/module-B/03/cod-sw-core-final-network-check.png)

Итог: OVS, VLAN, MGMT, Интернет, локальная SSH-авторизация и sudo подтверждены. Перезагрузка и подключение с другого устройства не проверялись. DNS временно 44.44.44.44; NAT VLAN 20 и PUBLIC ещё предстоит проверить.

### 10.7. COD-GW: административный доступ, DNS и NTP
На COD-GW:

```text
enable
configure terminal
service password-encryption
username master
 password <пароль из задания>
 role admin
exit
ip name-server 44.44.44.44
ip domain-lookup
ip domain-name cod.ssa.prof
end
write memory
```


![cod-gw-master-dns-config](images/module-B/01/cod-gw-master-dns-config.png)

DNS временный до развёртывания COD-SRV.

```text
configure terminal
security-profile 1
 rule 0 permit tcp any any eq 22
 rule 1 deny tcp any any eq 23
 rule 2 deny tcp any any eq 161
 rule 3 deny udp any any eq 22
 rule 4 deny udp any any eq 23
 rule 5 deny udp any any eq 161
exit
security 1
end
write memory
show security-profile
show ip vrf
```


![cod-gw-security-profile-config](images/module-B/01/cod-gw-security-profile-config.png)

![cod-gw-security-profile](images/module-B/01/cod-gw-security-profile.png)

![cod-gw-security-vrf-check](images/module-B/01/cod-gw-security-vrf-check.png)


```text
configure terminal
ntp server 44.44.44.44
ntp timezone UTC+3
end
write memory
show ntp status
show ntp date
show ntp timezone
```


![cod-gw-ntp-config-check](images/module-B/01/cod-gw-ntp-config-check.png)


```text
ping gw-core.ssa.prof
ping provider-sw.ssa.prof
ping 77.88.8.8
```


![cod-gw-dns-check](images/module-B/01/cod-gw-dns-check.png)

На COD-SW-CORE:
```bash
ssh -4 -o ConnectTimeout=10 master@192.168.10.1
```
В SSH-сессии:

```text
enable
show users localdb
configure terminal
end
```


![cod-gw-ssh-master-check](images/module-B/01/cod-gw-ssh-master-check.png)

После проверки административной роли master:

```text
configure terminal
username admin
 deactivate
exit
end
write memory
show users localdb
```


![cod-gw-admin-deactivated](images/module-B/01/cod-gw-admin-deactivated.png)

Итог: удалённый доступ master, административная роль, профиль безопасности, DNS, Интернет и NTP (источник stratum 5, Europe/Moscow) подтверждены. Повторный вход после деактивации admin и перезагрузка отдельно не проверялись. Пароль на иллюстрации является учётными данными учебного стенда; не использовать его в продуктивной инфраструктуре.

## Этап 11. COD-SRV: базовая настройка и подготовка DNS

### 11.1. Адресация (пункт 4)

```bash
hostname -f
cat /etc/os-release
ip -br a
ip -br link
ip route
cat /etc/resolv.conf
```

![cod-srv-network-before](images/module-B/04/cod-srv-network-before.png)


```bash
rpm -q bind bind-utils sudo openssh-server chrony
ls -la /etc/net/ifaces/
lsblk
```

![cod-srv-packages-before](images/module-B/07/cod-srv-packages-before.png)

ALT Server 11, ens18, access VLAN 10. Выбран статический адрес 192.168.10.3/24.

```bash
cp -a /etc/net /root/net-backup-$(date +%F-%H%M%S)
cat > /etc/net/ifaces/ens18/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
echo '192.168.10.3/24' > /etc/net/ifaces/ens18/ipv4address
echo 'default via 192.168.10.1' > /etc/net/ifaces/ens18/ipv4route
cat > /etc/net/ifaces/ens18/resolv.conf <<'EOF'
search cod.ssa.prof
nameserver 44.44.44.44
EOF
systemctl restart network
```

![cod-srv-etcnet-config](images/module-B/04/cod-srv-etcnet-config.png)


```bash
hostname -f
ip -br a
ip route
cat /etc/resolv.conf
```

![cod-srv-network-check](images/module-B/04/cod-srv-network-check.png)


```bash
ping -c 3 192.168.10.1
ping -c 3 192.168.10.2
ping -c 3 44.44.44.44
ping -c 3 77.88.8.8
ping -4 -c 3 ya.ru
```

![cod-srv-connectivity-check](images/module-B/04/cod-srv-connectivity-check.png)

Связность подтверждена; один пакет из трёх потерян при проверке 77.88.8.8, остальные тесты без потерь.
### 11.2. Пакеты

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
apt-get install -y bind bind-utils sudo openssh-server
systemctl daemon-reload
rpm -q bind bind-utils sudo openssh-server
ls -la /etc/bind/
ls -ld /var/lib/bind/zone
```

![cod-srv-packages-install](images/module-B/07/cod-srv-packages-install.png)

### 11.3. master, sudo, SSH (1.2–1.3)

```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
usermod -aG wheel master
control sudo wheelonly
chmod 0400 /etc/sudoers
chmod 0400 /etc/sudoers.d/99-sudopw
chown root:root /etc/sudoers.d/99-sudopw
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
```

![cod-srv-master-config](images/module-B/01/cod-srv-master-config.png)


```bash
id master
control sudo
ls -l /etc/sudoers.d/
visudo -c
sudo -l -U master
```

![cod-srv-sudo-check](images/module-B/01/cod-srv-sudo-check.png)


```bash
systemctl enable --now sshd
sshd -t
sshd -T | grep -E '^(passwordauthentication|permitrootlogin|port|allowusers)'
systemctl is-active sshd
systemctl is-enabled sshd
```

![cod-srv-sshd-config](images/module-B/01/cod-srv-sshd-config.png)

На COD-SW-CORE:

```bash
ssh -4 -o ConnectTimeout=10 master@192.168.10.3
```

В SSH-сессии:

```bash
whoami
sudo -k
sudo whoami
hostname -f
```

![cod-srv-ssh-master-check](images/module-B/01/cod-srv-ssh-master-check.png)

Подтверждён удалённый вход и sudo. SSH host key совпадает с ключом COD-SW-CORE; вероятная причина — клонирование, в продуктивной среде ключи должны быть уникальны.
### 11.4. Подготовка BIND (часть 7.2)

```bash
control bind-chroot
readlink -f /etc/bind/zone
grep -E 'directory' /etc/bind/options.conf
named-checkconf
```

При ошибке rndc-key:

```bash
cp -a /etc/bind/rndc.key /root/rndc.key.bak
rndc-confgen -a -c /etc/bind/rndc.key
chown root:named /etc/bind/rndc.key
chmod 0640 /etc/bind/rndc.key
named-checkconf
named-checkconf -z
```

![cod-srv-bind-initial-check](images/module-B/07/cod-srv-bind-initial-check.png)

Исходная конфигурация после исправления ключа проходит проверку. Chroot включён. Зона cod.ssa.prof ещё не создана, BIND не запускался.

```bash
cat /etc/bind/named.conf
cat /etc/bind/local.conf
grep -Ev '^[[:space:]]*(//|#|$)' /etc/bind/options.conf
ls -ld /var/lib/bind/zone
ls -la /var/lib/bind/zone
```

![Исходная конфигурация BIND](images/module-B/07/cod-srv-bind-default-config.png)

![Штатные параметры BIND](images/module-B/07/cod-srv-bind-default-options.png)

![Каталог зон BIND](images/module-B/07/cod-srv-bind-zone-directory.png)

Штатная конфигурация подключает options.conf, rndc.conf и local.conf. DNS по умолчанию слушает loopback; каталог зон доступен через /etc/bind/zone. Подготовка завершена, пользовательские зоны и запуск службы ещё не проверены.

## Этап 12. DNS на COD-SRV (7.2)

> 7.2. Настройте COD-SRV в качестве DNS сервера:
> 7.2.1. DNS-сервер должен обслуживать зону cod.ssa.prof:
> 7.2.1.1. Обеспечьте определение имён в соответствии с таблицей 9.
> 7.2.2. В качестве внешнего DNS сервера используйте GW-CORE.

### 12.1. Параметры BIND

```bash
cp -a /etc/bind /root/bind-backup-$(date +%F-%H%M%S)
nano /etc/bind/options.conf
```

Внутри существующего options заменить одноимённые директивы (не дублировать):

```conf
listen-on { 127.0.0.1; 192.168.10.3; };
listen-on-v6 { none; };
recursion yes;
allow-query { localhost; 192.168.10.0/24; 192.168.20.0/24; 212.78.93.0/24; };
allow-recursion { localhost; 192.168.10.0/24; 192.168.20.0/24; 212.78.93.0/24; };
allow-transfer { none; };
forwarders { 44.44.44.44; };
forward only;
dnssec-validation no;
```

![cod-srv-bind-options-config](images/module-B/07/cod-srv-bind-options-config.png)

В учебном стенде DNSSEC-валидация отключена; это не обязательное условие для внутренних зон.
### 12.2. TSIG и каталог зон

```bash
named-checkconf
umask 077
tsig-keygen -a hmac-sha256 kea-ddns > /etc/bind/kea-ddns.key
chown root:named /etc/bind/kea-ddns.key
chmod 0640 /etc/bind/kea-ddns.key
umask 022
ls -l /etc/bind/kea-ddns.key
grep -E 'key |algorithm' /etc/bind/kea-ddns.key
```

![cod-srv-ddns-key-create](images/module-B/07/cod-srv-ddns-key-create.png)


```bash
mkdir -p /etc/bind/zone/dynamic
chown named:named /etc/bind/zone/dynamic
chmod 0750 /etc/bind/zone/dynamic
ls -ld /etc/bind/zone/dynamic
```

![cod-srv-bind-dynamic-directory](images/module-B/07/cod-srv-bind-dynamic-directory.png)

### 12.3. Файлы зон

```bash
cat > /etc/bind/zone/dynamic/cod.ssa.prof <<'EOF'
$TTL 3600
@ IN SOA cod-srv.cod.ssa.prof. admin.cod.ssa.prof. (
    2026121101
    3600
    900
    604800
    300
)
@ IN NS cod-srv.cod.ssa.prof.
cod-srv IN A 192.168.10.3
cod-sw-core IN A 192.168.10.2
node IN A 192.168.10.4
srv1 IN A 192.168.10.5
srv2 IN A 192.168.10.6
data IN A 192.168.20.2
EOF
cat /etc/bind/zone/dynamic/cod.ssa.prof
```

![cod-srv-dns-forward-zone](images/module-B/07/cod-srv-dns-forward-zone.png)

```bash
cat > /etc/bind/zone/dynamic/192.168.10.rev <<'EOF'
$TTL 3600
@ IN SOA cod-srv.cod.ssa.prof. admin.cod.ssa.prof. (
    2026121101
    3600
    900
    604800
    300
)
@ IN NS cod-srv.cod.ssa.prof.
2 IN PTR cod-sw-core.cod.ssa.prof.
3 IN PTR cod-srv.cod.ssa.prof.
4 IN PTR node.cod.ssa.prof.
5 IN PTR srv1.cod.ssa.prof.
6 IN PTR srv2.cod.ssa.prof.
EOF
cat /etc/bind/zone/dynamic/192.168.10.rev
```

![cod-srv-dns-reverse-cod-zone](images/module-B/07/cod-srv-dns-reverse-cod-zone.png)

```bash
cat > /etc/bind/zone/dynamic/192.168.20.rev <<'EOF'
$TTL 3600
@ IN SOA cod-srv.cod.ssa.prof. admin.cod.ssa.prof. (
    2026121101
    3600
    900
    604800
    300
)
@ IN NS cod-srv.cod.ssa.prof.
2 IN PTR data.cod.ssa.prof.
EOF
cat /etc/bind/zone/dynamic/192.168.20.rev
```

![cod-srv-dns-reverse-data-zone](images/module-B/07/cod-srv-dns-reverse-data-zone.png)

Адреса NODE, DATA, SRV1, SRV2 пока зарезервированы; записи COD-ADMIN создаст DDNS.

```bash
chown named:named /etc/bind/zone/dynamic/*
chmod 0640 /etc/bind/zone/dynamic/*
cat >> /etc/bind/local.conf <<'EOF'

include "/etc/bind/kea-ddns.key";

zone "cod.ssa.prof" IN {
    type master;
    file "dynamic/cod.ssa.prof";
    update-policy {
        grant kea-ddns name cod-admin.cod.ssa.prof. A DHCID;
    };
};
zone "10.168.192.in-addr.arpa" IN {
    type master;
    file "dynamic/192.168.10.rev";
    update-policy {
        grant kea-ddns zonesub ANY;
    };
};
zone "20.168.192.in-addr.arpa" IN {
    type master;
    file "dynamic/192.168.20.rev";
    allow-update { none; };
};
EOF
cat /etc/bind/local.conf
```

![cod-srv-bind-local-config](images/module-B/07/cod-srv-bind-local-config.png)

Добавление local.conf выполняется один раз. Политика прямой зоны допускает обновление только COD-ADMIN; обратная зона COD допускает обновления по TSIG-ключу (ANY необходим для проверенного сценария Kea). На исходном снимке указано PTR; используйте исправленный текст выше. Успешное DDNS подтверждено на этапе 14.
### 12.4. Проверка и запуск

```bash
named-checkzone cod.ssa.prof /etc/bind/zone/dynamic/cod.ssa.prof
named-checkzone 10.168.192.in-addr.arpa /etc/bind/zone/dynamic/192.168.10.rev
named-checkzone 20.168.192.in-addr.arpa /etc/bind/zone/dynamic/192.168.20.rev
named-checkconf -z
```

![cod-srv-bind-zones-check](images/module-B/07/cod-srv-bind-zones-check.png)


```bash
systemctl enable --now bind
systemctl restart bind
systemctl is-active bind
systemctl is-enabled bind
ss -lntup | grep ':53'
rndc status
```

![cod-srv-bind-service-check](images/module-B/07/cod-srv-bind-service-check.png)


```bash
dig @192.168.10.3 cod-srv.cod.ssa.prof A +short
dig @192.168.10.3 cod-sw-core.cod.ssa.prof A +short
dig @192.168.10.3 node.cod.ssa.prof A +short
dig @192.168.10.3 data.cod.ssa.prof A +short
dig @192.168.10.3 srv1.cod.ssa.prof A +short
dig @192.168.10.3 srv2.cod.ssa.prof A +short
```

![cod-srv-dns-forward-check](images/module-B/07/cod-srv-dns-forward-check.png)


```bash
dig @192.168.10.3 -x 192.168.10.2 +short
dig @192.168.10.3 -x 192.168.10.3 +short
dig @192.168.10.3 -x 192.168.10.4 +short
dig @192.168.10.3 -x 192.168.10.5 +short
dig @192.168.10.3 -x 192.168.10.6 +short
dig @192.168.10.3 -x 192.168.20.2 +short
```

![cod-srv-dns-reverse-check](images/module-B/07/cod-srv-dns-reverse-check.png)

На COD-SRV (не GW-CORE):

```bash
dig @192.168.10.3 gw-core.ssa.prof A +short
dig @192.168.10.3 gw-1.ssa.prof A +short
dig @192.168.10.3 provider-sw.ssa.prof A +short
dig @192.168.10.3 ya.ru A +short
```

![cod-srv-dns-forwarding-check](images/module-B/07/cod-srv-dns-forwarding-check.png)

GW-CORE не должен обращаться напрямую к частной подсети COD; не добавляем её в BGP ради проверки.
### 12.5. Системный DNS устройств COD
COD-SRV:

```bash
cat > /etc/net/ifaces/ens18/resolv.conf <<'EOF'
search cod.ssa.prof
nameserver 127.0.0.1
EOF
resolvconf -a ens18 < /etc/net/ifaces/ens18/resolv.conf
resolvconf -u
hostname -f
cat /etc/resolv.conf
getent ahostsv4 cod-sw-core.cod.ssa.prof
getent ahostsv4 gw-core.ssa.prof
ping -4 -c 3 ya.ru
```

![cod-srv-local-dns-check](images/module-B/07/cod-srv-local-dns-check.png)

COD-SW-CORE:

```bash
cat > /etc/net/ifaces/MGMT/resolv.conf <<'EOF'
search cod.ssa.prof
nameserver 192.168.10.3
EOF
resolvconf -a MGMT < /etc/net/ifaces/MGMT/resolv.conf
resolvconf -u
hostname -f
cat /etc/resolv.conf
dig cod-srv.cod.ssa.prof A +short
dig gw-core.ssa.prof A +short
dig -x 192.168.10.3 +short
ping -c 3 cod-srv.cod.ssa.prof
ping -4 -c 3 ya.ru
```

![cod-sw-core-dns-final-check](images/module-B/07/cod-sw-core-dns-final-check.png)

COD-GW:

```text
enable
configure terminal
no ip name-server 44.44.44.44
ip name-server 192.168.10.3
ip domain-lookup
ip domain-name cod.ssa.prof
end
write memory
```

![cod-gw-dns-final-config](images/module-B/07/cod-gw-dns-final-config.png)


```text
ping cod-srv.cod.ssa.prof
ping cod-sw-core.cod.ssa.prof
ping gw-core.ssa.prof
```

![cod-gw-dns-final-check](images/module-B/07/cod-gw-dns-final-check.png)

Статические A/PTR, пересылка и системный DNS проверены. Перезагрузка не проводилась. DDNS и доступ со всех будущих хостов ещё предстоит проверить.


## Этап 13. COD-SRV: Kea DHCPv4 и DDNS (пункт 8)

### 13.1. Установка и диагностика пакетов

На COD-SRV от root:

```bash
apt-cache search kea
rpm -qa | grep -i kea
ip -br a
ip route
```

![Поиск пакетов](images/module-B/08/cod-srv-kea-packages-before.png)

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

```bash
apt-get update
apt-get install -y kea-dhcp4 kea-dhcp-ddns
rpm -q kea-common kea-dhcp4 kea-dhcp-ddns
kea-dhcp4 -V
kea-dhcp-ddns -V
ls -la /etc/kea/
systemctl list-unit-files | grep kea
```

![Установка](images/module-B/08/cod-srv-kea-install.png)

![Версии и службы](images/module-B/08/cod-srv-kea-install-check.png)

```bash
rpm -qc kea-dhcp4 kea-dhcp-ddns kea-common
ls -ld /var/lib/kea /var/log/kea
cp -a /etc/kea /root/kea-backup-$(date +%F-%H%M%S)
```

![Исходные файлы](images/module-B/08/cod-srv-kea-default-config.png)

### 13.2. DHCPv4

```bash
cat > /etc/kea/kea-dhcp4.conf <<'EOF'
{
  "Dhcp4": {
    "interfaces-config": {"interfaces": ["ens18"]},
    "authoritative": true,
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv",
      "lfc-interval": 3600
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "dhcp-ddns": {
      "enable-updates": true,
      "server-ip": "127.0.0.1",
      "server-port": 53001,
      "sender-ip": "127.0.0.1",
      "sender-port": 0,
      "ncr-protocol": "UDP",
      "ncr-format": "JSON"
    },
    "ddns-send-updates": true,
    "ddns-override-no-update": true,
    "ddns-override-client-update": true,
    "ddns-replace-client-name": "never",
    "ddns-qualifying-suffix": "cod.ssa.prof",
    "ddns-update-on-renew": true,
    "subnet4": [{
      "id": 10,
      "subnet": "192.168.10.0/24",
      "pools": [{"pool": "192.168.10.100 - 192.168.10.200"}],
      "option-data": [
        {"name": "routers", "data": "192.168.10.1"},
        {"name": "domain-name-servers", "data": "192.168.10.3"},
        {"name": "domain-name", "data": "cod.ssa.prof"}
      ]
    }],
    "loggers": [{
      "name": "kea-dhcp4",
      "output-options": [{"output": "/var/log/kea/kea-dhcp4.log"}],
      "severity": "INFO"
    }]
  }
}
EOF
```

![DHCPv4, начало](images/module-B/08/cod-srv-kea-dhcp4-config-01.png)

![DHCPv4, окончание](images/module-B/08/cod-srv-kea-dhcp4-config-02.png)

### 13.3. TSIG и D2

Используем тот же ключ, который создан для BIND на этапе 12. Секрет не выводить на экран и не публиковать.

```bash
umask 077
awk -F '"' '/secret/ {print $2}' /etc/bind/kea-ddns.key > /etc/kea/kea-ddns.secret
chown root:_kea /etc/kea/kea-ddns.secret
chmod 0640 /etc/kea/kea-ddns.secret
umask 022
ls -l /etc/kea/kea-ddns.secret
test -s /etc/kea/kea-ddns.secret && echo "TSIG secret: OK"
```

![TSIG](images/module-B/08/cod-srv-kea-tsig-preparation.png)

```bash
cat > /etc/kea/kea-dhcp-ddns.conf <<'EOF'
{
  "DhcpDdns": {
    "ip-address": "127.0.0.1",
    "port": 53001,
    "dns-server-timeout": 1000,
    "ncr-protocol": "UDP",
    "ncr-format": "JSON",
    "tsig-keys": [{
      "name": "kea-ddns",
      "algorithm": "HMAC-SHA256",
      "secret-file": "/etc/kea/kea-ddns.secret"
    }],
    "forward-ddns": {
      "ddns-domains": [{
        "name": "cod.ssa.prof.",
        "key-name": "kea-ddns",
        "dns-servers": [{"ip-address": "127.0.0.1", "port": 53}]
      }]
    },
    "reverse-ddns": {
      "ddns-domains": [{
        "name": "10.168.192.in-addr.arpa.",
        "key-name": "kea-ddns",
        "dns-servers": [{"ip-address": "127.0.0.1", "port": 53}]
      }]
    },
    "loggers": [{
      "name": "kea-dhcp-ddns",
      "output-options": [{"output": "/var/log/kea/kea-dhcp-ddns.log"}],
      "severity": "INFO"
    }]
  }
}
EOF
chown root:_kea /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp-ddns.conf
chmod 0640 /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp-ddns.conf
```

![D2, начало](images/module-B/08/cod-srv-kea-ddns-config-01.png)

![D2, окончание](images/module-B/08/cod-srv-kea-ddns-config-02.png)

### 13.4. Проверка и запуск

```bash
kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
kea-dhcp-ddns -t /etc/kea/kea-dhcp-ddns.conf
named-checkconf -z
ls -l /etc/kea/
```

![Проверка конфигурации](images/module-B/08/cod-srv-kea-config-validation.png)

```bash
systemctl enable --now kea-dhcp-ddns
systemctl enable --now kea-dhcp4
systemctl is-active kea-dhcp-ddns kea-dhcp4
systemctl is-enabled kea-dhcp-ddns kea-dhcp4
ss -lunp | grep -E ':(67|53001)\b'
```

![Службы](images/module-B/08/cod-srv-kea-services-check.png)

```bash
tail -n 20 /var/log/kea/kea-dhcp4.log
tail -n 20 /var/log/kea/kea-dhcp-ddns.log
journalctl -u kea-dhcp4 -u kea-dhcp-ddns -n 60 --no-pager
```

![Логи](images/module-B/08/cod-srv-kea-logs-check.png)

![Журнал systemd](images/module-B/08/cod-srv-kea-journal-check.png)

Обе службы active/enabled, DHCP слушает 192.168.10.3:67, D2 — 127.0.0.1:53001. Предупреждения многопоточности не препятствовали работе.

## Этап 14. COD-ADMIN: DHCP, DDNS и административный доступ

### 14.1. Сеть и получение аренды

Фактическая ОС — ALT Workstation 10.1 (p10). Сетевой профиль NetworkManager — System ens18. Клиент автоматически получил 192.168.10.100/24, шлюз 192.168.10.1, DNS 192.168.10.3 и суффикс cod.ssa.prof. Вручную адрес не назначаем.

```bash
hostname -f
cat /etc/os-release
ip -br a
ip -br link
ip route
cat /etc/resolv.conf
```

![Сеть](images/module-B/04/cod-admin-network-before.png)

```bash
systemctl is-active NetworkManager
systemctl is-active network
nmcli device status
nmcli connection show
ls -la /etc/net/ifaces/
nmcli -f ipv4.method,ipv4.dhcp-send-hostname,ipv4.dhcp-hostname,ipv4.dhcp-fqdn connection show "System ens18"
nmcli -p -f IP4,DHCP4 device show ens18
```

![NetworkManager](images/module-B/08/cod-admin-network-manager-before.png)

Метод auto, отправка имени включена, DHCP server identifier 192.168.10.3. При необходимости на аналогичном клиенте настроить профиль на auto и отправку имени, но на стенде это не потребовалось.

### 14.2. master и sudo

```bash
rpm -q sudo openssh-clients bind-utils NetworkManager
id master
```

![Пакеты](images/module-B/01/cod-admin-packages-before.png)

```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
usermod -aG wheel master
control sudo wheelonly
chmod 0400 /etc/sudoers
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
id master
control sudo
visudo -c
sudo -l -U master
su - master
whoami
sudo -k
sudo whoami
hostname -f
```

Пароль согласно заданию. Подтверждены группа wheel, PASSWD: ALL и результат sudo whoami — root. Отдельные снимки этих проверок пока не загружены.

### 14.3. Комплексная проверка SSH

> Если штатное зеркало ALT работает медленно или недоступно, перед установкой пакетов воспользуйтесь разделом [«Ускорение загрузки пакетов ALT Linux»](#дополнительно-ускорение-загрузки-пакетов-alt-linux). При нормальной скорости зеркало не менять; сохранить исходную ветку p10/p11.

От root:

```bash
apt-get update
apt-get install -y sshpass
su - master
```

От master выполнить блок целиком, пароль вводится один раз:

```bash
(
read -rsp "SSH password: " SSHPASS
export SSHPASS
clear
printf "%-30s %s\n" "DEVICE" "SSH AUTH"
echo "----------------------------------------"
for host in \
cod-srv.cod.ssa.prof \
cod-sw-core.cod.ssa.prof \
192.168.10.1 \
gw-core.ssa.prof \
gw-1.ssa.prof \
gw-2.ssa.prof \
gw-3.ssa.prof \
provider-gw.ssa.prof \
provider-sw.ssa.prof \
zspd-sw.ssa.prof
do
    result=$(timeout 8 sshpass -e ssh -4 -v -N \
        -o ConnectTimeout=4 \
        -o StrictHostKeyChecking=accept-new \
        -o NumberOfPasswordPrompts=1 \
        master@"$host" 2>&1)
    if echo "$result" | grep -Eq 'Authenticated to |Authentication succeeded'
    then
        printf "%-30s \033[1;32m[ OK ]\033[0m\n" "$host"
    else
        printf "%-30s \033[1;31m[FAIL]\033[0m\n" "$host"
    fi
done
unset SSHPASS
echo "----------------------------------------"
)
```

![SSH 10 из 10](images/module-B/01/cod-admin-ssh-all-check.png)

Подтверждена аутентификация на 10 устройствах, не выполнение административных команд на каждом из них. Вариант с отправкой exit через интерактивный терминал EcoRouterOS давал ложный тайм-аут. Ключи неизвестных хостов принимаются автоматически только в данном учебном стенде; в рабочей сети проверять отпечатки заранее.

### 14.4. DDNS: диагностика отсутствующей PTR

На COD-ADMIN:

```bash
dig @192.168.10.3 cod-admin.cod.ssa.prof A +short
dig @192.168.10.3 -x 192.168.10.100
dig @192.168.10.3 cod-admin.cod.ssa.prof DHCID +short
```

![Исходный NXDOMAIN](images/module-B/08/cod-admin-ddns-ptr-debug.png)

На COD-SRV:

```bash
journalctl -u bind --since today --no-pager | grep -Ei 'update|denied|refused|error|100.10.168.192' | tail -n 30
head -n 1 /var/lib/kea/kea-leases4.csv
grep '^192.168.10.100,' /var/lib/kea/kea-leases4.csv
ls -la /etc/bind/zone/dynamic/
cat /etc/bind/local.conf
```

![REFUSED](images/module-B/08/cod-srv-bind-ddns-debug.png)

![Аренда, fqdn_fwd=1, fqdn_rev=1](images/module-B/08/cod-srv-kea-lease-check.png)

![Исходная политика](images/module-B/08/cod-srv-bind-update-policy-check.png)

Если использовали старое правило zonesub PTR, заменить его на проверенное zonesub ANY. Это расширяет типы разрешённых обновлений только для обладателя TSIG-ключа в обратной зоне COD. Для более строгой промышленной политики необходима отдельная проверка минимально достаточных разрешений. При выполнении исправленного этапа 12 этот шаг пропускается.

```bash
cp -a /etc/bind/local.conf /root/local.conf.before-ptr-fix
sed -i 's/grant kea-ddns zonesub PTR;/grant kea-ddns zonesub ANY;/' /etc/bind/local.conf
named-checkconf -z
rndc reconfig
systemctl is-active bind
rndc status
```

### 14.5. Итоговая проверка

На локальной консоли COD-ADMIN от root (не через SSH):

```bash
nmcli connection down "System ens18"
sleep 3
nmcli connection up "System ens18"
sleep 5
date
ip -br a
dig @192.168.10.3 cod-admin.cod.ssa.prof A +short
dig @192.168.10.3 -x 192.168.10.100 +short
```

![A и PTR](images/module-B/08/cod-admin-ddns-final-check.png)

Если адрес изменился, проверять PTR для фактически полученного адреса. Повторное подключение может использовать существующую аренду без немедленного DDNS; на стенде следующая попытка успешно обновила записи.

На COD-SRV:

```bash
date
tail -n 40 /var/log/kea/kea-dhcp4.log
tail -n 40 /var/log/kea/kea-dhcp-ddns.log
```

![Обновление аренды](images/module-B/08/cod-srv-kea-dhcp4-renew-check.png)

![Успех DDNS](images/module-B/08/cod-srv-kea-ddns-success.png)

11.12.2026 в 09:24:25 зафиксирован DHCP_DDNS_ADD_SUCCEEDED, Forward Change: yes, Reverse Change: yes. A и PTR подтверждены запросами клиента, ручного внесения записи не было. DHCP и DDNS выполнены. Доступ в Интернет с COD-ADMIN подтверждён; ping GW-CORE ранее не прошёл, но последующая SSH-аутентификация успешна. Перезагрузка не проводилась. NTP на COD-ADMIN, COD-SRV и COD-SW-CORE подтверждён на этапе 15.



### 14.6. Дополнительно: отключение заставки и энергосбережения COD-ADMIN

Необязательная настройка для удобства работы на изолированном конкурсном стенде. На обычной рабочей станции отключение автоматической блокировки нежелательно.

На COD-ADMIN открыть локальный терминал графического сеанса MATE. Команды gsettings и xset выполняются от пользователя рабочего стола, на нашем стенде user, не от root и не через SSH.

```bash
whoami
echo "$XDG_CURRENT_DESKTOP"
echo "$DISPLAY"
loginctl list-sessions

gsettings set org.mate.screensaver idle-activation-enabled false
gsettings set org.mate.screensaver lock-enabled false
gsettings set org.mate.power-manager sleep-display-ac 0
gsettings set org.mate.power-manager sleep-display-battery 0
gsettings set org.mate.power-manager sleep-computer-ac 0
gsettings set org.mate.power-manager sleep-computer-battery 0
gsettings set org.mate.power-manager idle-dim-ac false
gsettings set org.mate.power-manager idle-dim-battery false

xset s off
xset s noblank
xset -dpms

mkdir -p ~/.config/autostart
cat > ~/.config/autostart/disable-display-sleep.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Disable display sleep
Exec=sh -c "xset s off; xset s noblank; xset -dpms"
Terminal=false
X-MATE-Autostart-enabled=true
EOF
```

От root (либо с разрешением системной политики):

```bash
systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

Проверка из графического сеанса:

```bash
gsettings list-recursively org.mate.screensaver | grep -E 'idle-activation-enabled|lock-enabled'
gsettings list-recursively org.mate.power-manager | grep -E 'sleep-display|sleep-computer|idle-dim'
xset q
```

Подтверждены idle-activation-enabled=false, lock-enabled=false, таймеры AC/battery=0, idle-dim=false, X11 timeout=0, DPMS Disabled, создание файла автозапуска и пяти масок systemd. На проверочном скриншоте таймер дисплея UPS ещё равен 600; при необходимости дополнительно выполнить gsettings set org.mate.power-manager sleep-display-ups 0 (пока не подтверждено). После повторного входа настройки ещё не проверялись.

Для проверки масок:

```bash
systemctl is-enabled sleep.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

Для возврата возможности сна от root:

```bash
systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
```

![cod-admin-power-autostart-config](images/module-B/01/cod-admin-power-autostart-config.png)

![cod-admin-power-settings-check](images/module-B/01/cod-admin-power-settings-check.png)


## Этап 15. Дополнительная синхронизация времени устройств COD

Пункт 9.2 требует синхронизацию PROVIDER-* и ZSPD-*. Для COD выполняем дополнительно перед настройкой сертификатов и сервисов. На COD-ADMIN, COD-SRV и COD-SW-CORE от root:

```bash
rpm -q chrony
```

**Только если штатное зеркало медленное или недоступно:** сменить зеркало, сохранив ветку p10/p11. При нормальной скорости пропустить этот блок.

```bash
cp -a /etc/apt /root/apt-backup-$(date +%F-%H%M%S)
find /etc/apt -type f -name '*.list' -exec \
sed -i -E 's|https?://ftp\.altlinux\.org(/pub/distributions/ALTLinux)?|http://mirror.yandex.ru/altlinux|g' {} +
apt-repo list
```

При необходимости установки или обновления chrony:

```bash
apt-get update
apt-get install -y chrony
```

На COD-ADMIN подтверждено зеркало mirror.yandex.ru, ветка p10, скорость загрузки пакета 122 КБ/с.

```bash
timedatectl set-timezone Europe/Moscow
cp -a /etc/chrony.conf /root/chrony.conf.bak
control chrony client
sed -i -E 's/^[[:space:]]*(pool|server|peer|local|allow)[[:space:]]/#&/' /etc/chrony.conf
echo 'server 44.44.44.44 iburst' >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
```

```bash
hostname -f
control chrony
grep -Ev '^#|^$' /etc/chrony.conf
chronyc waitsync 30
timedatectl
chronyc sources -n
chronyc tracking
systemctl is-active chronyd
systemctl is-enabled chronyd
```

### COD-ADMIN

![Установка и настройка](images/module-B/09/cod-admin-ntp-install-config.png)

![Конфигурация](images/module-B/09/cod-admin-ntp-config.png)

![Синхронизация](images/module-B/09/cod-admin-ntp-check.png)

### COD-SRV

![Установка и настройка](images/module-B/09/cod-srv-ntp-install-config.png)

![Конфигурация](images/module-B/09/cod-srv-ntp-config.png)

![Синхронизация](images/module-B/09/cod-srv-ntp-check.png)

### COD-SW-CORE

![Установка и настройка](images/module-B/09/cod-sw-core-ntp-install-config.png)

![Конфигурация](images/module-B/09/cod-sw-core-ntp-config.png)

![Синхронизация](images/module-B/09/cod-sw-core-ntp-check.png)

На всех трёх устройствах подтверждены Europe/Moscow, источник ^* 44.44.44.44 (stratum 5), локальный stratum 6, Leap status Normal, chronyd active/enabled. Перезагрузка не проводилась. Этап выполнен.

## Этап 16. DATA — устройство хранения данных (серверная часть выполнена)


### 16.3. Исходная диагностика DATA

На консоли DATA от root. Короткое имя data оставляем согласно пункту 1.1.4; DNS-имя data.cod.ssa.prof уже создано на COD-SRV.

```bash
hostname -f
cat /etc/os-release
ip -br a
ip -br link
ip route
cat /etc/resolv.conf
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
cat /proc/mdstat
rpm -q mdadm targetcli vsftpd chrony sudo openssh-server
ls -la /etc/net/ifaces/
```

![data-network-before](images/module-B/04/data-network-before.png)

![data-storage-before](images/module-B/11/data-storage-before.png)

### 16.4–16.5. Адресация VLAN 20, DNS и связность

На стенде интерфейс ens18. На конкурсе сначала сверить имя через ip -br link. Выполнять на локальной консоли, чтобы не потерять SSH при изменении сети.

```bash
cp -a /etc/net /root/net-backup-$(date +%F-%H%M%S)
mkdir -p /etc/net/ifaces/ens18
cat > /etc/net/ifaces/ens18/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
echo '192.168.20.2/24' > /etc/net/ifaces/ens18/ipv4address
echo 'default via 192.168.20.1' > /etc/net/ifaces/ens18/ipv4route
cat > /etc/net/ifaces/ens18/resolv.conf <<'EOF'
search cod.ssa.prof
nameserver 192.168.10.3
EOF
```

![data-network-config](images/module-B/04/data-network-config.png)

```bash
cat /etc/net/ifaces/ens18/{options,ipv4address,ipv4route,resolv.conf}
```

![data-network-config-check](images/module-B/04/data-network-config-check.png)

```bash
systemctl restart network
ip -br a
ip route
cat /etc/resolv.conf
```

![data-network-check](images/module-B/04/data-network-check.png)

```bash
ping -c 3 192.168.20.1
ping -c 3 cod-srv.cod.ssa.prof
ping -c 3 44.44.44.44
ping -c 3 77.88.8.8
ping -4 -c 3 ya.ru
```

![data-connectivity-check](images/module-B/04/data-connectivity-check.png)

Все пять проверок без потерь; межвлановая связность и выход из VLAN 20 в Интернет подтверждены функционально.

### 16.6. Пакеты и необязательная смена зеркала ALT

Только при низкой скорости или недоступности штатного репозитория выполняем следующий блок. Ветка p11 сохраняется. При нормальной скорости пропустить смену зеркала.

```bash
cp -a /etc/apt /root/apt-backup-$(date +%F-%H%M%S)
find /etc/apt -type f -name '*.list' -exec sed -i -E 's|https?://ftp\.altlinux\.org(/pub/distributions/ALTLinux)?|http://mirror.yandex.ru/altlinux|g' {} +
apt-repo list
time apt-get update
```

![data-apt-mirror-update](images/module-B/11/data-apt-mirror-update.png)

57,1 МБ за 1 мин 45 с, средняя скорость 543 КБ/с; полное обновление индексов 4 мин 5 с. В случае нормальной скорости достаточно обычного apt-get update.

```bash
apt-get install -y mdadm targetcli vsftpd chrony sudo openssh-server bind-utils
rpm -q mdadm targetcli vsftpd chrony sudo openssh-server bind-utils
```

![data-packages-install](images/module-B/11/data-packages-install.png)

### 16.7–16.8. Проверка DNS

```bash
dig data.cod.ssa.prof A +short
dig -x 192.168.20.2 +short
dig ya.ru +short
```

![data-dns-check](images/module-B/07/data-dns-check.png)

```bash
dig @192.168.10.3 data.cod.ssa.prof A
dig @192.168.10.3 -x 192.168.20.2 +short
getent hosts data.cod.ssa.prof
```

![data-dns-final-check](images/module-B/07/data-dns-final-check.png)

A = 192.168.20.2, PTR = data.cod.ssa.prof, системное разрешение подтверждено.

### 16.9. Master и sudo

```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
usermod -aG wheel master
control sudo wheelonly
```

Пароль согласно заданию.

![data-master-create](images/module-B/01/data-master-create.png)

```bash
mkdir -p /etc/sudoers.d
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers
visudo -c
```

![data-sudo-config](images/module-B/01/data-sudo-config.png)

На p11 после control sudo wheelonly возможно предупреждение о правах 99-sudopw. Если файл существует, исправляем до итоговой проверки:

```bash
if [ -f /etc/sudoers.d/99-sudopw ]; then
    chown root:root /etc/sudoers.d/99-sudopw
    chmod 0400 /etc/sudoers.d/99-sudopw
fi
visudo -c
```

![data-sudo-permissions-fix](images/module-B/01/data-sudo-permissions-fix.png)

```bash
id master
control sudo
ls -l /etc/sudoers.d/
visudo -c
sudo -l -U master
```

![data-master-sudo-check](images/module-B/01/data-master-sudo-check.png)

```bash
su - master
sudo -k
sudo whoami
```

![data-master-sudo-test](images/module-B/01/data-master-sudo-test.png)

Получен root после ввода пароля. Предупреждение unused User_Alias не препятствует работе. Выходим из оболочки master командой exit.

### 16.10. SSH

```bash
sshd -t && systemctl enable --now sshd
systemctl is-active sshd
systemctl is-enabled sshd
sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication) '
ss -lntp | grep ':22'
```

![data-ssh-config-check](images/module-B/01/data-ssh-config-check.png)

На COD-ADMIN:

```bash
ssh master@data.cod.ssa.prof
sudo -i
whoami
hostname
ip -br a
```

![data-ssh-remote-sudo-check](images/module-B/01/data-ssh-remote-sudo-check.png)

Удалённая аутентификация и повышение привилегий подтверждены.

### 16.11. Дополнительная синхронизация времени

На DATA от root:

```bash
timedatectl set-timezone Europe/Moscow
cp -a /etc/chrony.conf /root/chrony.conf.bak
control chrony client
sed -i -E 's/^[[:space:]]*(pool|server|peer|local|allow)[[:space:]]/#&/' /etc/chrony.conf
echo 'server 44.44.44.44 iburst' >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc waitsync 30
```

![data-ntp-config](images/module-B/09/data-ntp-config.png)

```bash
control chrony
grep -Ev '^#|^$' /etc/chrony.conf
timedatectl
chronyc sources -n
chronyc tracking
systemctl is-active chronyd
systemctl is-enabled chronyd
```

![data-ntp-check](images/module-B/09/data-ntp-check.png)

### 16.12. RAID 0 (пункты 11.1–11.3)

> 11.1. Используйте хост DATA;
>
> 11.2. Добавьте 2 дополнительных диска по 10 ГБ к хосту DATA;
>
> 11.3. Диски сгруппируйте в исполнении RAID 0;

> [!CAUTION]
> **Имена дисков на каждом стенде могут отличаться!** Нельзя копировать команду создания RAID без предварительной проверки. На нашем стенде системный диск — /dev/sdc (20 ГБ, разделы swap и ext4, смонтированный в /), дополнительные диски — /dev/sda и /dev/sdb (по 10 ГБ). На другом стенде системным может оказаться /dev/sda или /dev/sdb. Сверьте размер, тип, разделы, точки монтирования, модель и серийный номер (если доступен). Не используйте системный диск, его разделы, занятые диски и носители с необходимыми данными. Имена в команде ниже — пример для проверенного учебного стенда, а не универсальные значения. После перезагрузки имена также могут измениться. Конфигурацию массива сохраняйте по UUID.

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL,SERIAL
findmnt /
ls -l /dev/disk/by-id/
cat /proc/mdstat
# Только после определения двух дополнительных дисков; здесь sda и sdb — пример:
wipefs -n /dev/sda /dev/sdb
mdadm --examine /dev/sda /dev/sdb
```

![data-disks-preflight](images/module-B/11/data-disks-preflight.png)

![data-raid0-preflight](images/module-B/11/data-raid0-preflight.png)

На нашем стенде два дополнительных диска уже предоставлены организатором, сигнатуры и метаданные RAID не обнаружены. Только после проверки фактических имён выполняем от root на DATA:

```bash
mdadm --create /dev/md0 --level=0 --raid-devices=2 --metadata=1.2 /dev/sda /dev/sdb
cat /proc/mdstat
mdadm --detail /dev/md0
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

![data-raid0-create-check](images/module-B/11/data-raid0-create-check.png)

Подтверждены RAID 0, 19.98 GiB, два активных диска, Failed Devices 0, State clean, chunk 512 KiB. Файловую систему не создаём: массив предназначен для блочного хранилища iSCSI.

```bash
if [ -f /etc/mdadm.conf ]; then
    cp -a /etc/mdadm.conf /root/mdadm.conf.bak
fi
ARRAY_LINE="$(mdadm --detail --scan /dev/md0)"
if [ -n "$ARRAY_LINE" ]; then
    grep -Fxq "$ARRAY_LINE" /etc/mdadm.conf 2>/dev/null || echo "$ARRAY_LINE" >> /etc/mdadm.conf
fi
mdadm --detail --scan
cat /etc/mdadm.conf
```

![data-raid0-persistent-config](images/module-B/11/data-raid0-persistent-config.png)

Запись ARRAY с UUID подтверждена; восстановление после перезагрузки проверено в 16.16.



### 16.14. iSCSI (пункты 11.4–11.4.1)

> 11.4. Используйте протокол iSCSI:
>
> 11.4.1. Используйте имя цели iqn.2026-<ТЕКУЩИЙ_МЕСЯЦ>.prof.ssa.cod:data

> [!IMPORTANT]
> Месяц в IQN цели выбирается согласно конкурсному заданию. На стенде в декабре 2026 года использован 12. Не копируйте месяц автоматически. Год 2026 указан в самом задании.

На DATA (192.168.20.2) от root, после создания RAID 0 и установки targetcli:

![data-iscsi-before](images/module-B/11/data-iscsi-before.png)

```bash
targetcli ls
targetcli /backstores/block create name=data dev=/dev/md0
targetcli /backstores/block ls
targetcli /iscsi create iqn.2026-12.prof.ssa.cod:data
targetcli /iscsi ls
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/luns create /backstores/block/data
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/luns ls
```

![data-iscsi-backstore-create](images/module-B/11/data-iscsi-backstore-create.png)

![data-iscsi-target-create](images/module-B/11/data-iscsi-target-create.png)

![data-iscsi-lun-create](images/module-B/11/data-iscsi-lun-create.png)

Проверяем автоматически созданный портал:

```bash
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/portals ls
```

![data-iscsi-portal-error](images/module-B/11/data-iscsi-portal-error.png)

На targetcli 3.0.2 был создан [::0]:3260. Попытка удалить 0.0.0.0 завершилась No such NetworkPortal, а создание конкретного IPv4-портала при существующем wildcard — Invalid argument. Удаляем фактически существующий портал (если на другом стенде отображается 0.0.0.0, используем его вместо ::0):

```bash
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/portals delete ::0 3260
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/portals ls
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/portals create 192.168.20.2 3260
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/portals ls
ss -lntp | grep ':3260'
```

![data-iscsi-portal-fix](images/module-B/11/data-iscsi-portal-fix.png)

> [!CAUTION]
> **IQN инициатора на конкурсном стенде будет отличаться.** Его нужно получить непосредственно на NODE, а не на DATA. Не копируйте лабораторный IQN из примера. На NODE от root выполните:

```bash
cat /etc/iscsi/initiatorname.iscsi
```

![node-iscsi-initiator-check](images/module-B/10/node-iscsi-initiator-check.png)

Скопируйте значение после InitiatorName= целиком, без самого префикса. Если файла нет, проверьте наличие и настройку iSCSI-инициатора на NODE. Не заменяйте существующий IQN произвольно.

На DATA создаём ACL, подставляя фактическое значение с NODE. Следующая команда содержит только пример с нашего стенда:

```bash
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/acls create iqn.2001-04.ru.alt:01:cedbf6d27813
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1 set attribute generate_node_acls=0 authentication=0
targetcli /iscsi/iqn.2026-12.prof.ssa.cod:data/tpg1/acls ls
```

![data-iscsi-acl-create](images/module-B/11/data-iscsi-acl-create.png)

Подтверждён mapped_lun0 с доступом rw. ACL по IQN не является криптографической аутентификацией; CHAP в задании не указан.

![data-iscsi-service-before](images/module-B/11/data-iscsi-service-before.png)

![data-iscsi-config-check](images/module-B/11/data-iscsi-config-check.png)

Сохранение и зависимости systemd:

```bash
targetcli saveconfig
systemctl cat target.service
mkdir -p /etc/systemd/system/target.service.d
cat > /etc/systemd/system/target.service.d/override.conf <<'EOF'
[Unit]
Requires=dev-md0.device
After=dev-md0.device network.service network-online.target
Wants=network-online.target
EOF
mkdir -p /etc/systemd/system/dev-md0.device.d
cat > /etc/systemd/system/dev-md0.device.d/timeout.conf <<'EOF'
[Unit]
JobTimeoutSec=180s
JobRunningTimeoutSec=180s
EOF
systemctl daemon-reload
systemctl show dev-md0.device -p JobTimeoutUSec -p JobRunningTimeoutUSec
systemctl cat target.service
systemctl status dev-md0.device --no-pager
targetcli saveconfig
systemctl enable target.service
targetcli ls
systemctl is-enabled target.service
ss -lntp | grep ':3260'
ls -lh /etc/target/saveconfig.json
```

![data-iscsi-service-override-create](images/module-B/11/data-iscsi-service-override-create.png)

![data-iscsi-service-override](images/module-B/11/data-iscsi-service-override.png)

![Проверка тайм-аута RAID 180 секунд](images/module-B/11/data-iscsi-device-timeout-check.png)

![data-iscsi-saveconfig](images/module-B/11/data-iscsi-saveconfig.png)

![data-iscsi-final-check](images/module-B/11/data-iscsi-final-check.png)

Подтверждены backstore data на /dev/md0, LUN 0, единственный ACL NODE, портал 192.168.20.2:3260, сохранённый saveconfig.json и автозагрузка target.service. Службу восстановления при первоначальном создании не запускаем повторно: конфигурация LIO уже активна в ядре. Тайм-аут 180 секунд проверен после обновления ядра DATA и контрольной перезагрузки: RAID и LIO восстановились автоматически. При отсутствии цели после загрузки не выполнять saveconfig поверх пустой конфигурации. Проверка после перезагрузки подтверждена в 16.16; подключение NODE — в этапе 17.

### 16.15. FTP (пункты 11.5–11.5.3)

> 11.5. Установите Very Secure FTP Daemon:
>
> 11.5.1. Включите анонимный доступ;
>
> 11.5.2. Разрешите подключение с хоста COD-ADMIN;
>
> 11.5.3. Корневой каталог FTP должен быть /var/ftp/.

```bash
rpm -q vsftpd
rpm -qc vsftpd
systemctl cat vsftpd.service
ls -ld /var/ftp
```

![data-ftp-before](images/module-B/11/data-ftp-before.png)

На стенде установлен vsftpd 3.0.5-alt1. Проверяем пути:

```bash
ls -ld /var/ftp
ls -l /etc/vsftpd.conf /etc/vsftpd/conf
readlink -f /etc/vsftpd.conf
getent passwd ftp
```

![data-ftp-config-path](images/module-B/11/data-ftp-config-path.png)

Подтверждены штатные ссылки /etc/vsftpd.conf → /etc/vsftpd/conf и /var/ftp → /srv/public. Не удалять ссылки; anon_root=/var/ftp соответствует заданию.

```bash
mkdir -p /var/ftp/pub
chown root:root /var/ftp /var/ftp/pub
chmod 0755 /var/ftp /var/ftp/pub
echo 'DATA FTP server - Regional SSA Championship 2027' > /var/ftp/pub/test.txt
chmod 0644 /var/ftp/pub/test.txt
ls -ld /var/ftp /var/ftp/pub
ls -l /var/ftp/pub
cat /var/ftp/pub/test.txt
```

![data-ftp-directory-create](images/module-B/11/data-ftp-directory-create.png)

![data-ftp-directory-check](images/module-B/11/data-ftp-directory-check.png)

```bash
if [ -f /etc/vsftpd.conf ]; then
    cp -aL /etc/vsftpd.conf /root/vsftpd.conf.bak
fi
cat > /etc/vsftpd.conf <<'EOF'
listen=YES
listen_ipv6=NO
listen_address=192.168.20.2
listen_port=21
anonymous_enable=YES
local_enable=NO
write_enable=NO
anon_root=/var/ftp
no_anon_password=YES
anon_world_readable_only=YES
anon_upload_enable=NO
anon_mkdir_write_enable=NO
anon_other_write_enable=NO
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
xferlog_enable=YES
ftpd_banner=DATA FTP Server
EOF
cat /etc/vsftpd.conf
```

![data-ftp-config-create](images/module-B/11/data-ftp-config-create.png)

![data-ftp-config](images/module-B/11/data-ftp-config.png)

```bash
systemctl enable --now vsftpd
systemctl status vsftpd --no-pager -l
systemctl is-active vsftpd
systemctl is-enabled vsftpd
ss -lntp | grep ':21'
journalctl -u vsftpd -n 40 --no-pager
```

![data-ftp-service-start](images/module-B/11/data-ftp-service-start.png)

![data-ftp-service-check](images/module-B/11/data-ftp-service-check.png)

![data-ftp-journal-check](images/module-B/11/data-ftp-journal-check.png)

На COD-ADMIN:

```bash
hostname
curl --connect-timeout 10 --max-time 30 --user anonymous: ftp://data.cod.ssa.prof/
curl --user anonymous: ftp://data.cod.ssa.prof/pub/
curl --user anonymous: ftp://data.cod.ssa.prof/pub/test.txt
```

![cod-admin-ftp-access-check](images/module-B/11/cod-admin-ftp-access-check.png)

Анонимный просмотр каталога и скачивание файла подтверждены. Запись запрещена конфигурацией; отдельная попытка записи не проводилась. Требование разрешить COD-ADMIN выполнено; эксклюзивный запрет остальным хостам заданием не установлен.

### 16.16. Проверка сохранности после перезагрузки DATA

До подключения NODE, при отсутствии активных сессий iSCSI:

```bash
hostname
cat /proc/mdstat
targetcli ls
systemctl is-enabled target.service vsftpd sshd chronyd
targetcli sessions
```

![data-before-reboot](images/module-B/11/data-before-reboot.png)

Если сессий нет, перезагрузить только гостевую ОС DATA:

```bash
sync
systemctl reboot
```

После загрузки подключаемся с COD-ADMIN по SSH под master и выполняем sudo -i.

```bash
hostname
uptime
ip -br a
ip route
cat /etc/resolv.conf
cat /proc/mdstat
mdadm --detail /dev/md0
```

![data-network-raid-after-reboot](images/module-B/11/data-network-raid-after-reboot.png)

```bash
systemctl status target.service --no-pager -l
targetcli ls
systemctl is-active sshd chronyd vsftpd target.service
systemctl is-enabled sshd chronyd vsftpd target.service
ss -lntp | grep -E ':(21|22|3260)[[:space:]]'
chronyc sources -n
```

![data-services-after-reboot](images/module-B/11/data-services-after-reboot.png)

На COD-ADMIN:

```bash
hostname
curl --user anonymous: ftp://data.cod.ssa.prof/
curl --user anonymous: ftp://data.cod.ssa.prof/pub/test.txt
```

![cod-admin-ftp-after-reboot](images/module-B/11/cod-admin-ftp-after-reboot.png)

11.12.2026 после перезагрузки автоматически восстановились адресация, RAID 0 с прежним UUID, iSCSI (target.service active/exited, status=0/SUCCESS), ACL, LUN и портал, SSH, NTP (Reach 377), FTP и чтение файла с COD-ADMIN. Серверная часть пункта 11 выполнена. Фактическое подключение iSCSI на NODE и создание LVM поверх LUN подтверждены в этапе 17. Кибер Бэкап (пункт 15) предстоит позднее.

 /etc/chrony.conf
timedatectl
chronyc sources -n
chronyc tracking
systemctl is-active chronyd
systemctl is-enabled chronyd
```

![data-ntp-check](images/module-B/09/data-ntp-check.png)

Источник 44.44.44.44 выбран, локальный stratum 6, Moscow, службы active/enabled.



## Этап 17. NODE — Альт Виртуализация (кроме доверенного HTTPS)

> 10.1. В качестве сервера виртуализации используйте NODE:
>
> 10.2. На узле настройте сетевой мост:
>
> 10.2.1. Используйте имя vmbr0;
>
> 10.2.2. Настройте взаимосвязь сетевого моста с сетью COD;
>
> 10.2.3. Назначьте сетевому мосту IP адрес.
>
> 10.3. Добавьте цели iSCSI:
>
> 10.3.1. Используйте ID с именем iscsi;
>
> 10.3.2. Не используйте LUN напрямую.
>
> 10.4. При обращении с COD-ADMIN к веб-интерфейсу сервера виртуализации, не должно отображаться ошибок и предупреждений:
>
> 10.4.1. Используйте сертификаты центра сертификации;
>
> 10.4.2. Веб интерфейс должен быть доступен как по DNS имени, так и по IP адресу.

### 17.1–17.6. Диагностика

На NODE, не на внешнем гипервизоре. На тренировочном стенде установлена ALT Virtualization PVE Edition 11.1 p11, PVE 9.1-4/alt1, ядро 6.12.74-6.12-alt1. Настройки установщика не являются частью конкурсного решения. На чемпионате исходные имя и сеть могут быть пустыми или другими. Ниже приведены команды для настройки; на стенде мост и короткое имя уже существовали, поэтому создание из пустой конфигурации и изменение короткого имени фактически не проверялись.

```bash
hostname -f
cat /etc/os-release
pveversion
uname -r
ip -br a
ip -br link
ip route
```

![node-system-network-before](images/module-B/10/node-system-network-before.png)

```bash
cat /etc/network/interfaces
ls -la /etc/net/ifaces/
cat /etc/hosts
cat /etc/resolv.conf
command -v ifreload
systemctl is-active network
systemctl is-active networking
```

![node-network-config-before](images/module-B/10/node-network-config-before.png)

Используется ifupdown2, networking active, ETCNet не используется.

```bash
apt-repo list
rpm -q chrony sudo openssh-server open-iscsi ifupdown2
```

![node-packages-before](images/module-B/10/node-packages-before.png)

```bash
pvesm status
cat /etc/pve/storage.cfg
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
pvs
vgs
lvs
```

![node-storage-before](images/module-B/10/node-storage-before.png)

```bash
cat /etc/iscsi/initiatorname.iscsi
iscsiadm --version
systemctl status iscsid --no-pager
iscsiadm -m session
```

![node-iscsi-initiator-check](images/module-B/10/node-iscsi-initiator-check.png)

IQN инициатора всегда считывать на фактическом NODE; пример ALT: iqn.2001-04.ru.alt:01:cedbf6d27813.

```bash
systemctl is-active pve-cluster pvedaemon pveproxy pvestatd
ss -lntp | grep ':8006'
```

![node-pve-services-before](images/module-B/10/node-pve-services-before.png)

### 17.7. Имя узла

На локальной консоли root. Проверить, что узел одиночный, без ВМ и контейнеров. Если имеется /etc/pve/corosync.conf, не применять процедуру переименования одиночного узла.

```bash
hostname
hostname -f
cat /etc/hostname
cat /etc/hosts
qm list
pct list
ls -l /etc/pve/nodes/
```

![node-hostname-before](images/module-B/10/node-hostname-before.png)

```bash
cp -a /etc/hostname /root/hostname.before-cod.bak
cp -a /etc/hosts /root/hosts.before-cod.bak
hostnamectl set-hostname node.cod.ssa.prof
```

![node-hostname-set](images/module-B/10/node-hostname-set.png)

Для чистого узла записать следующее (сохранить иные необходимые записи, если они есть):

```bash
cat > /etc/hosts <<'EOF'
127.0.0.1 localhost.localdomain localhost
192.168.10.4 node.cod.ssa.prof node

::1 localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
EOF
```

![node-hosts-config](images/module-B/10/node-hosts-config.png)

```bash
hostnamectl
cat /etc/hostname
cat /etc/hosts
getent hosts node.cod.ssa.prof
```

![node-hostname-config](images/module-B/10/node-hostname-config.png)

Если короткое имя действительно отличается от node, после настройки сети выполнить контрольную перезагрузку пустого одиночного узла и проверить /etc/pve/local, службы и каталог nodes/node. Не удалять старые каталоги с конфигурациями ВМ. Такой сценарий требует дополнительной практической проверки; на нашем стенде короткое имя node уже было правильным.

### 17.8. Мост vmbr0 с нуля


```bash
ip -br link
ip -br a
bridge link
```

![node-bridge-before](images/module-B/10/node-bridge-before.png)

**Имя физического интерфейса может отличаться!** На стенде ens18. Подставить фактическое имя порта сети COD. Порт COD-SW-CORE работает в Access VLAN 10, тегирование на NODE не требуется. На чистом узле выполнить на консоли; при наличии других необходимых интерфейсов сохранить их конфигурацию.

```bash
cp -a /etc/network/interfaces /root/interfaces.before-cod.bak
cat > /etc/network/interfaces <<'EOF'
auto lo
iface lo inet loopback

iface ens18 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.10.4/24
        gateway 192.168.10.1
        bridge-ports ens18
        bridge-stp off
        bridge-fd 0
        dns-nameservers 192.168.10.3
        dns-search cod.ssa.prof

source /etc/network/interfaces.d/*
EOF
```

![node-vmbr0-config-create](images/module-B/10/node-vmbr0-config-create.png)

```bash
cat /etc/network/interfaces
```

![node-vmbr0-config](images/module-B/10/node-vmbr0-config.png)

```bash
ifreload -a
printf 'search cod.ssa.prof\nnameserver 192.168.10.3\n' | resolvconf -a vmbr0
resolvconf -u
hostname -f
ip -br a
ip route
bridge link
cat /etc/resolv.conf
systemctl is-active networking
```

![node-network-final-check](images/module-B/10/node-network-final-check.png)

IP назначается мосту, а не физическому порту. DNS задаётся в interfaces; resolv.conf генерируется автоматически.

### 17.9. Проверка связности и PVE

```bash
ping -c 3 192.168.10.1
ping -c 3 cod-srv.cod.ssa.prof
ping -c 3 data.cod.ssa.prof
ping -c 3 44.44.44.44
ping -c 3 77.88.8.8
ping -4 -c 3 ya.ru
```

![node-connectivity-check](images/module-B/10/node-connectivity-check.png)

```bash
hostname -s
hostname -f
getent ahostsv4 node.cod.ssa.prof
ip route get 44.44.44.44
ping -4 -c 5 -W 2 44.44.44.44
```

![node-hostname-ipv4-check](images/module-B/10/node-hostname-ipv4-check.png)

Первый ping до GW-CORE не ответил; повторный — 5/5, IPv4 имени 192.168.10.4.

```bash
ls -l /etc/pve/nodes/
readlink /etc/pve/local
systemctl is-active pve-cluster pvedaemon pveproxy pvestatd
pvesm status
ss -lntp | grep ':8006'
```

![node-pve-services-check](images/module-B/10/node-pve-services-check.png)

### 17.10. Master и sudo

Пакеты установлены. При отсутствии пакетов сначала apt-get update и apt-get install -y chrony sudo openssh-server open-iscsi. Только при медленном или недоступном зеркале p11:

```bash
cp -a /etc/apt /root/apt-backup-$(date +%F-%H%M%S)
find /etc/apt -type f -name '*.list' -exec sed -i -E 's|https?://ftp\.altlinux\.org(/pub/distributions/ALTLinux)?|http://mirror.yandex.ru/altlinux|g' {} +
apt-repo list
time apt-get update
```



На NODE смена зеркала не выполнялась; старое сообщение об ошибке обновления пакетов в GUI не диагностировано. Не делать dist-upgrade.

```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
usermod -aG wheel master
control sudo wheelonly
```

![node-master-create](images/module-B/01/node-master-create.png)

```bash
mkdir -p /etc/sudoers.d
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master /etc/sudoers
for file in /etc/sudoers.d/99-sudopw /etc/sudoers.d/zfs
do
    if [ -f "$file" ]; then
        chown root:root "$file"
        chmod 0400 "$file"
    fi
done
visudo -c
```

![node-sudo-config](images/module-B/01/node-sudo-config.png)

![node-sudo-permissions-fix](images/module-B/01/node-sudo-permissions-fix.png)

![node-sudo-universal-fix](images/module-B/01/node-sudo-universal-fix.png)

Первые два снимка показывают диагностику и исправление прав zfs; универсальный блок проверен. Не удалять штатные правила Ceph/ZFS.

```bash
id master
control sudo
ls -l /etc/sudoers.d/
visudo -c
sudo -l -U master
```

![node-master-sudo-check](images/module-B/01/node-master-sudo-check.png)

```bash
su - master
sudo -k
sudo whoami
```

![node-master-sudo-test](images/module-B/01/node-master-sudo-test.png)

Получен root. Выйти из оболочки master командой exit.

### 17.11. SSH

```bash
sshd -t && systemctl enable --now sshd
systemctl is-active sshd
systemctl is-enabled sshd
sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication) '
ss -lntp | grep ':22'
```

![node-ssh-config-check](images/module-B/01/node-ssh-config-check.png)

На COD-ADMIN:

```bash
ssh master@node.cod.ssa.prof
sudo -i
whoami
hostname -f
ip -br a
```

![node-ssh-remote-sudo-check](images/module-B/01/node-ssh-remote-sudo-check.png)

После переустановки при изменении SSH-ключа сверить новый отпечаток на консоли NODE (ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub), только затем удалить устаревшие записи known_hosts через ssh-keygen -R node.cod.ssa.prof и ssh-keygen -R 192.168.10.4.

### 17.12. NTP

```bash
timedatectl set-timezone Europe/Moscow
cp -a /etc/chrony.conf /root/chrony.conf.bak
control chrony client
sed -i -E 's/^[[:space:]]*(pool|server|peer|local|allow)[[:space:]]/#&/' /etc/chrony.conf
echo 'server 44.44.44.44 iburst' >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc waitsync 30
```

![node-ntp-config](images/module-B/09/node-ntp-config.png)

```bash
control chrony
grep -Ev '^#|^$' /etc/chrony.conf
timedatectl
chronyc sources -n
chronyc tracking
systemctl is-active chronyd
systemctl is-enabled chronyd
```

![node-ntp-check](images/module-B/09/node-ntp-check.png)

### 17.13–17.14. ACL и обнаружение iSCSI

На DATA должен быть настроен ACL с фактическим IQN инициатора Альт Виртуализации, полученным на NODE в этапе 17.1–17.6 (см. также 16.14). Если ACL уже создан правильно, ничего не менять. При необходимости исправления старого ACL сначала проверить `targetcli sessions`; при активных сессиях не изменять ACL без отдельной диагностики. Не копировать IQN другого стенда.

На NODE (месяц цели сверить с заданием и DATA):

```bash
systemctl start iscsid
iscsiadm -m discovery -t sendtargets -p 192.168.20.2:3260
pvesm scan iscsi 192.168.20.2
```

![node-iscsi-discovery](images/module-B/10/node-iscsi-discovery.png)

### 17.15–17.16. Добавление iSCSI

```bash
systemctl enable --now iscsid
systemctl is-active iscsid
systemctl is-enabled iscsid
```

![node-iscsid-service-check](images/module-B/10/node-iscsid-service-check.png)

На COD-ADMIN открыть https://node.cod.ssa.prof:8006, войти root@pam. Предупреждение сертификата устраняется на этапе CA.
![cod-admin-node-web-access](images/module-B/10/cod-admin-node-web-access.png)

Datacenter → Storage → Add → iSCSI. ID iscsi, Portal 192.168.20.2, Target выбрать обнаруженный iqn.2026-12.prof.ssa.cod:data, Enable включён, Use LUNs directly **выключен**.
![node-iscsi-storage-add](images/module-B/10/node-iscsi-storage-add.png)

Альтернативная команда (не выполнять после создания через GUI, отдельно не проверялась):

```bash
pvesm add iscsi iscsi --portal 192.168.20.2 --target iqn.2026-12.prof.ssa.cod:data --content none
```



```bash
cat /etc/pve/storage.cfg
pvesm status
iscsiadm -m session
```

![node-iscsi-storage-config-check](images/module-B/10/node-iscsi-storage-config-check.png)

Подтверждены content none и активная сессия; нулевой размер базового хранилища при content none нормален.

```bash
iscsiadm -m session -P 3
```

![node-iscsi-session-check](images/module-B/10/node-iscsi-session-check.png)

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,TRAN,MOUNTPOINTS
ls -l /dev/disk/by-path/ | grep iscsi
pvs
vgs
lvs
```

![node-iscsi-disk-check](images/module-B/10/node-iscsi-disk-check.png)

### 17.17–17.19. LVM поверх iSCSI

**Не использовать имя /dev/sdb вслепую.** Сверить транспорт iscsi, LUN 0, портал, размер и путь by-path. Системный /dev/sda (40 GiB, VG pve) не трогать. На нашем NODE LUN — /dev/sdb (20 GiB). Только после идентификации:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,TRAN,MOUNTPOINTS
ls -l /dev/disk/by-path/ | grep iscsi
wipefs -n /dev/sdb
pvs
```

![node-iscsi-lvm-preflight](images/module-B/10/node-iscsi-lvm-preflight.png)

Если сигнатуры отсутствуют и диск не используется: Datacenter → Storage → Add → LVM (не LVM-Thin). ID iscsi-lvm, Base storage iscsi, Base volume CH 00 ID 0 LUN 0, Volume group vg_iscsi, Content Disk image, Container, Enable yes, Shared no. Имена LVM выбраны самостоятельно. PVE создаёт PV и VG; вручную pvcreate не нужен.
![node-lvm-storage-add](images/module-B/10/node-lvm-storage-add.png)

![node-all-storages-check](images/module-B/10/node-all-storages-check.png)

```bash
pvs
vgs
lvs
lsblk -o NAME,SIZE,TYPE,FSTYPE,TRAN,MOUNTPOINTS
cat /etc/pve/storage.cfg
pvesm status
iscsiadm -m session
```

![node-lvm-volume-group-check](images/module-B/10/node-lvm-volume-group-check.png)

![node-lvm-storage-final-check](images/module-B/10/node-lvm-storage-final-check.png)

Параметр base содержит уникальный SCSI-идентификатор LUN. На конкурсе он будет другим; GUI подставляет фактический идентификатор. Не копировать из снимка. Группа vg_iscsi 19,98 GiB, хранилище active. На DATA:

```bash
targetcli sessions
cat /proc/mdstat
```

![data-iscsi-node-session-check](images/module-B/11/data-iscsi-node-session-check.png)

### 17.21. Восстановление после перезагрузки

На пустом NODE без работающих ВМ и контейнеров выполнены sync и systemctl reboot. DATA не перезагружался. После входа по SSH:

```bash
hostname -f
uptime
ip -br a
ip route
cat /etc/resolv.conf
systemctl is-active networking sshd chronyd iscsid
systemctl is-active pve-cluster pvedaemon pveproxy pvestatd
chronyc sources -n
```

![node-services-after-reboot](images/module-B/10/node-services-after-reboot.png)

```bash
pvesm status
iscsiadm -m session
pvs
vgs
ls -l /dev/disk/by-path/ | grep iscsi
```

![node-storage-after-reboot](images/module-B/10/node-storage-after-reboot.png)

![node-web-after-reboot](images/module-B/10/node-web-after-reboot.png)

Все службы и хранилища восстановились автоматически.

### 17.22. Функциональный тест LVM

Проверить свободный VMID 999, отсутствие тестового тома, доступность хранилища:

```bash
qm list
pct list
pvesm list iscsi-lvm
pvesm alloc iscsi-lvm 999 vm-999-disk-0 1G --format raw
pvesm list iscsi-lvm
lvs vg_iscsi
vgs vg_iscsi
```

![node-iscsi-lvm-allocation-test](images/module-B/10/node-iscsi-lvm-allocation-test.png)

Удалить исключительно созданный тестовый том:

```bash
pvesm free iscsi-lvm:vm-999-disk-0
pvesm list iscsi-lvm
vgs vg_iscsi
pvesm status
```

![node-iscsi-lvm-free-test](images/module-B/10/node-iscsi-lvm-free-test.png)

![node-web-final-check](images/module-B/10/node-web-final-check.png)

Выделение и удаление 1 GiB подтверждены; свободное место 19,98 GiB восстановлено. Предупреждения File descriptor leaked не помешали удалению. Тест чтения/записи данных внутри гостевой ВМ не проводился.

### 17.23. Доступ по IP и DNS

На COD-ADMIN открыть https://192.168.10.4:8006 и https://node.cod.ssa.prof:8006. Оба адреса проверены. 
![cod-admin-node-web-ip](images/module-B/10/cod-admin-node-web-ip.png)

Пункты 10.1–10.3.2 и доступ по двум адресам подтверждены. Доверенный HTTPS (10.4–10.4.1) остаётся до настройки CA; наличие исключения в браузере не считать выполнением требования. 

## Этап 18. PUB — базовая конфигурация и публичная маршрутизация

Связанные требования: 1.1.1, 1.1.4 (имя), базовое администрирование, сеть COD/PUBLIC, DNS, NTP. Отдельная нумерация 18 относится к порядку решения, а не к номеру конкурсного задания.

### 18.2–18.4. Первоначальная диагностика

На локальной консоли PUB от root:

```bash
hostname
hostname -f
cat /etc/os-release
ip -br a
ip -br link
ip route
cat /etc/resolv.conf
```

![pub-network-before](images/module-B/04/pub-network-before.png)

```bash
ls -la /etc/net/ifaces/
cat /etc/net/ifaces/ens18/options
cat /etc/hostname
cat /etc/hosts
systemctl is-active network
```

![pub-network-config-before](images/module-B/04/pub-network-config-before.png)

```bash
apt-repo list
rpm -q sudo openssh-server chrony bind-utils
systemctl is-active sshd chronyd
ss -lntup
```

![pub-packages-before](images/module-B/01/pub-packages-before.png)

ALT Server 11.0 p11, ETCNet, ens18 UP, IPv4 отсутствует, BOOTPROTO=dhcp. SSH и chrony установлены; bind-utils отсутствует. Имя pub уже задано.

### 18.6–18.7. Имя и статическая сеть

По заданию 1.1.4 доменное имя для PUB не требуется. На чистом узле:

```bash
hostnamectl set-hostname pub
hostnamectl --static
```



На стенде имя уже было pub; итоговое имя подтверждено. Адрес 212.78.93.2/24 выбран в рамках нашей схемы. Шлюз 212.78.93.1, DNS 192.168.10.3, домен поиска cod.ssa.prof. Порт COD-SW-CORE — access VLAN 30, поэтому VLAN-интерфейс на PUB не создаётся.

**Имя интерфейса может отличаться.** Сначала проверить ip -br link и подставить фактическое имя вместо ens18 во все пути.

```bash
cp -a /etc/net /root/net-backup-$(date +%F-%H%M%S)
mkdir -p /etc/net/ifaces/ens18
cat > /etc/net/ifaces/ens18/options <<'EOF'
TYPE=eth
BOOTPROTO=static
CONFIG_IPV4=yes
DISABLED=no
NM_CONTROLLED=no
SYSTEMD_CONTROLLED=no
ON_BOOT=yes
EOF
echo '212.78.93.2/24' > /etc/net/ifaces/ens18/ipv4address
echo 'default via 212.78.93.1' > /etc/net/ifaces/ens18/ipv4route
cat > /etc/net/ifaces/ens18/resolv.conf <<'EOF'
search cod.ssa.prof
nameserver 192.168.10.3
EOF
```

![pub-network-config](images/module-B/04/pub-network-config.png)

```bash
hostname
cat /etc/net/ifaces/ens18/options
cat /etc/net/ifaces/ens18/ipv4address
cat /etc/net/ifaces/ens18/ipv4route
cat /etc/net/ifaces/ens18/resolv.conf
```

![pub-network-config-check](images/module-B/04/pub-network-config-check.png)

Применить на локальной консоли:

```bash
systemctl restart network
hostname
ip -br a
ip route
cat /etc/resolv.conf
systemctl is-active network
```

![pub-network-final-check](images/module-B/04/pub-network-final-check.png)

### 18.8–18.9. Проверка связности

На PUB:

```bash
ping -c 3 -W 2 212.78.93.1
ping -c 3 -W 2 192.168.10.3
ping -c 3 -W 2 192.168.10.4
ping -c 3 -W 2 192.168.20.2
ping -c 3 -W 2 44.44.44.44
```

![pub-connectivity-internal-check](images/module-B/04/pub-connectivity-internal-check.png)

До COD-SRV получено 2/3 ответа, остальные 3/3. Причина единичной потери не установлена.

```bash
ping -c 3 -W 2 77.88.8.8
ping -4 -c 3 -W 2 ya.ru
```

![pub-connectivity-internet-check](images/module-B/04/pub-connectivity-internet-check.png)

На COD-ADMIN:

```bash
hostname
ping -c 5 -W 2 212.78.93.2
ip route get 212.78.93.2
```

![cod-admin-pub-connectivity-check](images/module-B/04/cod-admin-pub-connectivity-check.png)

Подтверждены 5/5 ответов, маршрут через 192.168.10.1. PUB не требует PAT на COD-GW, публичный префикс маршрутизируется внутри стенда; доступ в реальный Интернет зависит от внешнего NAT GW-CORE.

### 18.10. Пакеты

При медленном или недоступном штатном зеркале — необязательный блок смены репозитория (сохранить p11 и проверку подписей):

```bash
cp -a /etc/apt /root/apt-backup-$(date +%F-%H%M%S)
find /etc/apt -type f -name '*.list' -exec sed -i -E 's|https?://ftp\.altlinux\.org(/pub/distributions/ALTLinux)?|http://mirror.yandex.ru/altlinux|g' {} +
apt-repo list
time apt-get update
```



Если штатное зеркало работает нормально, достаточно apt-get update. Отдельного снимка смены зеркала PUB нет. Полное обновление системы не требуется.

```bash
apt-get install -y sudo openssh-server chrony bind-utils
hostname
rpm -q sudo openssh-server chrony bind-utils
```

![pub-packages-check](images/module-B/01/pub-packages-check.png)

### 18.11. Master и sudo

```bash
id master >/dev/null 2>&1 || useradd -m -s /bin/bash master
passwd master
usermod -aG wheel master
control sudo wheelonly
```

![pub-master-create](images/module-B/01/pub-master-create.png)

Пароль — согласно конкурсному заданию. После passwd вводить следующие команды отдельно.

```bash
mkdir -p /etc/sudoers.d
echo 'master ALL=(ALL:ALL) PASSWD: ALL' > /etc/sudoers.d/99-master
chown root:root /etc/sudoers.d/99-master
chmod 0400 /etc/sudoers.d/99-master /etc/sudoers
for file in /etc/sudoers.d/99-sudopw /etc/sudoers.d/zfs
do
    if [ -f "$file" ]; then
        chown root:root "$file"
        chmod 0400 "$file"
    fi
done
visudo -c
```

![pub-sudo-config](images/module-B/01/pub-sudo-config.png)

```bash
hostname
id master
control sudo
ls -l /etc/sudoers.d/
visudo -c
sudo -l -U master
```

![pub-master-sudo-check](images/module-B/01/pub-master-sudo-check.png)

```bash
su - master
sudo -k
sudo whoami
```

![pub-master-sudo-test](images/module-B/01/pub-master-sudo-test.png)

Получен root, все файлы parsed OK. Предупреждение unused User_Alias WHEEL_USERS не блокирует sudo. Выйти из оболочки master командой exit.

### 18.12. SSH

```bash
sshd -t && systemctl enable --now sshd
hostname
systemctl is-active sshd
systemctl is-enabled sshd
sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication) '
ss -lntp | grep ':22'
```

![pub-ssh-config-check](images/module-B/01/pub-ssh-config-check.png)

На COD-ADMIN открыть отдельный терминал:

```bash
ssh master@212.78.93.2
sudo -i
whoami
hostname
ip -br a
```

![pub-ssh-remote-sudo-check](images/module-B/01/pub-ssh-remote-sudo-check.png)

Подтверждены вход и повышение привилегий. При первом подключении сверять отпечаток ключа на консоли. SSH с паролем используется в рамках изолированного конкурсного стенда; внешнее открытие SSH не требуется.

### 18.13. NTP

На PUB через SSH от root:

```bash
timedatectl set-timezone Europe/Moscow
cp -a /etc/chrony.conf /root/chrony.conf.bak
control chrony client
sed -i -E 's/^[[:space:]]*(pool|server|peer|local|allow)[[:space:]]/#&/' /etc/chrony.conf
echo 'server 44.44.44.44 iburst' >> /etc/chrony.conf
systemctl enable --now chronyd
systemctl restart chronyd
chronyc waitsync 30
```

![pub-ntp-config](images/module-B/09/pub-ntp-config.png)

```bash
hostname
control chrony
grep -Ev '^#|^$' /etc/chrony.conf
timedatectl
chronyc sources -n
chronyc tracking
systemctl is-active chronyd
systemctl is-enabled chronyd
```

![pub-ntp-check](images/module-B/09/pub-ntp-check.png)

Источник ^* 44.44.44.44, stratum клиента 6, Leap status Normal, синхронизация yes, active/enabled.

### 18.14. Публичная маршрутизация

На GW-CORE:

```bash
hostname
ip route get 212.78.93.2
ping -c 5 -W 2 212.78.93.2
vtysh -c 'show ip bgp 212.78.93.0/24'
```

![gw-core-pub-routing-check](images/module-B/06/gw-core-pub-routing-check.png)

Маршрут ядра via 84.212.78.10 dev ens19; BGP next hop 11.11.11.11, AS path 65005, valid/internal/best. Ping 5/5.
На PROVIDER-SW:

```bash
hostname
ip route get 212.78.93.2
ping -c 5 -W 2 212.78.93.2
```

![provider-sw-pub-connectivity-check](images/module-B/06/provider-sw-pub-connectivity-check.png)

Маршрут через 78.23.0.1 dev MGMT, ping 5/5. Базовая конфигурация PUB и связность внутри провайдерской сети подтверждены. Проверка после перезагрузки PUB не проводилась; отдельные прикладные сервисы здесь не настраивались.


## Этап 19. Центр сертификации COD и доверенный HTTPS NODE

Настройки выполнены на COD-SRV (ALT Server 11.0), COD-ADMIN (ALT Workstation, MATE) и NODE (ALT Virtualization PVE Edition 11.1). Связанные требования: задание 12 и пункты 10.4–10.4.1. 

### 19.1. Создание CA на COD-SRV

![cod-srv-ca-environment](images/module-B/12/cod-srv-ca-environment.png)

![cod-srv-ca-paths-before](images/module-B/12/cod-srv-ca-paths-before.png)


Работать от root. Проверить hostname -f, openssl version и timedatectl. Время должно быть синхронизировано. Создать каталог CA только при первоначальной настройке; существующий ключ и базу выданных сертификатов не перезаписывать.

**19.2. Создание каталогов и базы CA.**

```bash
mkdir -p /etc/openssl/CA/{certs,crl,newcerts,private,csr}
chmod 755 /etc/openssl/CA
chmod 700 /etc/openssl/CA/private
cd /etc/openssl/CA
touch index.txt
[ -f serial ] || echo 1000 > serial
[ -f crlnumber ] || echo 1000 > crlnumber
```

![cod-srv-ca-directories](images/module-B/12/cod-srv-ca-directories.png)

**19.3. Конфигурация OpenSSL.** Создать файл с политикой выпуска сертификатов.

```bash
cat > openssl.cnf <<'EOF'
[ ca ]
default_ca = CA_default
[ CA_default ]
dir = /etc/openssl/CA
certs = $dir/certs
crl_dir = $dir/crl
new_certs_dir = $dir/newcerts
database = $dir/index.txt
serial = $dir/serial
crlnumber = $dir/crlnumber
certificate = $dir/certs/ca.crt
private_key = $dir/private/ca.key
default_md = sha256
default_days = 365
default_crl_days = 30
policy = policy_server
x509_extensions = server_cert
copy_extensions = none
unique_subject = no
[ policy_server ]
countryName = match
organizationName = match
organizationalUnitName = optional
stateOrProvinceName = optional
localityName = optional
commonName = supplied
emailAddress = optional
[ req ]
default_bits = 4096
default_md = sha256
distinguished_name = ca_dn
x509_extensions = v3_ca
prompt = no
[ ca_dn ]
C = RU
O = PROF
OU = SSA
CN = COD
[ v3_ca ]
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always
basicConstraints = critical, CA:true, pathlen:0
keyUsage = critical, keyCertSign, cRLSign
[ server_cert ]
basicConstraints = critical, CA:false
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
EOF
```

![cod-srv-ca-config-create-01](images/module-B/12/cod-srv-ca-config-create-01.png)

![cod-srv-ca-config-create-02](images/module-B/12/cod-srv-ca-config-create-02.png)

**19.4. Проверка конфигурации.** Просмотреть файл перед генерацией ключа.

```bash
cat /etc/openssl/CA/openssl.cnf
```

![cod-srv-ca-config-check-01](images/module-B/12/cod-srv-ca-config-check-01.png)

![cod-srv-ca-config-check-02](images/module-B/12/cod-srv-ca-config-check-02.png)

**19.5. Генерация закрытого ключа RSA 4096.**

```bash
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out private/ca.key
chmod 600 private/ca.key
umask 022
```

![cod-srv-ca-key-create](images/module-B/12/cod-srv-ca-key-create.png)

**19.6. Проверка закрытого ключа.**

```bash
openssl pkey -in private/ca.key -check -noout
```

![cod-srv-ca-key-check](images/module-B/12/cod-srv-ca-key-check.png)

**19.7. Выпуск корневого сертификата на пять лет.**

```bash
CA_DAYS=$(( ($(date -u -d '+5 years' +%s) - $(date -u +%s)) / 86400 ))
openssl req -new -x509 -config openssl.cnf -key private/ca.key -sha256 -days "$CA_DAYS" -extensions v3_ca -out certs/ca.crt
chmod 644 certs/ca.crt
```

![cod-srv-ca-certificate-create](images/module-B/12/cod-srv-ca-certificate-create.png)

**19.8. Проверка реквизитов и расширений сертификата.**

```bash
openssl x509 -in certs/ca.crt -noout -subject -issuer -dates -fingerprint -sha256
openssl x509 -in certs/ca.crt -noout -ext basicConstraints,keyUsage
```

![cod-srv-ca-certificate-details](images/module-B/12/cod-srv-ca-certificate-details.png)

**19.9. Проверка подписи корневого сертификата.**

```bash
openssl verify -CAfile certs/ca.crt certs/ca.crt
```

![cod-srv-ca-certificate-verify](images/module-B/12/cod-srv-ca-certificate-verify.png)

**19.10. Экспорт публичного сертификата для передачи клиенту.**

```bash
install -o master -g master -m 0644 certs/ca.crt /home/master/COD-CA.crt
sha256sum /home/master/COD-CA.crt
```

![cod-srv-ca-export](images/module-B/12/cod-srv-ca-export.png)

Корневой сертификат действителен с 12.12.2026 по 12.12.2031; RSA 4096, CA:TRUE. Закрытый ключ CA не передавать на другие узлы и не публиковать в репозитории. Ключ в данном конкурсном варианте не зашифрован, доступ ограничен root.

### 19.16. Системное доверие COD-ADMIN

![cod-admin-ca-trust-before](images/module-B/12/cod-admin-ca-trust-before.png)


В терминале графического пользователя user:

```bash
mkdir -p ~/certificates
scp master@cod-srv.cod.ssa.prof:/home/master/COD-CA.crt ~/certificates/
sha256sum ~/certificates/COD-CA.crt
openssl x509 -in ~/certificates/COD-CA.crt -noout -fingerprint -sha256
```

![cod-admin-ca-received](images/module-B/12/cod-admin-ca-received.png)


Сверить отпечаток и SHA-256 с COD-SRV по доверенному каналу. Значения на конкурсе будут другими.

От root:

```bash
install -m 0644 /home/user/certificates/COD-CA.crt /etc/pki/ca-trust/source/anchors/COD-CA.crt
update-ca-trust extract
openssl verify /home/user/certificates/COD-CA.crt
trust list --filter=ca-anchors | grep -A 4 -B 2 'label: COD'
```

![cod-admin-ca-trust-install](images/module-B/12/cod-admin-ca-trust-install.png)

![cod-admin-ca-trust-check](images/module-B/12/cod-admin-ca-trust-check.png)


Подтверждены OK и trust: anchor.

### 19.17. Настройка браузера COD-ADMIN

Firefox: открыть about:preferences#privacy → Certificates → View Certificates → Authorities. При необходимости импортировать /home/user/certificates/COD-CA.crt с доверием для идентификации сайтов. На стенде Firefox сообщил, что CA уже установлен; повторный импорт не нужен.

![cod-admin-firefox-authorities](images/module-B/12/cod-admin-firefox-authorities.png)

![cod-admin-firefox-ca-select](images/module-B/12/cod-admin-firefox-ca-select.png)

![cod-admin-firefox-ca-already-installed](images/module-B/12/cod-admin-firefox-ca-already-installed.png)


**Обязательно удалить старые исключения безопасности NODE перед проверкой доверенного HTTPS.** В Firefox открыть View Certificates → Servers. Выделить запись 192.168.10.4:8006, нажать Delete и подтвердить. Аналогично удалить node.cod.ssa.prof:8006. Не удалять корневой CA COD на вкладке Authorities и исключения других сервисов. Проверить отсутствие обеих записей, нажать OK, полностью закрыть и заново открыть браузер. На стенде список Servers после удаления пуст.

![cod-admin-firefox-node-exceptions-before](images/module-B/10/cod-admin-firefox-node-exceptions-before.png)

![cod-admin-firefox-node-exceptions-after](images/module-B/10/cod-admin-firefox-node-exceptions-after.png)
 Нельзя добавлять новые исключения при итоговой проверке: иначе доверие к CA не доказано.

#### 19.17.1. Яндекс Браузер (ALT Linux)

Текстовая инструкция, без скриншотов: на тренировочном стенде этот вариант не проверялся.

1. Войти на COD-ADMIN под графическим пользователем user. Проверить наличие файла /home/user/certificates/COD-CA.crt и сверить отпечаток с COD-SRV.
2. Открыть browser://settings/certificates. Нажать «Импорт» (Import), выбрать публичный COD-CA.crt и подтвердить доверие для сайтов, если интерфейс запрашивает его. Если COD уже присутствует, повторно не импортировать.
3. Если импорт через GUI недоступен, использовать certutil из пакета NSS (наличие проверить командой command -v certutil). Запустить команды от графического пользователя, без sudo, после закрытия браузера. Если база NSS отсутствует, сначала запустить браузер либо создать базу отдельно; существующую базу не перезаписывать.

```bash
certutil -d sql:$HOME/.pki/nssdb -L
certutil -d sql:$HOME/.pki/nssdb -A -t "C,," -n "COD" -i "$HOME/certificates/COD-CA.crt"
certutil -d sql:$HOME/.pki/nssdb -L -n COD
```

4. Перезапустить браузер. Для исключения влияния ранее принятых предупреждений использовать новый временный профиль либо удалить сохранённые исключения NODE, если интерфейс это позволяет. Не отключать проверку TLS и не обходить предупреждения.
5. После установки сертификата NODE (19.21) открыть https://node.cod.ssa.prof:8006 и https://192.168.10.4:8006. В сведениях о защищённом соединении проверить издателя COD, срок действия и SAN. Оба адреса должны открываться без предупреждений.

Документация: [Яндекс Браузер для организаций — установка сертификатов на Linux](https://browser.yandex.ru/support/browser-corporate/ru/support/troubleshooting). Флаг C ограничивает доверие назначением SSL-сервера; команда адаптирована для данного CA.

### 19.18. Создание CSR на NODE

![node-certificates-before](images/module-B/10/node-certificates-before.png)

![node-pve-ca-info](images/module-B/10/node-pve-ca-info.png)

![node-pve-cert-files-before](images/module-B/10/node-pve-cert-files-before.png)


От root:

```bash
mkdir -p /root/tls
chmod 700 /root/tls
cd /root/tls
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out node.key
chmod 600 node.key
openssl req -new -sha256 -key node.key -subj '/C=RU/O=PROF/OU=SSA/CN=node.cod.ssa.prof' -addext 'subjectAltName=DNS:node.cod.ssa.prof,IP:192.168.10.4' -out node.csr
openssl req -in node.csr -noout -verify -subject
openssl req -in node.csr -noout -text | grep -A 2 'Subject Alternative Name'
install -o master -g master -m 0644 node.csr /home/master/node.csr
scp /home/master/node.csr master@cod-srv.cod.ssa.prof:/home/master/node.csr
```

![node-tls-key-create](images/module-B/10/node-tls-key-create.png)

![node-tls-csr-create](images/module-B/10/node-tls-csr-create.png)

![node-tls-csr-check](images/module-B/10/node-tls-csr-check.png)

![node-tls-csr-transfer](images/module-B/10/node-tls-csr-transfer.png)


Закрытый ключ NODE остаётся на NODE. Передаётся только CSR.

### 19.20. Подписание на COD-SRV

```bash
install -m 0644 /home/master/node.csr /etc/openssl/CA/csr/node.csr
openssl req -in /etc/openssl/CA/csr/node.csr -noout -verify -subject
openssl req -in /etc/openssl/CA/csr/node.csr -noout -text | grep -A 2 'Subject Alternative Name'
cat > /etc/openssl/CA/node-ext.cnf <<'EOF'
[ server_cert ]
basicConstraints = critical, CA:false
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[ alt_names ]
DNS.1 = node.cod.ssa.prof
IP.1 = 192.168.10.4
EOF
openssl ca -config /etc/openssl/CA/openssl.cnf -extfile /etc/openssl/CA/node-ext.cnf -extensions server_cert -in /etc/openssl/CA/csr/node.csr -out /etc/openssl/CA/certs/node.crt -days 365 -md sha256 -notext -batch
openssl x509 -in /etc/openssl/CA/certs/node.crt -noout -subject -issuer -dates -serial
openssl x509 -in /etc/openssl/CA/certs/node.crt -noout -ext subjectAltName,extendedKeyUsage
openssl verify -CAfile /etc/openssl/CA/certs/ca.crt -purpose sslserver /etc/openssl/CA/certs/node.crt
cat /etc/openssl/CA/index.txt
cat /etc/openssl/CA/serial
ls -l /etc/openssl/CA/newcerts/
install -o master -g master -m 0644 /etc/openssl/CA/certs/node.crt /home/master/node.crt
sha256sum /home/master/node.crt
```

![cod-srv-node-csr-check](images/module-B/10/cod-srv-node-csr-check.png)

![cod-srv-node-certificate-sign](images/module-B/10/cod-srv-node-certificate-sign.png)

![cod-srv-node-certificate-extensions](images/module-B/10/cod-srv-node-certificate-extensions.png)

![cod-srv-node-certificate-verify](images/module-B/10/cod-srv-node-certificate-verify.png)

![cod-srv-ca-database-check](images/module-B/10/cod-srv-ca-database-check.png)

![cod-srv-node-certificate-export](images/module-B/10/cod-srv-node-certificate-export.png)


Сертификат подписан на 365 дней, серийный номер 1000, следующий 1001, оба SAN присутствуют. Повторно выпускать без необходимости не нужно.

### 19.21. Установка на NODE

```bash
scp master@cod-srv.cod.ssa.prof:/home/master/node.crt /root/tls/
scp master@cod-srv.cod.ssa.prof:/home/master/COD-CA.crt /root/tls/
sha256sum /root/tls/node.crt /root/tls/COD-CA.crt
openssl verify -CAfile /root/tls/COD-CA.crt /root/tls/node.crt
openssl x509 -in /root/tls/node.crt -noout -modulus | sha256sum
openssl rsa -in /root/tls/node.key -noout -modulus | sha256sum
openssl verify -CAfile /root/tls/COD-CA.crt -verify_hostname node.cod.ssa.prof /root/tls/node.crt
openssl verify -CAfile /root/tls/COD-CA.crt -verify_ip 192.168.10.4 /root/tls/node.crt
```

![node-tls-certificates-received](images/module-B/10/node-tls-certificates-received.png)

![node-tls-key-certificate-check](images/module-B/10/node-tls-key-certificate-check.png)


Только при совпадении контрольных сумм и успешных проверках:

```bash
pvenode cert set /root/tls/node.crt /root/tls/node.key --force
systemctl restart pveproxy
pvenode cert info
ls -l /etc/pve/local/pveproxy-ssl.*
systemctl is-active pveproxy
ss -lntp | grep ':8006'
openssl x509 -in /etc/pve/local/pveproxy-ssl.pem -noout -subject -issuer -dates -ext subjectAltName
```

![node-pve-certificate-install](images/module-B/10/node-pve-certificate-install.png)

![node-pve-custom-certificate-info](images/module-B/10/node-pve-custom-certificate-info.png)

![node-pve-https-service-check](images/module-B/10/node-pve-https-service-check.png)


Штатный внутренний CA PVE и pve-ssl.pem не заменять. Пользовательский сертификат pveproxy-ssl.pem установлен, служба active.

### 19.22. Итоговая проверка COD-ADMIN

После удаления исключений Firefox открыть https://node.cod.ssa.prof:8006 и https://192.168.10.4:8006. Оба адреса проверены: интерфейс доступен, значок замка отображается, исключений нет.

![cod-admin-node-https-fqdn](images/module-B/10/cod-admin-node-https-fqdn.png)

![cod-admin-node-https-ip](images/module-B/10/cod-admin-node-https-ip.png)
 В терминале проверять без -k/--insecure.

На стенде curl -I по обоим адресам вернул HTTP 501 method HEAD not available, что подтверждает установление TLS, но не успешный HTTP GET. Для чистовой проверки использовать GET:

![cod-admin-node-https-head-check](images/module-B/10/cod-admin-node-https-head-check.png)


```bash
curl -sS --connect-timeout 10 --max-time 30 -o /dev/null -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' https://node.cod.ssa.prof:8006/
curl -sS --connect-timeout 10 --max-time 30 -o /dev/null -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' https://192.168.10.4:8006/
```

Фактически получено `HTTP 200; TLS verify 0` по обоим адресам на COD-ADMIN, без отключения проверки TLS. Доверенный HTTPS NODE подтверждён после удаления исключений Firefox. 

![cod-admin-node-https-get-final-check](images/module-B/10/cod-admin-node-https-get-final-check.png)

 Дополнительные снимки сведений о сертификате непосредственно из браузера пока отсутствуют. Скриншоты этапа размещены в images/module-B/12/ и images/module-B/10/.


## Этап 20. PostgreSQL 18 и pgAdmin4

### 20.1–20.4. Диагностика COD-SRV и репозиториев

Задание 13: PostgreSQL 18 и pgAdmin4 в серверном режиме на COD-SRV, HTTPS на порту 5050, перенаправление HTTP на HTTPS на том же порту, учётная запись pgadmin@cod.ssa.prof, подключение к СУБД под superadmin. Пароли — строго из конкурсного задания. Работать через SSH от master, затем sudo -i. На стенде ALT Server 11.0 p11, 192.168.10.3/24, 2 vCPU, 1,9 GiB RAM, 17 GiB свободно.

```bash
hostname -f
cat /etc/os-release
ip -br a
free -h
df -h /
nproc
rpm -qa | grep -Ei 'postgresql|pgadmin|nginx|apache|haproxy|docker'
ss -lntup
systemctl list-unit-files | grep -Ei 'postgresql|pgadmin|nginx|httpd|haproxy|docker'
apt-repo list
apt-get update
apt-cache search postgresql18
apt-cache search pgadmin
apt-cache policy postgresql18-server
```

![cod-srv-postgresql-environment](images/module-B/13/cod-srv-postgresql-environment.png)

![cod-srv-postgresql-packages-before](images/module-B/13/cod-srv-postgresql-packages-before.png)

![cod-srv-postgresql-repository-check-01](images/module-B/13/cod-srv-postgresql-repository-check-01.png)

![cod-srv-postgresql-repository-check-02](images/module-B/13/cod-srv-postgresql-repository-check-02.png)

### 20.5. Установка PostgreSQL 18

```bash
apt-get install -y postgresql18-server postgresql18-contrib
rpm -q postgresql18 postgresql18-server postgresql18-contrib
psql --version
```

На стенде установлена версия 18.7. Не использовать редакцию 1C.

![cod-srv-postgresql-install](images/module-B/13/cod-srv-postgresql-install.png)

### 20.6. Проверка каталога данных и службы

```bash
ls -la /var/lib/pgsql/
ls -la /var/lib/pgsql/data/
systemctl cat postgresql
```

![cod-srv-postgresql-data-before](images/module-B/13/cod-srv-postgresql-data-before.png)

![cod-srv-postgresql-unit-check](images/module-B/13/cod-srv-postgresql-unit-check.png)

### 20.6.1. Инициализация

Только если каталог данных пуст и PG_VERSION отсутствует. Ввести пароль postgres из задания дважды.

```bash
/etc/init.d/postgresql initdb
ls -la /var/lib/pgsql/data/
cat /var/lib/pgsql/data/PG_VERSION
```

Ожидается 18, повторная инициализация запрещена.

![cod-srv-postgresql-initdb](images/module-B/13/cod-srv-postgresql-initdb.png)

![cod-srv-postgresql-data-check](images/module-B/13/cod-srv-postgresql-data-check.png)

### 20.7. Запуск

```bash
systemctl enable --now postgresql
systemctl status postgresql --no-pager -l
systemctl is-active postgresql
systemctl is-enabled postgresql
ss -lntp | grep ':5432'
pg_isready
```

![cod-srv-postgresql-service-check](images/module-B/13/cod-srv-postgresql-service-check.png)

### 20.8. Проверка конфигурации

На ALT у postgres оболочка /dev/null, поэтому su - postgres -c может вернуть exec failed. Используем runuser без изменения системной учётной записи.

```bash
getent passwd postgres
runuser -u postgres -- psql -P pager=off \
-c 'SELECT version();' \
-c 'SHOW data_directory;' \
-c 'SHOW config_file;' \
-c 'SHOW hba_file;' \
-c 'SHOW listen_addresses;' \
-c 'SHOW password_encryption;'
grep -Ev '^#|^[[:space:]]*$' /var/lib/pgsql/data/pg_hba.conf
```

Подтверждены localhost и SCRAM-SHA-256. Конфигурацию PostgreSQL не меняем.

![cod-srv-postgresql-su-error](images/module-B/13/cod-srv-postgresql-su-error.png)

![cod-srv-postgresql-runuser](images/module-B/13/cod-srv-postgresql-runuser.png)

![cod-srv-postgresql-config-before](images/module-B/13/cod-srv-postgresql-config-before.png)

![cod-srv-postgresql-hba-before](images/module-B/13/cod-srv-postgresql-hba-before.png)

### 20.9. Проверка postgres

```bash
psql -h 127.0.0.1 -p 5432 -U postgres -d postgres -W
```

Ввести пароль из задания. В psql:

```sql
SELECT current_user, current_database(), version();
```

![cod-srv-postgresql-postgres-login](images/module-B/13/cod-srv-postgresql-postgres-login.png)

### 20.10–20.11. Создание superadmin и проверка полномочий

```sql
CREATE ROLE superadmin WITH LOGIN SUPERUSER;
\password superadmin
```

Ввести пароль superadmin из задания дважды. Проверить:

```sql
\du
SELECT rolname, rolsuper, rolcanlogin FROM pg_roles
WHERE rolname IN ('postgres','superadmin');
SELECT rolname, rolpassword LIKE 'SCRAM-SHA-256$%' AS scram
FROM pg_authid WHERE rolname IN ('postgres','superadmin');
\q
```

![cod-srv-postgresql-superadmin-create](images/module-B/13/cod-srv-postgresql-superadmin-create.png)

![cod-srv-postgresql-superadmin-privileges](images/module-B/13/cod-srv-postgresql-superadmin-privileges.png)

### 20.12. Авторизация superadmin

```bash
psql -h 127.0.0.1 -p 5432 -U superadmin -d postgres -W
```

```sql
SELECT current_user, current_database();
\l
SHOW is_superuser;
```

Ожидается on.

![cod-srv-postgresql-superadmin-login](images/module-B/13/cod-srv-postgresql-superadmin-login.png)

### 20.13. Функциональный тест

Убедиться, что тестовой БД competition_test ещё нет. Создать её от superadmin:

```sql
CREATE DATABASE competition_test;
\c competition_test
CREATE TABLE test_access (id integer PRIMARY KEY, status varchar(50));
INSERT INTO test_access VALUES (1, 'PostgreSQL 18 OK');
SELECT * FROM test_access;
```

![cod-srv-postgresql-functional-test](images/module-B/13/cod-srv-postgresql-functional-test.png)

### 20.13.1. Удаление тестовой БД

```sql
\c postgres
DROP DATABASE competition_test;
\l
\q
```

Удалять только созданную тестовую базу.

![cod-srv-postgresql-functional-cleanup](images/module-B/13/cod-srv-postgresql-functional-cleanup.png)

### 20.14–20.16. Установка pgAdmin4 и NGINX

```bash
apt-get install -y pgadmin4 nginx
rpm -q pgadmin4 nginx
nginx -v
rpm -ql pgadmin4 | grep -Ei 'systemd|service|config.*\.py|setup\.py|wsgi|sysconfig|/bin/|README'
systemctl list-unit-files | grep -Ei 'pgadmin|nginx'
systemctl cat pgadmin4
ls -lah /usr/lib/pgadmin4/
getent passwd _pgadmin
ls -ld /var/lib/pgadmin* /var/log/pgadmin*
```

На стенде pgAdmin4 9.16-alt2, NGINX 1.30.8. Штатный unit работает от _pgadmin; config_local.py указывает на /etc/pgadmin4/settings.py.

![cod-srv-pgadmin-install](images/module-B/13/cod-srv-pgadmin-install.png)

![cod-srv-pgadmin-package-check](images/module-B/13/cod-srv-pgadmin-package-check.png)

![cod-srv-pgadmin-unit-check](images/module-B/13/cod-srv-pgadmin-unit-check.png)

![cod-srv-pgadmin-config-before](images/module-B/13/cod-srv-pgadmin-config-before.png)

### 20.17–20.18. Исходная конфигурация

```bash
ls -lah /etc/nginx/
cat /etc/nginx/nginx.conf
systemctl is-active nginx
systemctl is-enabled nginx
ss -lntp
cat /etc/pgadmin4/settings.py
sed -E 's/^(PGADMIN_SETUP_PASSWORD|PGADMIN_INT_KEY)=.*/\1=[HIDDEN]/' /etc/sysconfig/pgadmin4
getent passwd _pgadmin
ls -lah /etc/nginx/sites-{available,enabled}.d/
grep -RnE 'pgadmin|5050|8765|proxy_pass' /etc/nginx/
```

Используем штатный виртуальный хост, внутренний порт 8765, внешний 5050.

![cod-srv-nginx-directories](images/module-B/13/cod-srv-nginx-directories.png)

![cod-srv-nginx-config-before](images/module-B/13/cod-srv-nginx-config-before.png)

![cod-srv-nginx-service-before](images/module-B/13/cod-srv-nginx-service-before.png)

![cod-srv-pgadmin-local-settings](images/module-B/13/cod-srv-pgadmin-local-settings.png)

![cod-srv-pgadmin-nginx-default-site](images/module-B/13/cod-srv-pgadmin-nginx-default-site.png)

### 20.18.4. Резервное копирование

Использовать --parents: иначе файл /etc/sysconfig/pgadmin4 конфликтует с каталогом /etc/pgadmin4 при копировании в один каталог.

```bash
BACKUP=/root/pgadmin-backup-$(date +%F-%H%M%S)
mkdir -m 700 "$BACKUP"
cp -a --parents /etc/pgadmin4 /etc/sysconfig/pgadmin4 /etc/nginx "$BACKUP/"
find "$BACKUP" -maxdepth 3 -type d
ls -l "$BACKUP/etc/sysconfig/pgadmin4"
```

![cod-srv-pgadmin-config-backup-error](images/module-B/13/cod-srv-pgadmin-config-backup-error.png)

![cod-srv-pgadmin-config-backup](images/module-B/13/cod-srv-pgadmin-config-backup.png)

### 20.19–20.20. Настройка серверного режима

До первого запуска задать PGADMIN_SETUP_EMAIL=pgadmin@cod.ssa.prof и PGADMIN_SETUP_PASSWORD согласно конкурсному заданию в /etc/sysconfig/pgadmin4. Сохранить PGADMIN_INT_PORT=8765, PGADMIN_SERVER_MODE=ON и прочие штатные параметры. Для пароля использовать редактор, не выводить секреты в терминал. Внутренний ключ генерировать один раз до первой инициализации.

```bash
sed -i 's/^PGADMIN_SETUP_EMAIL=.*/PGADMIN_SETUP_EMAIL=pgadmin@cod.ssa.prof/' /etc/sysconfig/pgadmin4
nano /etc/sysconfig/pgadmin4
sed -i "s/^PGADMIN_INT_KEY=.*/PGADMIN_INT_KEY=$(openssl rand -hex 32)/" /etc/sysconfig/pgadmin4
chmod 600 /etc/sysconfig/pgadmin4
sed -E 's/^(PGADMIN_SETUP_PASSWORD|PGADMIN_INT_KEY)=.*/\1=[HIDDEN]/' /etc/sysconfig/pgadmin4
ls -l /etc/sysconfig/pgadmin4
sed -i -e 's/^DEBUG = True/DEBUG = False/' \
-e 's/^CONSOLE_LOG_LEVEL = DEBUG/CONSOLE_LOG_LEVEL = 20/' \
-e 's/^FILE_LOG_LEVEL = DEBUG/FILE_LOG_LEVEL = 20/' /etc/pgadmin4/settings.py
cat /etc/pgadmin4/settings.py
```

SERVER_MODE = True, DEBUG = False.

![cod-srv-pgadmin-account-config](images/module-B/13/cod-srv-pgadmin-account-config.png)

![cod-srv-pgadmin-server-mode-config](images/module-B/13/cod-srv-pgadmin-server-mode-config.png)

### 20.21. Предварительная проверка

```bash
cat /etc/nginx/sites-available.d/pgadmin4.conf
nginx -t
ls -lah /var/lib/pgadmin4/
```

До первого запуска база настроек отсутствует. В штатном прокси нет зависимости от PGADMIN_INT_KEY.

![cod-srv-pgadmin-nginx-site-check-01](images/module-B/13/cod-srv-pgadmin-nginx-site-check-01.png)

![cod-srv-pgadmin-nginx-site-check-02](images/module-B/13/cod-srv-pgadmin-nginx-site-check-02.png)

![cod-srv-pgadmin-nginx-preflight](images/module-B/13/cod-srv-pgadmin-nginx-preflight.png)

### 20.22.1. Ключ COD-SRV

Выпускаем сертификат через существующий CA COD. Не перезаписывать существующий ключ или сертификат при повторном выполнении. Сертификат будет использован также для Zabbix.

```bash
mkdir -p /etc/nginx/ssl
chmod 700 /etc/nginx/ssl
cd /etc/nginx/ssl
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out cod-srv.key
chmod 600 cod-srv.key
umask 022
openssl pkey -in cod-srv.key -check -noout
ls -l cod-srv.key
```

![cod-srv-tls-key-create](images/module-B/13/cod-srv-tls-key-create.png)

### 20.22.2. CSR

```bash
openssl req -new -sha256 -key /etc/nginx/ssl/cod-srv.key \
-subj '/C=RU/O=PROF/OU=SSA/CN=cod-srv.cod.ssa.prof' \
-addext 'subjectAltName=DNS:cod-srv.cod.ssa.prof,IP:192.168.10.3' \
-out /etc/openssl/CA/csr/cod-srv.csr
openssl req -in /etc/openssl/CA/csr/cod-srv.csr -noout -verify -subject
openssl req -in /etc/openssl/CA/csr/cod-srv.csr -noout -text | grep -A 2 'Subject Alternative Name'
```

![cod-srv-tls-csr-create](images/module-B/13/cod-srv-tls-csr-create.png)

### 20.22.3. Расширения

```bash
cat > /etc/openssl/CA/cod-srv-ext.cnf <<'EOF'
[ server_cert ]
basicConstraints = critical, CA:false
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[ alt_names ]
DNS.1 = cod-srv.cod.ssa.prof
IP.1 = 192.168.10.3
EOF
cat /etc/openssl/CA/cod-srv-ext.cnf
```

![cod-srv-tls-certificate-extensions](images/module-B/13/cod-srv-tls-certificate-extensions.png)

### 20.22.4. Подписание

```bash
openssl ca -config /etc/openssl/CA/openssl.cnf \
-extfile /etc/openssl/CA/cod-srv-ext.cnf -extensions server_cert \
-in /etc/openssl/CA/csr/cod-srv.csr -out /etc/openssl/CA/certs/cod-srv.crt \
-days 365 -md sha256 -notext -batch
cat /etc/openssl/CA/index.txt
cat /etc/openssl/CA/serial
```

На стенде serial 1001, следующий 1002; фактическое значение может отличаться.

![cod-srv-tls-certificate-sign](images/module-B/13/cod-srv-tls-certificate-sign.png)

### 20.22.5. Проверка сертификата

```bash
openssl x509 -in /etc/openssl/CA/certs/cod-srv.crt -noout -subject -issuer -dates -serial
openssl x509 -in /etc/openssl/CA/certs/cod-srv.crt -noout -ext subjectAltName,extendedKeyUsage
openssl verify -CAfile /etc/openssl/CA/certs/ca.crt -purpose sslserver -verify_hostname cod-srv.cod.ssa.prof /etc/openssl/CA/certs/cod-srv.crt
openssl verify -CAfile /etc/openssl/CA/certs/ca.crt -verify_ip 192.168.10.3 /etc/openssl/CA/certs/cod-srv.crt
```

![cod-srv-tls-certificate-verify](images/module-B/13/cod-srv-tls-certificate-verify.png)

### 20.22.6. Установка сертификата

```bash
install -m 644 /etc/openssl/CA/certs/cod-srv.crt /etc/nginx/ssl/cod-srv.crt
openssl x509 -in /etc/nginx/ssl/cod-srv.crt -noout -modulus | sha256sum
openssl rsa -in /etc/nginx/ssl/cod-srv.key -noout -modulus | sha256sum
ls -lah /etc/nginx/ssl/
```

Хеши модулей совпали, обе проверки verify вернули OK.

![cod-srv-tls-certificate-install](images/module-B/13/cod-srv-tls-certificate-install.png)

### 20.23. HTTPS и HTTP-перенаправление

Используем штатный файл /etc/nginx/sites-available.d/pgadmin4.conf, уже подключённый через sites-enabled.d. Ниже чистовой вариант виртуального хоста, эквивалентный проверенной конфигурации после устранения дубликатов; отдельная проверка полного перезаписывания файла не проводилась. Резервную копию сохранить. Другие виртуальные хосты не менять.

```bash
CONF=/etc/nginx/sites-available.d/pgadmin4.conf
cp -a "$CONF" "$CONF.bak-$(date +%F-%H%M%S)"
cat > "$CONF" <<'EOF'
server {
    proxy_headers_hash_max_size 1024;
    proxy_headers_hash_bucket_size 128;
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 5m;
    ssl_protocols TLSv1.2 TLSv1.3;
    listen 5050 ssl;
    server_name cod-srv.cod.ssa.prof;
    ssl_certificate /etc/nginx/ssl/cod-srv.crt;
    ssl_certificate_key /etc/nginx/ssl/cod-srv.key;
    error_page 497 =301 https://cod-srv.cod.ssa.prof:5050$request_uri;
    root /usr/lib/pgadmin4/pgadmin;
    index index.html index.htm;
    access_log /var/log/pgadmin4/nginx_access.log;
    error_log /var/log/pgadmin4/nginx_error.log;
    error_page 422 /422.html;
    location = /422.html { root /usr/lib/pgadmin4/pgadmin; }
    error_page 400 /400.html;
    location = /400.html { root /usr/lib/pgadmin4/pgadmin; }
    error_page 500 502 503 504 /500.html;
    location = /500.html { root /usr/lib/pgadmin4/pgadmin; }
    location / {
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-NginX-Proxy true;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header Host cod-srv.cod.ssa.prof:5050;
        proxy_set_header X-Forwarded-Port 5050;
        proxy_set_header X-Scheme https;
        proxy_pass http://127.0.0.1:8765$request_uri;
    }
    location ~ ^/(static) { root /usr/lib/pgadmin4/pgadmin; }
}
EOF
sed -i -E 's/^[[:space:]]*worker_processes .*/worker_processes auto;/' /etc/nginx/nginx.conf
nginx -t
```

Первоначально на стенде директивы были добавлены дважды. Снимки показывают первоначальный вариант и его исправление. В чистовом файле выше дубликатов нет.

![cod-srv-pgadmin-nginx-https-config-create](images/module-B/13/cod-srv-pgadmin-nginx-https-config-create.png)

![cod-srv-pgadmin-nginx-https-config-01](images/module-B/13/cod-srv-pgadmin-nginx-https-config-01.png)

![cod-srv-pgadmin-nginx-https-config-02](images/module-B/13/cod-srv-pgadmin-nginx-https-config-02.png)

![cod-srv-pgadmin-nginx-duplicates-fix-01](images/module-B/13/cod-srv-pgadmin-nginx-duplicates-fix-01.png)

![cod-srv-pgadmin-nginx-duplicates-fix-02](images/module-B/13/cod-srv-pgadmin-nginx-duplicates-fix-02.png)

![cod-srv-nginx-optimization-check](images/module-B/13/cod-srv-nginx-optimization-check.png)

### 20.24. Запуск и проверка служб

```bash
systemctl enable --now nginx
systemctl enable --now pgadmin4
systemctl status nginx pgadmin4 --no-pager -l
systemctl is-active postgresql nginx pgadmin4
systemctl is-enabled postgresql nginx pgadmin4
ss -lntp | grep -E ':(5050|8765|5432)[[:space:]]'
ls -lah /var/lib/pgadmin4/
journalctl -u pgadmin4 -n 40 --no-pager
```

NGINX слушает 5050, pgAdmin4 — 127.0.0.1:8765, PostgreSQL — 127.0.0.1:5432. База настроек pgadmin4.sql создана. Штатный pgAdmin4 использует Werkzeug; для промышленного развёртывания необходим полноценный WSGI-сервер. На изолированном учебном стенде оставлена штатная служба ALT. Инициализация занимает несколько минут.

![cod-srv-pgadmin-services-start](images/module-B/13/cod-srv-pgadmin-services-start.png)

![cod-srv-pgadmin-services-ports-check](images/module-B/13/cod-srv-pgadmin-services-ports-check.png)

![cod-srv-pgadmin-initialization-check](images/module-B/13/cod-srv-pgadmin-initialization-check.png)

### 20.25–20.26. Проверка и оптимизация NGINX

```bash
nginx -t && systemctl reload nginx
grep worker_processes /etc/nginx/nginx.conf
ps -eo pid,ppid,cmd | grep '[n]ginx:'
curl -I http://cod-srv.cod.ssa.prof:5050/
curl --cacert /etc/openssl/CA/certs/ca.crt -sS -L --max-time 30 -o /dev/null -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' https://cod-srv.cod.ssa.prof:5050/
```

Подтверждены HTTP 301, затем 200, TLS verify 0. После оптимизации NGINX имеет два рабочих процесса и проверка синтаксиса проходит без предупреждений.

![cod-srv-pgadmin-https-redirect-check](images/module-B/13/cod-srv-pgadmin-https-redirect-check.png)

### 20.27. Проверка с COD-ADMIN

```bash
hostname -f
getent hosts cod-srv.cod.ssa.prof
curl -I http://cod-srv.cod.ssa.prof:5050/
curl -sS -L --max-time 30 -o /dev/null -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' https://cod-srv.cod.ssa.prof:5050/
```

В Firefox открыть http://cod-srv.cod.ssa.prof:5050/ и убедиться в перенаправлении на HTTPS без обхода предупреждений. Проверить значок замка: Firefox доверяет частному CA через ранее настроенное системное хранилище; сообщение о нестандартном издателе не является блокировкой.

![cod-admin-pgadmin-https-trust-check](images/module-B/13/cod-admin-pgadmin-https-trust-check.png)

![cod-admin-pgadmin-https-login-page](images/module-B/13/cod-admin-pgadmin-https-login-page.png)

![cod-admin-pgadmin-browser-certificate](images/module-B/13/cod-admin-pgadmin-browser-certificate.png)

### 20.28. Вход в pgAdmin4

Войти как pgadmin@cod.ssa.prof с паролем из задания.

![cod-admin-pgadmin-dashboard](images/module-B/13/cod-admin-pgadmin-dashboard.png)

### 20.29. Регистрация PostgreSQL

Servers → Register → Server (или Add New Server). General: Name = COD-SRV PostgreSQL 18; Server group = Servers; Connect now = on; Shared = off. Connection: Host = 127.0.0.1; Port = 5432; Maintenance database = postgres; Username = superadmin; пароль согласно заданию; Save password = on; Role и Service пустые. Нажать Save. PostgreSQL не открываем в сеть: соединение выполняет pgAdmin4 на COD-SRV.

![cod-admin-pgadmin-register-general](images/module-B/13/cod-admin-pgadmin-register-general.png)

![cod-admin-pgadmin-register-connection](images/module-B/13/cod-admin-pgadmin-register-connection.png)

![cod-admin-pgadmin-postgresql-connected](images/module-B/13/cod-admin-pgadmin-postgresql-connected.png)

### 20.30. Проверка Query Tool

Выбрать Databases → postgres → Query Tool. Выполнить последовательно:

```sql
SELECT current_user, current_database(), inet_server_addr(), inet_server_port(),
current_setting('is_superuser') AS is_superuser, version();
```

```sql
SELECT rolname, rolsuper, rolcanlogin FROM pg_roles
WHERE rolname IN ('postgres','superadmin') ORDER BY rolname;
```

```sql
SELECT datname, pg_get_userbyid(datdba) AS owner,
pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database WHERE datallowconn ORDER BY datname;
```

Запросы выполнены; часть значений обрезана в интерфейсе. Полномочия ранее подтверждены в psql.

![cod-admin-pgadmin-query-tool-check](images/module-B/13/cod-admin-pgadmin-query-tool-check.png)

![cod-admin-pgadmin-roles-check](images/module-B/13/cod-admin-pgadmin-roles-check.png)

![cod-admin-pgadmin-databases-check](images/module-B/13/cod-admin-pgadmin-databases-check.png)

### 20.31. Проверка после перезагрузки

До перезагрузки закрыть Query Tool, убедиться в отсутствии активных работ, предупредить о временной недоступности DNS/DHCP.

```bash
hostname -f
uptime
systemctl is-active postgresql nginx pgadmin4
systemctl is-enabled postgresql nginx pgadmin4
free -h
df -h /
sync
systemctl reboot
```

После перезагрузки не считать кратковременную недоступность DNS неисправностью. При необходимости подключиться по IP 192.168.10.3 или открыть консоль.

![cod-srv-postgresql-before-reboot](images/module-B/13/cod-srv-postgresql-before-reboot.png)

![cod-admin-dns-after-reboot-error](images/module-B/13/cod-admin-dns-after-reboot-error.png)

### 20.31.2–20.31.3. Восстановление служб

```bash
hostname -f
uptime
ip -br a
systemctl is-active postgresql nginx pgadmin4
systemctl is-enabled postgresql nginx pgadmin4
ss -lntp | grep -E ':(5050|8765|5432)[[:space:]]'
pg_isready
systemctl is-active bind kea-dhcp4 kea-dhcp-ddns chronyd sshd
chronyc sources -n
free -h
df -h /
```

Через две минуты после загрузки named ещё inactive, порт 8765 ещё не слушался. Позже DNS и pgAdmin4 стали доступны; пользователь подтвердил, что требовалось дождаться загрузки. Дополнительная проверка DNS после восстановления зафиксирована позднее при диагностике задания 14; служба ALT называется bind. Конфигурацию DNS не изменяли.

![cod-srv-postgresql-after-reboot](images/module-B/13/cod-srv-postgresql-after-reboot.png)

![cod-srv-infrastructure-after-reboot](images/module-B/13/cod-srv-infrastructure-after-reboot.png)

### 20.31.4–20.31.5. Итоговая проверка

На COD-ADMIN повторить getent hosts и обе проверки curl из 20.27. Получены 301, 200 и TLS verify 0. Открыть pgAdmin4 по HTTPS, убедиться, что зарегистрированный сервер сохранился. Выполнить в Query Tool:

```sql
SELECT current_user AS login,
current_setting('is_superuser') AS admin,
current_setting('server_version') AS version;
```

Подтверждены повторное подключение и выполнение SQL от superadmin после перезагрузки. Требования 13.1–13.2.4 выполнены по результатам практической проверки.

![cod-admin-pgadmin-after-reboot-https](images/module-B/13/cod-admin-pgadmin-after-reboot-https.png)

![cod-admin-pgadmin-final-check](images/module-B/13/cod-admin-pgadmin-final-check.png)

Изображения: images/module-B/13/. Все 68 PNG загружены и ссылки проверены.

## Этап 21. Zabbix — система мониторинга (задание 14)

Задание выполняется по оригинальному конкурсному заданию. Пароли не выдумывать и не публиковать в скриншотах. Статус: задание 14 завершено по результатам практической проверки; группы и часовой пояс дополнительно подтверждены оператором стенда.

### 21.1. Исходная диагностика COD-SRV и установка пакетов

Все команды сервера выполнять от root без sudo. На COD-SRV используется ALT Server 11, PostgreSQL 18.7, NGINX и действующий сертификат COD-SRV из задания 13. Не переинициализировать PostgreSQL.

```bash
hostname -f
cat /etc/os-release
ip -br a
free -h
df -h /
rpm -qa | grep -Ei 'zabbix|php|snmp|postgresql|nginx'
systemctl is-active postgresql nginx pgadmin4
apt-cache policy zabbix-server-pgsql zabbix-phpfrontend-php8.3 zabbix-phpfrontend-nginx-php8.3-fpm-fcgi php8.3-pgsql
apt-get install -y zabbix-server-pgsql zabbix-common-database-pgsql zabbix-phpfrontend-php8.3 zabbix-phpfrontend-nginx-php8.3-fpm-fcgi php8.3-pgsql
rpm -q zabbix-server-pgsql zabbix-common-database-pgsql zabbix-phpfrontend-php8.3 zabbix-phpfrontend-nginx php8.3-fpm-fcgi php8.3-pgsql
rpm -ql zabbix-server-pgsql | grep -E '/(sbin|bin)/'
systemctl cat zabbix_pgsql
/usr/sbin/zabbix_pgsql -V
rpm -ql zabbix-common-database-pgsql
systemctl list-unit-files | grep -Ei 'zabbix|php.*fpm|nginx'
```

Версия 7.0.32. В ALT исполняемый файл называется zabbix_pgsql, а не zabbix_server; файл /etc/sysconfig/zabbix_server не является командой. Служба zabbix_pgsql.service.

![cod-srv-zabbix-environment](images/module-B/14/cod-srv-zabbix-environment.png)

![cod-srv-zabbix-packages-before](images/module-B/14/cod-srv-zabbix-packages-before.png)

![cod-srv-zabbix-services-before](images/module-B/14/cod-srv-zabbix-services-before.png)

![cod-srv-zabbix-php-package-search](images/module-B/14/cod-srv-zabbix-php-package-search.png)

![cod-srv-zabbix-package-policy](images/module-B/14/cod-srv-zabbix-package-policy.png)

![cod-srv-zabbix-install-preflight](images/module-B/14/cod-srv-zabbix-install-preflight.png)

![cod-srv-zabbix-package-download](images/module-B/14/cod-srv-zabbix-package-download.png)

![cod-srv-zabbix-package-download-detail](images/module-B/14/cod-srv-zabbix-package-download-detail.png)

![cod-srv-zabbix-install](images/module-B/14/cod-srv-zabbix-install.png)

![cod-srv-zabbix-package-check](images/module-B/14/cod-srv-zabbix-package-check.png)

![cod-srv-zabbix-sql-package-files](images/module-B/14/cod-srv-zabbix-sql-package-files.png)

![cod-srv-zabbix-service-files](images/module-B/14/cod-srv-zabbix-service-files.png)

![cod-srv-zabbix-frontend-package-files](images/module-B/14/cod-srv-zabbix-frontend-package-files.png)

![cod-srv-zabbix-nginx-before](images/module-B/14/cod-srv-zabbix-nginx-before.png)

![cod-srv-zabbix-server-unit](images/module-B/14/cod-srv-zabbix-server-unit.png)

### 21.2. Настройка fping

```bash
control fping netadmin
control fping
ls -l "$(command -v fping)"
id zabbix
runuser -u zabbix -- fping -c 3 127.0.0.1
```

Пользователь zabbix входит в netadmin, получены 3 ответа.

![cod-srv-zabbix-fping-permissions](images/module-B/14/cod-srv-zabbix-fping-permissions.png)

![cod-srv-zabbix-fping-test](images/module-B/14/cod-srv-zabbix-fping-test.png)

### 21.3. Создание роли и базы PostgreSQL (14.2.1)

Подключиться как superadmin. Пароль брать из задания 13. При ошибке authentication failed проверить ввод, не менять pg_hba.conf.

```bash
psql -h 127.0.0.1 -p 5432 -U superadmin -d postgres -W
```

```sql
CREATE ROLE zabbix_user WITH LOGIN;
\password zabbix_user
SELECT rolname, rolsuper, rolcanlogin FROM pg_roles WHERE rolname='zabbix_user';
CREATE DATABASE zabbix WITH OWNER=zabbix_user ENCODING='UTF8' TEMPLATE=template0;
SELECT datname, pg_get_userbyid(datdba) AS owner, pg_encoding_to_char(encoding) AS encoding FROM pg_database WHERE datname='zabbix';
\q
```

Пароль zabbix_user — строго по 14.2.1.3, вводится интерактивно. Проверить подключение и право CREATE в public.

```bash
psql -h 127.0.0.1 -p 5432 -U zabbix_user -d zabbix -W
```

```sql
SELECT current_user,current_database(),current_setting('is_superuser'),current_setting('server_version');
SELECT has_schema_privilege(current_user,'public','CREATE') AS can_create;
\dt
\q
```

![cod-srv-zabbix-db-role-create](images/module-B/14/cod-srv-zabbix-db-role-create.png)

![cod-srv-zabbix-db-create](images/module-B/14/cod-srv-zabbix-db-create.png)

![cod-srv-zabbix-db-user-check](images/module-B/14/cod-srv-zabbix-db-user-check.png)

### 21.4. Импорт базы данных

```bash
SQLDIR=/usr/share/doc/zabbix-common-database-pgsql-7.0.32
ls -lh "$SQLDIR"/{schema,images,data}.sql
psql -h 127.0.0.1 -p 5432 -U zabbix_user -d zabbix -W \
-v ON_ERROR_STOP=1 --single-transaction \
-f "$SQLDIR/schema.sql" -f "$SQLDIR/images.sql" -f "$SQLDIR/data.sql" \
> /root/zabbix-db-import.log 2>&1
echo "Import exit code: $?"
tail -n 25 /root/zabbix-db-import.log
psql -h 127.0.0.1 -p 5432 -U zabbix_user -d zabbix -W -P pager=off \
-c 'SELECT * FROM dbversion;' \
-c "SELECT count(*) AS tables FROM pg_tables WHERE schemaname='public';" \
-c 'SELECT count(*) AS users FROM users;' \
-c 'SELECT count(*) AS hosts FROM hosts;' \
-c "SELECT pg_size_pretty(pg_database_size('zabbix'));"
```

Импорт 0, 203 таблицы, 2 пользователя, 408 записей hosts (включая шаблоны), размер 65 MB. В SQL-файле присутствует собственный COMMIT, поэтому предупреждение о завершённой транзакции не означает сбой; не повторять импорт в заполненную базу.

![cod-srv-zabbix-sql-files-check](images/module-B/14/cod-srv-zabbix-sql-files-check.png)

![cod-srv-zabbix-db-import](images/module-B/14/cod-srv-zabbix-db-import.png)

![cod-srv-zabbix-db-import-check](images/module-B/14/cod-srv-zabbix-db-import-check.png)

### 21.5. Настройка и запуск сервера

```bash
BACKUP=/root/zabbix-backup-$(date +%F-%H%M%S)
mkdir -m 700 "$BACKUP"
cp -a --parents /etc/zabbix /etc/fpm8.3 /etc/php/8.3 /etc/nginx "$BACKUP/"
nano /etc/zabbix/zabbix_server.conf
```

В файле оставить по одному активному параметру DBHost=127.0.0.1, DBPort=5432, DBName=zabbix, DBUser=zabbix_user, DBPassword (пароль из задания), FpingLocation=/usr/sbin/fping. Сохранить штатные LogFile, Timeout и EnableGlobalScripts=0.

```bash
chown root:zabbix /etc/zabbix/zabbix_server.conf
chmod 640 /etc/zabbix/zabbix_server.conf
grep -Ev '^#|^[[:space:]]*$' /etc/zabbix/zabbix_server.conf | sed -E 's/^DBPassword=.*/DBPassword=[HIDDEN]/'
/usr/sbin/zabbix_pgsql -V
systemctl enable --now zabbix_pgsql
systemctl status zabbix_pgsql --no-pager -l
tail -n 40 /var/log/zabbix/zabbix_server.log
ss -lnt | grep ':10051'
```

Сервер запущен. Предупреждения об отсутствующих MIB и необязательных процессах не блокируют запуск. Ошибка локального агента будет устранена ниже.

![cod-srv-zabbix-server-config-before](images/module-B/14/cod-srv-zabbix-server-config-before.png)

![cod-srv-zabbix-config-backup](images/module-B/14/cod-srv-zabbix-config-backup.png)

![cod-srv-zabbix-server-config-after](images/module-B/14/cod-srv-zabbix-server-config-after.png)

![cod-srv-zabbix-server-version](images/module-B/14/cod-srv-zabbix-server-version.png)

![cod-srv-zabbix-server-service-start](images/module-B/14/cod-srv-zabbix-server-service-start.png)

![cod-srv-zabbix-server-service-start-detail](images/module-B/14/cod-srv-zabbix-server-service-start-detail.png)

![cod-srv-zabbix-server-log](images/module-B/14/cod-srv-zabbix-server-log.png)

![cod-srv-zabbix-server-port-check](images/module-B/14/cod-srv-zabbix-server-port-check.png)

### 21.6. PHP-FPM

В /etc/php/8.3/fpm-fcgi/php.ini установить memory_limit=128M, post_max_size=16M, upload_max_filesize=8M, max_execution_time=300, max_input_time=300, date.timezone=Europe/Moscow. В пуле www оставить штатные user=_php_fpm, group=_webserver, сокет /var/run/php8.3-fpm/php8.3-fpm.sock и режим 0660.

```bash
nano /etc/php/8.3/fpm-fcgi/php.ini
systemctl enable --now php8.3-fpm
systemctl status php8.3-fpm --no-pager -l
ls -lah /var/run/php8.3-fpm/
id _nginx
runuser -u _nginx -- test -w /var/run/php8.3-fpm/php8.3-fpm.sock && echo "PHP-FPM socket access: OK"
```

![cod-srv-zabbix-php-pool-before](images/module-B/14/cod-srv-zabbix-php-pool-before.png)

![cod-srv-zabbix-php-config](images/module-B/14/cod-srv-zabbix-php-config.png)

![cod-srv-zabbix-php-fpm-start](images/module-B/14/cod-srv-zabbix-php-fpm-start.png)

![cod-srv-zabbix-php-socket-check](images/module-B/14/cod-srv-zabbix-php-socket-check.png)

![cod-srv-zabbix-cert-socket-check](images/module-B/14/cod-srv-zabbix-cert-socket-check.png)

### 21.7. NGINX и доверенный HTTPS (14.2.2, 14.3, 14.3.3)

Использовать существующий сертификат задания 13. Не менять сайт pgAdmin4. Скопировать штатный шаблон Zabbix и заменить только необходимые директивы; остальные location и fastcgi сохранить.

```bash
CONF=/etc/nginx/sites-available.d/zabbix.conf
cp -a /etc/zabbix/zabbix_nginx.conf "$CONF"
sed -i -E \
-e 's/^[[:space:]#]*listen[[:space:]]+8080;/    listen 8080 ssl;/' \
-e 's/^[[:space:]#]*server_name[[:space:]]+example.com;/    server_name cod-srv.cod.ssa.prof;/' \
-e 's|unix:/run/php-fpm.sock|unix:/var/run/php8.3-fpm/php8.3-fpm.sock|' "$CONF"
nano "$CONF"
```

Добавить в server после listen:

```nginx
ssl_certificate /etc/nginx/ssl/cod-srv.crt;
ssl_certificate_key /etc/nginx/ssl/cod-srv.key;
ssl_protocols TLSv1.2 TLSv1.3;
ssl_session_timeout 5m;
error_page 497 =301 https://cod-srv.cod.ssa.prof:8080$request_uri;
client_max_body_size 16m;
```

В PHP location после include fastcgi_params добавить fastcgi_param HTTPS on; если такой параметр уже задан в include, не дублировать. Затем:

```bash
ln -s /etc/nginx/sites-available.d/zabbix.conf /etc/nginx/sites-enabled.d/zabbix.conf
nginx -t && systemctl reload nginx
systemctl is-active postgresql nginx pgadmin4 zabbix_pgsql php8.3-fpm
ss -lnt | grep -E ':(5050|5432|8080|8765|10051)[[:space:]]'
curl -I http://cod-srv.cod.ssa.prof:8080/
for PORT in 5050 8080; do
curl --cacert /etc/openssl/CA/certs/ca.crt -sS -L --max-time 60 -o /dev/null -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' "https://cod-srv.cod.ssa.prof:$PORT/"
done
```

С COD-ADMIN повторить curl без --cacert, используя установленное доверие. Получены 301, 200 и TLS verify 0; оба сайта работают.

![cod-srv-zabbix-nginx-template-01](images/module-B/14/cod-srv-zabbix-nginx-template-01.png)

![cod-srv-zabbix-nginx-template-02](images/module-B/14/cod-srv-zabbix-nginx-template-02.png)

![cod-srv-zabbix-nginx-config-create](images/module-B/14/cod-srv-zabbix-nginx-config-create.png)

![cod-srv-zabbix-nginx-config-check](images/module-B/14/cod-srv-zabbix-nginx-config-check.png)

![cod-srv-zabbix-nginx-final-01](images/module-B/14/cod-srv-zabbix-nginx-final-01.png)

![cod-srv-zabbix-nginx-final-02](images/module-B/14/cod-srv-zabbix-nginx-final-02.png)

![cod-srv-zabbix-nginx-enable](images/module-B/14/cod-srv-zabbix-nginx-enable.png)

![cod-srv-zabbix-services-ports-check](images/module-B/14/cod-srv-zabbix-services-ports-check.png)

![cod-srv-zabbix-https-check](images/module-B/14/cod-srv-zabbix-https-check.png)

![cod-srv-zabbix-pgadmin-https-check](images/module-B/14/cod-srv-zabbix-pgadmin-https-check.png)

![cod-admin-zabbix-https-check](images/module-B/14/cod-admin-zabbix-https-check.png)

![cod-admin-zabbix-setup-welcome](images/module-B/14/cod-admin-zabbix-setup-welcome.png)

![cod-admin-zabbix-browser-certificate](images/module-B/14/cod-admin-zabbix-browser-certificate.png)

### 21.8. Мастер установки

На COD-ADMIN открыть https://cod-srv.cod.ssa.prof:8080/. Next step; проверить prerequisites. PostgreSQL, host localhost, port 5432, database zabbix, schema public, user zabbix_user, пароль из 14.2.1.3; Plain text, Database TLS выключен (локальный TCP). Server name COD-SRV, Default time zone System (Europe/Moscow), Blue. Проверить summary. Мастер не смог записать файл из-за прав каталога, поэтому скачать zabbix.conf.php вручную. Не открывать каталог на запись всем.

![cod-admin-zabbix-setup-prerequisites](images/module-B/14/cod-admin-zabbix-setup-prerequisites.png)

![cod-admin-zabbix-setup-db](images/module-B/14/cod-admin-zabbix-setup-db.png)

![cod-admin-zabbix-setup-settings](images/module-B/14/cod-admin-zabbix-setup-settings.png)

![cod-admin-zabbix-setup-summary](images/module-B/14/cod-admin-zabbix-setup-summary.png)

![cod-admin-zabbix-setup-write-error](images/module-B/14/cod-admin-zabbix-setup-write-error.png)

### 21.9. Установка файла frontend и исправление прав

На COD-ADMIN под user:

```bash
chmod 600 "$HOME/Downloads/zabbix.conf.php"
scp "$HOME/Downloads/zabbix.conf.php" master@cod-srv.cod.ssa.prof:/home/master/
```

На COD-SRV от root. Первоначальный root:_php_fpm 0640 не работал, поскольку PHP-FPM использует эффективную группу _webserver. Проверенный на стенде вариант:

```bash
CONF=/var/www/webapps/zabbix/ui/conf/zabbix.conf.php
install -o _php_fpm -g root -m 400 /home/master/zabbix.conf.php "$CONF"
ls -l "$CONF"
runuser -u _php_fpm -g _webserver -- test -r "$CONF" && echo "PHP-FPM config read: OK"
runuser -u _php_fpm -g _webserver -- test ! -w "$CONF" && echo "PHP-FPM config write protection: OK"
systemctl restart php8.3-fpm
systemctl is-active php8.3-fpm
nginx -t
```

Режим 0400 не даёт обычной записи, однако владелец _php_fpm технически может менять режим файла. Более строгий вариант root:_webserver 0640 потребует отдельной проверки и даст чтение всей группе; не выдавать его за проверенное решение. Открыть страницу входа. Удалить временные копии только после успешной проверки.

```bash
rm -f /home/master/zabbix.conf.php
test ! -e /home/master/zabbix.conf.php && echo "Temporary configuration removed: OK"
```

На COD-ADMIN:

```bash
rm -f "$HOME/Downloads/zabbix.conf.php"
test ! -e "$HOME/Downloads/zabbix.conf.php" && echo "Downloaded configuration removed: OK"
```

![cod-admin-zabbix-config-transfer](images/module-B/14/cod-admin-zabbix-config-transfer.png)

![cod-srv-zabbix-frontend-config-path](images/module-B/14/cod-srv-zabbix-frontend-config-path.png)

![cod-srv-zabbix-frontend-config-install](images/module-B/14/cod-srv-zabbix-frontend-config-install.png)

![cod-srv-zabbix-frontend-config-check](images/module-B/14/cod-srv-zabbix-frontend-config-check.png)

![cod-srv-zabbix-php-fpm-process-identity](images/module-B/14/cod-srv-zabbix-php-fpm-process-identity.png)

![cod-srv-zabbix-frontend-config-permissions-fixed](images/module-B/14/cod-srv-zabbix-frontend-config-permissions-fixed.png)

![cod-srv-zabbix-php-fpm-restart](images/module-B/14/cod-srv-zabbix-php-fpm-restart.png)

![cod-admin-zabbix-login-page](images/module-B/14/cod-admin-zabbix-login-page.png)

![cod-srv-zabbix-frontend-config-cleanup](images/module-B/14/cod-srv-zabbix-frontend-config-cleanup.png)

![cod-admin-zabbix-config-cleanup](images/module-B/14/cod-admin-zabbix-config-cleanup.png)

### 21.10. Пароль Admin и контроль служб

Войти Admin с начальным паролем zabbix. User settings → Profile → Change password. Новый пароль строго по 14.3.1. При отказе из-за common/context-specific password открыть Users → Authentication, временно снять Avoid easy-to-guess passwords, сохранить; повторить смену пароля. Сессия завершается после изменения, войти заново. Пользователь подтвердил успешный вход с изменённым паролем, отдельный скрин входа не предоставлен. Восстановить Avoid easy-to-guess passwords; оставить 8 символов и требования букв обоих регистров, цифры и спецсимвола. Не отключать политику постоянно.

```bash
for SERVICE in postgresql nginx pgadmin4 zabbix_pgsql php8.3-fpm; do
echo "===== $SERVICE ====="
systemctl is-active "$SERVICE"
systemctl is-enabled "$SERVICE"
done
ss -lnt | grep -E ':(5050|5432|8080|8765|10051)[[:space:]]'
free -h
df -h /
tail -n 25 /var/log/zabbix/zabbix_server.log
```

![cod-admin-zabbix-dashboard-before](images/module-B/14/cod-admin-zabbix-dashboard-before.png)

![cod-admin-zabbix-admin-profile](images/module-B/14/cod-admin-zabbix-admin-profile.png)

![cod-admin-zabbix-password-policy-after](images/module-B/14/cod-admin-zabbix-password-policy-after.png)

![cod-admin-zabbix-password-session-expired](images/module-B/14/cod-admin-zabbix-password-session-expired.png)

![cod-admin-zabbix-password-policy-restored](images/module-B/14/cod-admin-zabbix-password-policy-restored.png)

![cod-srv-zabbix-frontend-functional-check](images/module-B/14/cod-srv-zabbix-frontend-functional-check.png)

![cod-srv-zabbix-snmp-packages-check](images/module-B/14/cod-srv-zabbix-snmp-packages-check.png)

![cod-srv-zabbix-agent-packages-check](images/module-B/14/cod-srv-zabbix-agent-packages-check.png)

![cod-srv-zabbix-final-logs-check](images/module-B/14/cod-srv-zabbix-final-logs-check.png)

### 21.11. Инструменты проверки и необязательный локальный агент COD-SRV

```bash
apt-get install -y net-snmp-clients net-snmp-utils snmp-mibs-std
```

Следующий блок нужен только для дополнительного мониторинга самого COD-SRV и проверки локального агента; для четырёх обязательных узлов его можно пропустить. Если утилита zabbix_get отсутствует, установить пакет zabbix-agent, как на проверенном стенде.

```bash
apt-get install -y zabbix-agent
rpm -q zabbix-agent net-snmp-clients net-snmp-utils snmp-mibs-std
CONF=/etc/zabbix/zabbix_agentd.conf
cp -a "$CONF" "$CONF.bak-$(date +%F-%H%M%S)"
sed -i -E '/^[[:space:]]*ListenIP=/d' "$CONF"
echo 'ListenIP=127.0.0.1' >> "$CONF"
systemctl enable --now zabbix_agentd
systemctl status zabbix_agentd --no-pager -l
ss -lnt | grep ':10050'
zabbix_get -s 127.0.0.1 -p 10050 -k agent.ping
```

Server и ServerActive = 127.0.0.1, Hostname=cod-srv.cod.ssa.prof. В Data collection → Hosts изменить существующий Zabbix server: Host name cod-srv.cod.ssa.prof, Visible name COD-SRV, интерфейс 127.0.0.1:10050, шаблоны Linux by Zabbix agent и Zabbix server health сохранить. Проверить зелёный ZBX и Latest data. COD-SRV — дополнительный локальный мониторинг, не один из четырёх обязательных узлов 14.4.1.

![cod-srv-zabbix-monitoring-tools-install](images/module-B/14/cod-srv-zabbix-monitoring-tools-install.png)

![cod-srv-zabbix-monitoring-tools-check](images/module-B/14/cod-srv-zabbix-monitoring-tools-check.png)

![cod-srv-zabbix-agent-files-check](images/module-B/14/cod-srv-zabbix-agent-files-check.png)

![cod-srv-zabbix-agent-config-before](images/module-B/14/cod-srv-zabbix-agent-config-before.png)

![cod-srv-zabbix-monitoring-targets-dns-check](images/module-B/14/cod-srv-zabbix-monitoring-targets-dns-check.png)

![cod-srv-zabbix-monitoring-targets-network-check](images/module-B/14/cod-srv-zabbix-monitoring-targets-network-check.png)

![cod-srv-zabbix-agent-config-after](images/module-B/14/cod-srv-zabbix-agent-config-after.png)

![cod-srv-zabbix-agent-service-start](images/module-B/14/cod-srv-zabbix-agent-service-start.png)

![cod-srv-zabbix-agent-port-check](images/module-B/14/cod-srv-zabbix-agent-port-check.png)

![cod-srv-zabbix-agent-metrics-check](images/module-B/14/cod-srv-zabbix-agent-metrics-check.png)

![cod-admin-zabbix-local-host-before](images/module-B/14/cod-admin-zabbix-local-host-before.png)

![cod-admin-zabbix-local-host-config](images/module-B/14/cod-admin-zabbix-local-host-config.png)

![cod-admin-zabbix-local-host-available](images/module-B/14/cod-admin-zabbix-local-host-available.png)

![cod-admin-zabbix-local-host-latest-data](images/module-B/14/cod-admin-zabbix-local-host-latest-data.png)

![cod-srv-zabbix-gateway-discovery](images/module-B/14/cod-srv-zabbix-gateway-discovery.png)

### 21.12. DNS для мониторинга (только если записи отсутствуют)

Если внутренние A/PTR записи COD-GW уже существуют и корректны, этот раздел пропустить. На исходном стенде обнаружено их отсутствие. PUB находится в публичной зоне ssa.prof, а не cod.ssa.prof. Внешнее имя cod-gw.ssa.prof указывает на 55.55.55.55, внутреннее cod-gw.cod.ssa.prof — на 192.168.10.1. Для SNMP внутри ЦОД использовать внутреннее имя. BIND и Kea работали, исправляем записи, не расширяя TSIG policy.

```bash
systemctl status bind --no-pager -l
named-checkconf
rndc status
rndc sync cod.ssa.prof
rndc sync 10.168.192.in-addr.arpa
rndc sync 20.168.192.in-addr.arpa
BACKUP=/root/dns-backup-$(date +%F-%H%M%S)
mkdir -m 700 "$BACKUP"
cp -a /etc/bind/zone/dynamic/{cod.ssa.prof,192.168.10.rev,192.168.20.rev} "$BACKUP/"
rndc freeze cod.ssa.prof
nano /etc/bind/zone/dynamic/cod.ssa.prof
```

В контексте $ORIGIN cod.ssa.prof. добавить `cod-gw IN A 192.168.10.1` и увеличить SOA serial (на стенде 2026121401, на другом стенде выбрать значение больше текущего).

```bash
named-checkzone cod.ssa.prof /etc/bind/zone/dynamic/cod.ssa.prof
rndc thaw cod.ssa.prof
rndc freeze 10.168.192.in-addr.arpa
nano /etc/bind/zone/dynamic/192.168.10.rev
```

В контексте $ORIGIN 10.168.192.in-addr.arpa. добавить `1 IN PTR cod-gw.cod.ssa.prof.` и увеличить serial. Не удалять существующие записи DHCP/DHCID. Затем:

```bash
named-checkzone 10.168.192.in-addr.arpa /etc/bind/zone/dynamic/192.168.10.rev
rndc thaw 10.168.192.in-addr.arpa
named-checkconf -z
systemctl restart bind
systemctl is-active bind kea-dhcp4 kea-dhcp-ddns
for HOST in cod-gw cod-sw-core cod-srv node srv1 srv2 cod-admin data; do
FQDN="$HOST.cod.ssa.prof"
IP=$(dig @127.0.0.1 "$FQDN" A +short)
echo "$FQDN A: $IP"
if [ -n "$IP" ]; then dig @127.0.0.1 -x "$IP" +short; fi
done
dig @192.168.10.3 pub.ssa.prof A +short
ping -c 4 pub.ssa.prof
```

На COD-ADMIN проверить getent hosts cod-gw.cod.ssa.prof, dig A/PTR и ping. После исправления все восемь внутренних имён имеют согласованные A/PTR, PUB разрешается в 212.78.93.2, ping работает. DHCP/DDNS остаются активны.

![cod-srv-bind-service-check](images/module-B/14/cod-srv-bind-service-check.png)

![cod-srv-dns-rndc-status](images/module-B/14/cod-srv-dns-rndc-status.png)

![cod-srv-dns-udp-listen](images/module-B/14/cod-srv-dns-udp-listen.png)

![cod-srv-dns-tcp-listen](images/module-B/14/cod-srv-dns-tcp-listen.png)

![cod-srv-dns-zone-paths](images/module-B/14/cod-srv-dns-zone-paths.png)

![cod-srv-dns-forward-before](images/module-B/14/cod-srv-dns-forward-before.png)

![cod-srv-dns-reverse-before](images/module-B/14/cod-srv-dns-reverse-before.png)

![cod-srv-dns-update-policy](images/module-B/14/cod-srv-dns-update-policy.png)

![cod-srv-dns-kea-check](images/module-B/14/cod-srv-dns-kea-check.png)

![cod-srv-dns-record-search](images/module-B/14/cod-srv-dns-record-search.png)

![cod-srv-dns-targets-before](images/module-B/14/cod-srv-dns-targets-before.png)

![cod-srv-dns-backup](images/module-B/14/cod-srv-dns-backup.png)

![cod-srv-dns-forward-fix](images/module-B/14/cod-srv-dns-forward-fix.png)

![cod-srv-dns-reverse-fix](images/module-B/14/cod-srv-dns-reverse-fix.png)

![cod-srv-dns-reverse-thaw](images/module-B/14/cod-srv-dns-reverse-thaw.png)

![cod-srv-dns-all-records-check](images/module-B/14/cod-srv-dns-all-records-check.png)

![cod-srv-dns-network-check](images/module-B/14/cod-srv-dns-network-check.png)

![cod-admin-dns-gateway-check](images/module-B/14/cod-admin-dns-gateway-check.png)

![cod-srv-dns-zone-status](images/module-B/14/cod-srv-dns-zone-status.png)

![cod-srv-dns-after-restart](images/module-B/14/cod-srv-dns-after-restart.png)

![cod-admin-dns-gateway-ping](images/module-B/14/cod-admin-dns-gateway-ping.png)

![pub-network-address-check](images/module-B/14/pub-network-address-check.png)

![cod-srv-dns-targets-detail](images/module-B/14/cod-srv-dns-targets-detail.png)

![cod-srv-dns-targets-final](images/module-B/14/cod-srv-dns-targets-final.png)

![cod-srv-pub-ping-check](images/module-B/14/cod-srv-pub-ping-check.png)

### 21.13. PUB — установка и конфигурация агента

На PUB (212.78.93.2/24, шлюз 212.78.93.1). DNS имя pub.ssa.prof, системное hostname pub. Работать от root.

```bash
hostname -f
ip -br a
ip route
cat /etc/resolv.conf
ping -c 4 192.168.10.3
getent hosts cod-srv.cod.ssa.prof
apt-cache policy zabbix-agent
apt-get install -y zabbix-agent
rpm -q zabbix-agent
/usr/sbin/zabbix_agentd -V
CONF=/etc/zabbix/zabbix_agentd.conf
cp -a "$CONF" "$CONF.bak-$(date +%F-%H%M%S)"
sed -i -E '/^[[:space:]]*(Server|ServerActive|Hostname|ListenIP|ListenPort)=/d' "$CONF"
cat >> "$CONF" <<'EOF'

Server=192.168.10.3
ServerActive=192.168.10.3
Hostname=PUB
ListenIP=212.78.93.2
ListenPort=10050
EOF
grep -Ev '^[[:space:]]*(#|$)' "$CONF"
systemctl enable --now zabbix_agentd
systemctl status zabbix_agentd --no-pager -l
ss -lnt | grep ':10050'
tail -n 15 /var/log/zabbix/zabbix_agentd.log
```

На COD-SRV выполнить удалённый опрос (см. 21.16). До регистрации host not found для active checks ожидаемо. В веб-интерфейсе Data collection → Hosts → Create host: Host name PUB, DNS pub.ssa.prof, IP 212.78.93.2, Connect to DNS, port 10050, шаблон Linux by Zabbix agent. На снимках выбрана Linux servers; итоговая обязательная группа Servers назначена на этапе 21.17. После Add зелёный ZBX, в логе active check configuration update is working again. В Latest data видно 77 элементов, из них 12 Not supported на момент снимка; не считать все метрики проверенными.

![pub-zabbix-network-before](images/module-B/14/pub-zabbix-network-before.png)

![pub-zabbix-server-connectivity](images/module-B/14/pub-zabbix-server-connectivity.png)

![pub-zabbix-agent-before](images/module-B/14/pub-zabbix-agent-before.png)

![pub-zabbix-agent-install](images/module-B/14/pub-zabbix-agent-install.png)

![pub-zabbix-agent-installed](images/module-B/14/pub-zabbix-agent-installed.png)

![pub-zabbix-agent-config](images/module-B/14/pub-zabbix-agent-config.png)

![pub-zabbix-agent-service-check](images/module-B/14/pub-zabbix-agent-service-check.png)

![pub-zabbix-agent-remote-check](images/module-B/14/pub-zabbix-agent-remote-check.png)

![pub-zabbix-host-create](images/module-B/14/pub-zabbix-host-create.png)

![pub-zabbix-host-available](images/module-B/14/pub-zabbix-host-available.png)

![pub-zabbix-latest-data](images/module-B/14/pub-zabbix-latest-data.png)

![pub-zabbix-agent-final-log](images/module-B/14/pub-zabbix-agent-final-log.png)

### 21.14. DATA — установка и конфигурация агента

На DATA (192.168.20.2/24, шлюз 192.168.20.1) выполнить от root.

**Проверка сети и установка агента:**

```bash
clear
hostname -f
ip -br a
ip route
cat /etc/resolv.conf
ping -c 4 192.168.10.3
getent hosts cod-srv.cod.ssa.prof
apt-cache policy zabbix-agent
apt-get install -y zabbix-agent
rpm -q zabbix-agent
/usr/sbin/zabbix_agentd -V
```

**Настройка агента:**

```bash
clear
CONF=/etc/zabbix/zabbix_agentd.conf
cp -a "$CONF" "$CONF.bak-$(date +%F-%H%M%S)"
sed -i -E '/^[[:space:]]*(Server|ServerActive|Hostname|ListenIP|ListenPort)=/d' "$CONF"
cat >> "$CONF" <<'EOF'

Server=192.168.10.3
ServerActive=192.168.10.3
Hostname=DATA
ListenIP=192.168.20.2
ListenPort=10050
EOF
grep -Ev '^[[:space:]]*(#|$)' "$CONF"
```

**Запуск и проверка агента:**

```bash
clear
systemctl enable --now zabbix_agentd
systemctl restart zabbix_agentd
systemctl status zabbix_agentd --no-pager -l
ss -lnt | grep ':10050'
tail -n 15 /var/log/zabbix/zabbix_agentd.log
```

**На COD-SRV — удалённая проверка:**

```bash
clear
zabbix_get -s data.cod.ssa.prof -p 10050 -k agent.ping
zabbix_get -s data.cod.ssa.prof -p 10050 -k agent.version
zabbix_get -s data.cod.ssa.prof -p 10050 -k system.hostname
```

До регистрации узла в Zabbix сообщение host not found для активных проверок допустимо. После создания узла проверить доступность агента и поступление данных.

Создать DATA в Zabbix: DNS data.cod.ssa.prof, IP 192.168.20.2, Connect to DNS, port 10050, Linux by Zabbix agent. На исходном снимке Linux servers; итоговая группа Servers назначена на этапе 21.17. Агент отвечает.

![data-zabbix-network-before](images/module-B/14/data-zabbix-network-before.png)

![data-zabbix-server-connectivity](images/module-B/14/data-zabbix-server-connectivity.png)

![data-zabbix-agent-before](images/module-B/14/data-zabbix-agent-before.png)

![data-zabbix-agent-installed](images/module-B/14/data-zabbix-agent-installed.png)

![data-zabbix-agent-config](images/module-B/14/data-zabbix-agent-config.png)

![data-zabbix-agent-service-start](images/module-B/14/data-zabbix-agent-service-start.png)

![data-zabbix-agent-service-check](images/module-B/14/data-zabbix-agent-service-check.png)

![data-zabbix-agent-remote-check](images/module-B/14/data-zabbix-agent-remote-check.png)

![data-zabbix-host-create](images/module-B/14/data-zabbix-host-create.png)

### 21.15. NODE — установка и конфигурация агента

На NODE (192.168.10.4/24 на vmbr0) выполнить от root. При отказе в доступе к конфигурации перейти в root; права файла не изменять.

**Проверка сети и установка агента:**

```bash
clear
hostname -f
ip -br a
ip route
cat /etc/resolv.conf
ping -c 4 192.168.10.3
getent hosts cod-srv.cod.ssa.prof
apt-cache policy zabbix-agent
apt-get install -y zabbix-agent
rpm -q zabbix-agent
/usr/sbin/zabbix_agentd -V
```

**Настройка агента:**

```bash
clear
CONF=/etc/zabbix/zabbix_agentd.conf
cp -a "$CONF" "$CONF.bak-$(date +%F-%H%M%S)"
sed -i -E '/^[[:space:]]*(Server|ServerActive|Hostname|ListenIP|ListenPort)=/d' "$CONF"
cat >> "$CONF" <<'EOF'

Server=192.168.10.3
ServerActive=192.168.10.3
Hostname=NODE
ListenIP=192.168.10.4
ListenPort=10050
EOF
grep -Ev '^[[:space:]]*(#|$)' "$CONF"
```

**Запуск и проверка агента:**

```bash
clear
systemctl enable --now zabbix_agentd
systemctl restart zabbix_agentd
systemctl status zabbix_agentd --no-pager -l
ss -lnt | grep ':10050'
tail -n 15 /var/log/zabbix/zabbix_agentd.log
```

**На COD-SRV — удалённая проверка:**

```bash
clear
zabbix_get -s node.cod.ssa.prof -p 10050 -k agent.ping
zabbix_get -s node.cod.ssa.prof -p 10050 -k agent.version
zabbix_get -s node.cod.ssa.prof -p 10050 -k system.hostname
```

До регистрации узла в Zabbix сообщение host not found для активных проверок допустимо. После создания узла проверить доступность агента и поступление данных.

Создать NODE в Zabbix: DNS node.cod.ssa.prof, IP 192.168.10.4, Connect to DNS, port 10050, Linux by Zabbix agent. На исходном снимке Linux servers; группа Hypervisors назначена на этапе 21.17. Требуется дополнительный шаблон Proxmox VE by HTTP с рабочей авторизацией API. Дополнительный этап выполнен, см. 21.18–21.23.

![node-zabbix-agent-installed](images/module-B/14/node-zabbix-agent-installed.png)

![node-zabbix-agent-before-config](images/module-B/14/node-zabbix-agent-before-config.png)

![node-zabbix-agent-config](images/module-B/14/node-zabbix-agent-config.png)

![node-zabbix-agent-service-start](images/module-B/14/node-zabbix-agent-service-start.png)

![node-zabbix-agent-service-check](images/module-B/14/node-zabbix-agent-service-check.png)

![node-zabbix-agent-remote-check](images/module-B/14/node-zabbix-agent-remote-check.png)

![node-zabbix-host-create](images/module-B/14/node-zabbix-host-create.png)

### 21.16. Проверка Linux-агентов и оставшиеся требования

```bash
for HOST in 127.0.0.1 pub.ssa.prof data.cod.ssa.prof node.cod.ssa.prof; do
echo "===== $HOST ====="
for KEY in agent.ping agent.version system.hostname system.uptime system.cpu.num 'vm.memory.size[total]' 'vfs.fs.size[/,total]'; do
echo "===== $KEY ====="
zabbix_get -s "$HOST" -p 10050 -k "$KEY"
done
done
```

Все четыре агента возвращают agent.ping=1 и версию 7.0.32, в Hosts зелёный ZBX. Latest data содержит элементы PUB, DATA, NODE; наличие всех значений отдельно не подтверждено.

**Не считать задание 14 закрытым.** Группы Servers, Hypervisors и Network devices созданы (см. 21.17). Proxmox VE by HTTP для NODE настроен (21.18–21.23); COD-GW добавлен в Network devices, фактический сбор данных подтверждён в 21.24–21.27; остаётся итоговая сверка соответствия 14.4.1–14.4.6.1. Снимки повторного входа Admin не требуем, вход подтверждён пользователем. Восстановленные PNG загружены в images/module-B/14/.

![zabbix-all-linux-hosts-added](images/module-B/14/zabbix-all-linux-hosts-added.png)

![zabbix-linux-hosts-latest-data](images/module-B/14/zabbix-linux-hosts-latest-data.png)

![zabbix-all-agents-check](images/module-B/14/zabbix-all-agents-check.png)


### 21.17. Создание групп и распределение узлов

На COD-ADMIN открыть веб-интерфейс Zabbix по адресу https://cod-srv.cod.ssa.prof:8080/. Перейти в **Data collection → Host groups → Create host group**. Создать группы `Servers`, `Hypervisors`, `Network devices`, если они ещё отсутствуют. Не удалять стандартные группы.

![Созданные группы](images/module-B/14/zabbix-host-groups-created.png)

Перейти в **Data collection → Hosts → PUB**. В поле **Host groups** выбрать Servers и убрать Linux servers. Остальные параметры, включая шаблон Linux by Zabbix agent, DNS pub.ssa.prof и порт 10050, не изменять. Нажать Update.

![Группа PUB](images/module-B/14/pub-zabbix-host-group.png)

Аналогично для DATA выбрать Servers вместо Linux servers, оставить DNS data.cod.ssa.prof и порт 10050, нажать Update.

![Группа DATA](images/module-B/14/data-zabbix-host-group.png)

Для NODE выбрать Hypervisors вместо Linux servers. Сохранить Linux by Zabbix agent, DNS node.cod.ssa.prof и порт 10050. Нажать Update.

![Группа NODE](images/module-B/14/node-zabbix-host-group.png)

Вернуться в Data collection → Host groups и проверить итог:

| Группа | Узлы |
|---|---|
| Servers | DATA, PUB |
| Hypervisors | NODE |
| Network devices | Пока пустая, предназначена для COD-GW |
| Zabbix servers | COD-SRV |

![Итоговое распределение](images/module-B/14/zabbix-host-groups-final.png)

Результат подтверждён снимками. Linux servers оставлена пустой. Мониторинг через Proxmox API выполнен (21.18–21.23); SNMP для COD-GW настроен и проверен (21.24–21.27).

### 21.18. Подготовка Proxmox VE к мониторингу через API

На NODE от root:

```bash
hostname -f
ip -br a
pveversion
pvecm status
systemctl is-active pveproxy pvedaemon pvestatd
systemctl is-enabled pveproxy pvedaemon pvestatd
ss -lnt | grep ':8006'
pveum user list
pveum acl list
pveum role list
```

NODE: 192.168.10.4, PVE 9.1-4/alt1, службы active/enabled. Отсутствие corosync.conf объясняется автономным режимом; создавать кластер для мониторинга не нужно.

![node-proxmox-api-before](images/module-B/14/node-proxmox-api-before.png)

![node-proxmox-permissions-before](images/module-B/14/node-proxmox-permissions-before.png)

![node-proxmox-roles-before](images/module-B/14/node-proxmox-roles-before.png)

На COD-SRV проверить DNS, ICMP и HTTPS:

```bash
getent hosts node.cod.ssa.prof
ping -c 4 node.cod.ssa.prof
curl --cacert /etc/openssl/CA/certs/ca.crt -sS -o /dev/null \
  -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' \
  https://node.cod.ssa.prof:8006/api2/json/version
```

HTTP 401 без токена ожидаем; TLS verify 0 подтверждает доверие при явном указании CA.

![cod-srv-proxmox-api-connectivity](images/module-B/14/cod-srv-proxmox-api-connectivity.png)

### 21.19. Учётная запись и API-токен с правами чтения

На NODE:

```bash
pveum user add zabbix@pve -comment "Zabbix monitoring"
pveum acl modify / -user zabbix@pve -role PVEAuditor -propagate 1
pveum user list
pveum user permissions zabbix@pve
```

![node-proxmox-zabbix-user-permissions](images/module-B/14/node-proxmox-zabbix-user-permissions.png)

![node-proxmox-zabbix-user-permissions-part2](images/module-B/14/node-proxmox-zabbix-user-permissions-part2.png)

![node-proxmox-zabbix-user-permissions-part3](images/module-B/14/node-proxmox-zabbix-user-permissions-part3.png)

**ВНИМАНИЕ: перед созданием токена подготовить защищённое место для сохранения секрета (менеджер паролей). Секрет показывается только один раз при создании. Сохранить его немедленно вместе с идентификатором zabbix@pve!monitoring. Не помещать секрет в GitHub, скриншоты, историю команд или открытые файлы. При утрате потребуется перевыпустить токен и обновить макрос Zabbix.**

```bash
pveum user token add zabbix@pve monitoring -privsep 1
```

После сохранения секрета назначить права отдельно токену:

```bash
pveum acl modify / -token 'zabbix@pve!monitoring' -role PVEAuditor -propagate 1
pveum user token list zabbix@pve
pveum acl list
pveum user token permissions zabbix@pve monitoring
```

PVEAuditor обеспечивает чтение без полномочий управления ВМ. При privsep=1 эффективные права токена ограничены правами пользователя и токена.

![node-proxmox-zabbix-token-permissions](images/module-B/14/node-proxmox-zabbix-token-permissions.png)

![node-proxmox-zabbix-token-permissions-part2](images/module-B/14/node-proxmox-zabbix-token-permissions-part2.png)

### 21.20. Проверка авторизации API

На COD-SRV выполнить ввод секрета отдельной командой, не вставлять следующий блок до завершения read:

```bash
unset PVE_TOKEN
read -rsp 'Proxmox API token secret: ' PVE_TOKEN
```

Ввести только секрет UUID и нажать Enter.

```bash
echo
echo "Token length: ${#PVE_TOKEN}"
if [[ "$PVE_TOKEN" =~ ^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$ ]]; then
  echo "Token format: OK"
else
  echo "Token format: ERROR"
fi
```

На стенде первоначально введены 4 символа вместо 36; это вызвало HTTP 401. Также Bash интерпретировал !monitoring в двойных кавычках как обращение к истории (event not found). Использовать одинарные кавычки вокруг постоянной части заголовка; можно дополнительно отключить history expansion командой set +H. При неправильном формате повторить ввод.

```bash
for ENDPOINT in version nodes cluster/resources; do
  echo "===== $ENDPOINT ====="
  curl --cacert /etc/openssl/CA/certs/ca.crt -sS \
    -H 'Authorization: PVEAPIToken=zabbix@pve!monitoring='"$PVE_TOKEN" \
    -w '\nHTTP %{http_code}; TLS verify %{ssl_verify_result}\n' \
    "https://node.cod.ssa.prof:8006/api2/json/$ENDPOINT"
  echo
done
unset PVE_TOKEN
```

Все три запроса вернули HTTP 200 и TLS verify 0, узел online, получены сведения о хранилищах iscsi, iscsi-lvm, local, local-lvm.

![cod-srv-proxmox-api-auth-success](images/module-B/14/cod-srv-proxmox-api-auth-success.png)

### 21.21. Подключение шаблона и макросов

На COD-ADMIN открыть Data collection → Hosts → NODE. Добавить шаблон Proxmox VE by HTTP, сохранив Linux by Zabbix agent и группу Hypervisors. Нажать Update, затем открыть NODE → Macros → Inherited and host macros. Переопределить:

| Макрос | Значение |
|---|---|
| `{$PVE.TOKEN.ID}` | zabbix@pve!monitoring |
| `{$PVE.TOKEN.SECRET}` | сохранённый секрет (тип Secret text) |
| `{$PVE.URL.HOST}` | node.cod.ssa.prof |
| `{$PVE.URL.PORT}` | 8006 (наследуемое значение) |

Нажать Update. Не менять существующий агент и его интерфейс.

![node-zabbix-proxmox-template](images/module-B/14/node-zabbix-proxmox-template.png)

![node-zabbix-proxmox-macros](images/module-B/14/node-zabbix-proxmox-macros.png)

![node-zabbix-proxmox-host-updated](images/module-B/14/node-zabbix-proxmox-host-updated.png)

![node-zabbix-proxmox-latest-data](images/module-B/14/node-zabbix-proxmox-latest-data.png)

### 21.22. Устранение ошибки доверия TLS на COD-SRV

В журнале первоначально зафиксирован Bad hostname (<SET PVE HOST> до настройки макроса), затем certificate signer not trusted. Статус правил обнаружения сам по себе не доказывает получение данных.

```bash
tail -n 50 /var/log/zabbix/zabbix_server.log
grep -Ei 'proxmox|certificate|401|403' /var/log/zabbix/zabbix_server.log | tail -n 30
openssl verify -CAfile /usr/share/ca-certificates/ca-bundle.crt /etc/openssl/CA/certs/ca.crt
ls -ld /etc/pki/ca-trust/source/anchors/
command -v update-ca-trust
runuser -u zabbix -- curl -sS -o /dev/null \
  -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' \
  https://node.cod.ssa.prof:8006/api2/json/version
```

![cod-srv-zabbix-proxmox-log-check](images/module-B/14/cod-srv-zabbix-proxmox-log-check.png)

![cod-srv-proxmox-system-ca-check](images/module-B/14/cod-srv-proxmox-system-ca-check.png)

![cod-srv-proxmox-zabbix-ca-check](images/module-B/14/cod-srv-proxmox-zabbix-ca-check.png)

Добавить собственный корневой сертификат ЦОД из ранее настроенного УЦ в системное доверие. Не отключать проверку TLS и не копировать закрытый ключ.

```bash
install -o root -g root -m 644 /etc/openssl/CA/certs/ca.crt \
  /etc/pki/ca-trust/source/anchors/cod-ca.crt
update-ca-trust extract
ls -l /etc/pki/ca-trust/source/anchors/cod-ca.crt
openssl verify -CAfile /usr/share/ca-certificates/ca-bundle.crt /etc/openssl/CA/certs/ca.crt
curl -sS -o /dev/null -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' \
  https://node.cod.ssa.prof:8006/api2/json/version
runuser -u zabbix -- curl -sS -o /dev/null \
  -w 'HTTP %{http_code}; TLS verify %{ssl_verify_result}\n' \
  https://node.cod.ssa.prof:8006/api2/json/version
systemctl restart zabbix_pgsql
systemctl is-active zabbix_pgsql
systemctl is-enabled zabbix_pgsql
tail -n 25 /var/log/zabbix/zabbix_server.log
```

Ожидается OK от openssl, HTTP 401 и TLS verify 0 от обоих curl без токена. Служба active/enabled. В журнале до перезапуска также встречался Broken pipe; после запуска видны рабочие процессы и медленные SQL-запросы, которые сами по себе не означают ошибку API.

![cod-srv-zabbix-log-after-ca-fix](images/module-B/14/cod-srv-zabbix-log-after-ca-fix.png)

![cod-srv-proxmox-api-log-after-ca-fix](images/module-B/14/cod-srv-proxmox-api-log-after-ca-fix.png)

### 21.23. Проверка обнаружения и фактических метрик

Data collection → Hosts → NODE → Discovery: проверить пять правил Proxmox (Cluster, LXC, Node, QEMU, Storage). Все Enabled. В Items проверить API service status (proxmox.api.available), Get cluster resources (proxmox.cluster.resources) и Get cluster status (proxmox.cluster.status). Последние два — мастер-элементы HTTP agent с интервалом 5m и без хранения истории; при необходимости выбрать их и Execute now.

![cod-srv-proxmox-discovery-rules](images/module-B/14/cod-srv-proxmox-discovery-rules.png)

![cod-srv-proxmox-api-items](images/module-B/14/cod-srv-proxmox-api-items.png)

![cod-srv-proxmox-api-master-items](images/module-B/14/cod-srv-proxmox-api-master-items.png)

Monitoring → Latest data → NODE. Оставить поле Name пустым: имена элементов не обязаны содержать название шаблона. Очистить Name, нажать Apply. Видно 144 элемента, 132 Normal и 12 Not supported, обнаружены node и четыре хранилища.

![cod-srv-proxmox-discovered-metrics](images/module-B/14/cod-srv-proxmox-discovered-metrics.png)

В Name ввести API service status и Apply. Last value = OK (200) подтверждает успешную работу API непосредственно из Zabbix. Время последней проверки на снимке 12m 10s; это сохранённое значение.

![cod-srv-proxmox-api-service-status](images/module-B/14/cod-srv-proxmox-api-service-status.png)

12 неподдерживаемых элементов на снимке относятся к Linux by Zabbix agent (скорость интерфейсов bond0/ens18/vmbr0 и статистика ram), а не к Proxmox API. Не отключать их без отдельного анализа причин.

![cod-srv-node-unsupported-items](images/module-B/14/cod-srv-node-unsupported-items.png)

Очистить Name, Apply, в подфильтре TAG VALUES → name выбрать iscsi-lvm. Получены четыре фактических значения: content=rootdir,images; общий объём 19.98 GB; plugin type=lvm; использовано 0 B.

![cod-srv-proxmox-storage-metrics](images/module-B/14/cod-srv-proxmox-storage-metrics.png)

Мониторинг NODE через API и обнаружение хранилищ подтверждены. Мониторинг отдельных ВМ пока не подтверждён: в ответе cluster/resources на момент проверки нет QEMU/LXC. COD-GW через SNMP проверяется в 21.24–21.27; итоговая сверка приведена в 21.28.


### 21.24. Настройка SNMP на COD-GW

Пункты 14.4.6 и 14.4.6.1. Маршрутизатор EcoRouterOS, внутренний адрес 192.168.10.1, сервер мониторинга 192.168.10.3. Использовать консоль маршрутизатора. Исходный профиль безопасности 1 запрещает UDP/161; привязанный профиль нельзя редактировать. Создать профиль 2 с сохранением прежних правил и исключением только для сервера мониторинга:

```text
configure terminal
security-profile 2
rule 0 permit tcp any any eq 22
rule 1 deny tcp any any eq 23
rule 2 deny tcp any any eq 161
rule 3 deny udp any any eq 22
rule 4 deny udp any any eq 23
rule 5 permit udp host 192.168.10.3 host 192.168.10.1 eq 161
rule 6 deny udp any any eq 161
exit
security 2
end
show security-profile
show ip vrf
write memory
```

Проверить, что VRF default использует профиль 2, а разрешающее правило UDP/161 находится перед запрещающим. Затем включить SNMP с community только для чтения:

```text
configure terminal
snmp-server enable snmp vr default
snmp-server community SSA2027monitorRO ro
end
write memory
```

![cod-gw-snmp-security-profile2-commands](images/module-B/14/cod-gw-snmp-security-profile2-commands.png)

![cod-gw-snmp-security-profile2-created](images/module-B/14/cod-gw-snmp-security-profile2-created.png)

![cod-gw-snmp-security-profile2-applied](images/module-B/14/cod-gw-snmp-security-profile2-applied.png)

![cod-gw-snmp-security-config-saved](images/module-B/14/cod-gw-snmp-security-config-saved.png)

![Настройка SNMP и сохранение конфигурации COD-GW](images/module-B/14/cod-gw-snmp-configuration.png)

На COD-SRV от root выполнить:

```bash
getent hosts cod-gw.cod.ssa.prof
ping -c 4 cod-gw.cod.ssa.prof
snmpwalk -v2c -c SSA2027monitorRO cod-gw.cod.ssa.prof .1.3.6.1.2.1.1
```

Получены sysDescr EcoRouterOS, vm_qemu; sysObjectID 1.3.6.1.4.1.45555.2; sysName cod-gw и sysUpTime. Опрос SNMP с COD-SRV подтверждён. SNMPv2c не шифрует community, поэтому ограничение источника обязательно; использовать указанное значение только в конкурсном стенде.

![Проверка SNMP с COD-SRV](images/module-B/14/cod-srv-snmp-cod-gw-system-check.png)

### 21.25. Настройка тайм-аута SNMP в Zabbix

На COD-ADMIN открыть **Administration → General → Timeouts**. В поле **SNMP agent** установить `30s`, остальные значения оставить без изменения. Сохранить настройки (Configuration updated). Это глобальная настройка SNMP-проверок, применяемая также к другим узлам, если для элемента не задан индивидуальный тайм-аут.

На данном стенде обход ifTable занимал около 18,6 с, ifXTable — около 28,9 с. Короткий тайм-аут приводил к частичным ответам. Не увеличивать глобальный Timeout в конфигурационном файле сервера без необходимости.

### 21.26. Добавление COD-GW в Zabbix

На COD-ADMIN открыть **Data collection → Hosts → Create host**. Если COD-GW уже существует, открыть его настройки вместо создания дубликата.

| Поле | Значение |
|---|---|
| Host name / Visible name | COD-GW |
| Host groups | Network devices |
| Templates | Cisco IOS by SNMP |
| Interface | SNMP |
| IP address | 192.168.10.1 |
| DNS name | cod-gw.cod.ssa.prof |
| Connect to | DNS |
| Port | 161 |
| SNMP version | SNMPv2 |
| SNMP community | Значение, заданное на COD-GW в 21.24 |
| Max repetition count | 1 |
| Use combined requests | Снять флажок |
| Monitored by | Server |
| Enabled | Да |

Нажать Add или Update. Снимок первоначального создания показывает исходные параметры повторений; использовать итоговые значения из таблицы.

![Создание COD-GW](images/module-B/14/cod-gw-zabbix-host-create.png)

![Итоговые параметры опроса SNMP](images/module-B/14/cod-gw-zabbix-snmp-optimized-settings.png)

![Доступность COD-GW](images/module-B/14/cod-gw-zabbix-monitoring-enabled.png)

Не устанавливать промежуточный шаблон Network Generic Device by SNMP при новом развёртывании. Если он уже подключён, учесть, что Unlink and clear удаляет его элементы и их историю; заменить шаблон только при необходимости.

### 21.27. Проверка мониторинга COD-GW

В **Data collection → Hosts → COD-GW → Items** проверить мастер-элемент Cisco IOS: SNMP walk network interfaces (net.if.walk) и обнаруженные элементы интерфейсов. При необходимости запустить мастер-элемент через Execute now.

![Мастер-элементы Cisco](images/module-B/14/zabbix-cod-gw-cisco-interface-walk-retest.png)

![Обнаруженные элементы](images/module-B/14/zabbix-cod-gw-cisco-discovered-items-retest.png)

В **Monitoring → Latest data** выбрать COD-GW, очистить Name и нажать Apply. Проверить фактические значения трафика, ошибок, отброшенных пакетов, состояния и скорости интерфейсов.

![Фактические метрики интерфейсов](images/module-B/14/zabbix-cod-gw-cisco-interface-metrics-retest.png)

На момент проверки зарегистрировано 68 элементов (45 обнаруженных автоматически). Для COD получены 13,52 Кбит/с входящего и 419,22 Кбит/с исходящего трафика, состояние up (1), скорость 10 Гбит/с по SNMP, ошибки и отброшенные пакеты 0. Для DATA получено 414,89 Кбит/с входящего трафика. Это снимок текущего состояния, не нормативные значения. Используются 64-битные счётчики ifHCInOctets и ifHCOutOctets.

На COD-SRV проверить свежие записи журнала:

```bash
grep -F 'COD-GW' /var/log/zabbix/zabbix_server.log | tail -n 30
```

![Журнал повторной проверки](images/module-B/14/cod-srv-zabbix-cisco-snmp-retest-log.png)

В журнале остались ошибки предварительной обработки system.sw.os[sysDescr.0] и entity_sn.discovery. Проверить **Monitoring → Latest data → State: Not supported** и **Data collection → Hosts → COD-GW → Discovery**. Не отключать элементы вслепую. Долговременная стабильность и полное отсутствие неподдерживаемых элементов пока не подтверждены.

Базовый SNMP-мониторинг и получение статистики интерфейсов через Cisco IOS by SNMP подтверждены. Итоговая сверка требований приведена в 21.28.

[История диагностики, альтернативный шаблон и промежуточные скриншоты](diagnostics/14-cod-gw-snmp.md).

### 21.28. Итоговая проверка задания 14

На COD-ADMIN открыть **Data collection → Hosts**. Проверить четыре обязательных узла:

| Узел | Группа | DNS интерфейса | Шаблон |
|---|---|---|---|
| PUB | Servers | pub.ssa.prof | Linux by Zabbix agent |
| DATA | Servers | data.cod.ssa.prof | Linux by Zabbix agent |
| NODE | Hypervisors | node.cod.ssa.prof | Linux by Zabbix agent; Proxmox VE by HTTP |
| COD-GW | Network devices | cod-gw.cod.ssa.prof | Cisco IOS by SNMP |

![Итоговый список узлов Zabbix](images/module-B/14/zabbix-all-hosts-final.png)

На итоговом снимке все четыре узла включены, ZBX/SNMP зелёные, шаблоны и DNS-интерфейсы соответствуют заданию. COD-SRV — дополнительный узел, удалять его не требуется. Группы и Default time zone Europe/Moscow (Administration → General → GUI) подтверждены оператором стенда без отдельных итоговых снимков. Проверки HTTPS, перенаправления, PostgreSQL и входа Admin описаны выше. Отдельные неподдерживаемые метрики стандартных шаблонов не являются самостоятельным требованием задания; не отключать их без анализа. Задание 14 завершено для учебного стенда; это не официальная экспертная оценка.

## Этап 22. Кибер Бэкап 18.5 (задание 15)

**[Открыть отдельную полную инструкцию этапа 22 — команды и скриншоты](22-cyberbackup.md).**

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

## Этап 23. Бережливое производство (задание 16)

### 23.0. Скачивание и размещение файлов задания 16

Для 16.1 и 16.2 в репозитории подготовлены два отдельных шаблона:

- [changelog.txt](templates/module-B/changelog.txt) — журнал изменений с незаполненными датами и временем;
- [L3.drawio](templates/module-B/L3.drawio) — редактируемая схема L3 с адресами учебного стенда.

На COD-ADMIN выполнить под пользователем **master**. Если открыт терминал root, сначала выполнить `su - master`.

```bash
clear
mkdir -p /home/master/docs /home/master/task16-template
cd /home/master/task16-template
BASE="https://raw.githubusercontent.com/shiraorie/regional-ssa-2027/main/templates/module-B"
curl -fL "$BASE/changelog.txt" -o changelog.txt &&
curl -fL "$BASE/L3.drawio" -o L3.drawio &&
test -s changelog.txt &&
test -s L3.drawio &&
{
    if [ ! -s /home/master/docs/changelog.txt ]; then
        cp changelog.txt /home/master/docs/changelog.txt
    fi
    if [ ! -e /home/master/docs/L3.drawio ]; then
        cp L3.drawio /home/master/docs/L3.drawio
    fi
}
ls -l /home/master/docs/
```

Команды скачивают оба файла и копируют их в каталог для сдачи. Уже заполненный журнал и существующую схему не перезаписывают; при повторном скачивании оригиналы шаблонов остаются в `/home/master/task16-template/`. При ошибке curl проверить Интернет и DNS; не отключать проверку TLS.

При необходимости скачать **весь репозиторий** (инструкции, изображения, шаблоны) отдельным ZIP-архивом:

```bash
clear
cd /home/master
curl -fL https://github.com/shiraorie/regional-ssa-2027/archive/refs/heads/main.zip -o regional-ssa-2027.zip
```

Распаковать в отдельный каталог, например через `unzip regional-ssa-2027.zip`. Для задания 16 целиком архив скачивать необязательно.

### 23.1. Журнал изменений (16.1)

После скачивания открыть файл под пользователем master:

```bash
clear
date '+%d.%m.%Y %H:%M'
nano /home/master/docs/changelog.txt
```

В шаблоне 16 записей для основных заданий модуля Б и фактического результата резервного копирования. На чемпионате по ходу работы заменить `ДД.ММ.ГГГГ ЧЧ:ММ` на реальные даты и время, уточнить устройства и действия по фактической конфигурации. Удалить записи невыполненных заданий. Не оставлять незаполненные шаблонные строки и не указывать успешное завершение резервного копирования до проверки его итогового статуса.

Перед сдачей проверить:

```bash
clear
cat /home/master/docs/changelog.txt
grep -oE 'Б\\.[0-9]+' /home/master/docs/changelog.txt | sort -u
grep -nE 'ДД\\.ММ\\.ГГГГ|УКАЗАТЬ ФАКТИЧЕСКИЙ РЕЗУЛЬТАТ' /home/master/docs/changelog.txt
```

Должны быть записи как минимум по 10 различным выполненным заданиям, реальные даты и время; последняя команда не должна показывать оставшиеся шаблонные значения. Файл сдачи: `/home/master/docs/changelog.txt`.

### 23.2. Схема L3 (16.2)

После скачивания открыть `/home/master/docs/L3.drawio` в Draw.io (diagrams.net или настольной версии).

1. Сверить адреса и маски на всех устройствах COD и маршрутизаторах GW-*. На Linux использовать `ip -br -4 a`, на EcoRouter — `show ip interface brief` и при необходимости `show running-config`.
2. В частности, проверить внешнюю DHCP-аренду GW-CORE (ens18), аренду COD-ADMIN и плановый адрес ZSPD-FW. Указать фактические данные; не выдавать плановый адрес за подтверждённый.
3. Сохранить отредактированную схему в `/home/master/docs/L3.drawio`; при необходимости вместо Draw.io допустим экспорт в L3.png или L3.pdf.
4. Открыть итоговый файл, проверить читаемость. 

```bash
clear
ls -lh /home/master/docs/changelog.txt /home/master/docs/L3.drawio
```

На учебном стенде оба шаблона успешно скачаны в `/home/master/docs/` (changelog.txt — около 3 КБ, L3.drawio — около 27 КБ). Если скачивание производится от root, привести права в соответствие:

```bash
clear
chown master:master /home/master/docs
chown master:master /home/master/docs/{changelog.txt,L3.drawio}
chmod 0755 /home/master/docs
chmod 0644 /home/master/docs/{changelog.txt,L3.drawio}
ls -lh /home/master/docs/
```

По итоговому скриншоту подтверждены наличие файлов, владелец и группа master:master, права 0644. Фактическое заполнение журнала и сверка схемы выполняются участником на чемпионате.

### 23.3. Сохранение конфигураций маршрутизаторов (16.3)

На каждом из пяти маршрутизаторов GW-1, GW-2, GW-3, COD-GW и PROVIDER-GW в привилегированном режиме:

```text
enable
write memory
show running-config
show startup-config
```

Сравнить текущую и загрузочную конфигурации. Команда `show startup-config` проверена на EcoRouterOS Rose. Перезагрузка для этого задания не требуется. На скриншотах скрывать значения SNMP community, пароли и другие секреты.

По представленным скриншотам параметры пяти маршрутизаторов визуально сверены: в видимых строках расхождений не выявлено. На части скриншотов заголовки команд или начальные строки обрезаны; отдельное машинное построчное сравнение и перезагрузка не проводились.

Скриншоты загружены в [images/module-B/16/](images/module-B/16/):

| Устройство | Текущая конфигурация | Загрузочная конфигурация |
|---|---|---|
| GW-1 | [gw-1-running-config-01.png](images/module-B/16/gw-1-running-config-01.png), [gw-1-running-config-02.png](images/module-B/16/gw-1-running-config-02.png) | [gw-1-startup-config-01.png](images/module-B/16/gw-1-startup-config-01.png), [gw-1-startup-config-02.png](images/module-B/16/gw-1-startup-config-02.png) |
| GW-2 | [gw-2-running-config-01.png](images/module-B/16/gw-2-running-config-01.png), [gw-2-running-config-02.png](images/module-B/16/gw-2-running-config-02.png) | [gw-2-startup-config-01.png](images/module-B/16/gw-2-startup-config-01.png), [gw-2-startup-config-02.png](images/module-B/16/gw-2-startup-config-02.png) |
| GW-3 | [gw-3-running-config-01.png](images/module-B/16/gw-3-running-config-01.png), [gw-3-running-config-02.png](images/module-B/16/gw-3-running-config-02.png) | [gw-3-startup-config-01.png](images/module-B/16/gw-3-startup-config-01.png), [gw-3-startup-config-02.png](images/module-B/16/gw-3-startup-config-02.png) |
| COD-GW | [cod-gw-running-config-01.png](images/module-B/16/cod-gw-running-config-01.png), [cod-gw-running-config-02.png](images/module-B/16/cod-gw-running-config-02.png) | [cod-gw-startup-config-01.png](images/module-B/16/cod-gw-startup-config-01.png), [cod-gw-startup-config-02.png](images/module-B/16/cod-gw-startup-config-02.png) |
| PROVIDER-GW | [provider-gw-running-config-01.png](images/module-B/16/provider-gw-running-config-01.png), [provider-gw-running-config-02.png](images/module-B/16/provider-gw-running-config-02.png) | [provider-gw-startup-config-01.png](images/module-B/16/provider-gw-startup-config-01.png), [provider-gw-startup-config-02.png](images/module-B/16/provider-gw-startup-config-02.png) |

Задание 16.3: по предоставленным снимкам выполнена визуальная проверка пяти маршрутизаторов. Файлы для 16.1 и 16.2 размещены на COD-ADMIN с корректными владельцами и правами; финальное заполнение и сверка — по фактической конфигурации чемпионата.
