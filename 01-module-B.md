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

На учебном стенде установлен Proxmox VE 9.1.1 на Debian 13.2 вместо Альт Виртуализации 11. Настройка проверена на данном гипервизоре. Короткое имя узла — `node`, полное доменное имя — `node.cod.ssa.prof`. В модуле Д упоминается `node1`; в данном учебном решении используется согласованное имя `node`.

> **ВНИМАНИЕ:** переименование выполняется внутри NODE, а не на внешнем гипервизоре. Способ предназначен для автономного узла без созданных гостевых машин и контейнеров. Не применяйте его к действующему кластеру.

Проверяем исходное состояние:

```bash
cat /etc/os-release
hostnamectl
cat /etc/hosts
pveversion
ls /etc/pve/nodes/
ip -br link
```

<p align="center">
  <img src="images/module-B/01/hostname-node-before.png" width="700" />
</p>

Создаём резервные копии:

```bash
cp /etc/hostname /root/hostname.bak
cp /etc/hosts /root/hosts.bak
```

Открываем файл имени устройства:

```bash
nano /etc/hostname
```

Записываем короткое имя:

```text
node
```

Открываем файл локального разрешения имён:

```bash
nano /etc/hosts
```

> **ВАЖНО!** IP-адрес устройства NODE на вашем стенде может отличаться от адреса, представленного на скриншоте. Не копируйте IP-адрес из примера. Сохраните существующий IP-адрес в файле `/etc/hosts`, изменив только короткое и полное доменные имена устройства. Настройка IP-адресации будет выполняться отдельно.

Строка с именем узла должна иметь следующий вид (вместо обозначения IP-адреса оставьте фактический адрес вашего узла):

```text
<ТЕКУЩИЙ_IP_NODE> node.cod.ssa.prof node
```

Остальные строки оставляем без изменений. Сохраняем файлы и проверяем:

```bash
cat /etc/hostname
cat /etc/hosts
```

<p align="center">
  <img src="images/module-B/01/hostname-node-config.png" width="700" />
</p>

Перезагружаем автономный пустой гипервизор:

```bash
reboot
```

После загрузки проверяем:

```bash
hostname
hostname -f
ls /etc/pve/nodes/
systemctl is-active pve-cluster pveproxy pvedaemon
```

Ожидаем короткое имя `node`, FQDN `node.cod.ssa.prof` и состояние `active` у трёх служб.

<p align="center">
  <img src="images/module-B/01/hostname-node.png" width="700" />
</p>

На учебном стенде все три службы активны, имена подтверждены. В каталоге /etc/pve/nodes/ остался старый каталог NODE; не удаляем его без проверки содержимого. Доступность веб-интерфейса и окончательную сетевую конфигурацию проверим позднее в задании 10.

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
