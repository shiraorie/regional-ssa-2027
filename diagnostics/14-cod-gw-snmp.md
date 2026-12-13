# Задание 14 — диагностика SNMP COD-GW

Материал справочный, не является обязательной последовательностью настройки. На стенде первоначальный Cisco IOS by SNMP с коротким тайм-аутом давал частичные ответы; временно проверялся Network Generic Device by SNMP. После увеличения SNMP timeout до 30s и использования Max repetition count=1 без combined requests повторный тест Cisco подтвердил сбор 64-битных счётчиков. Универсальный шаблон не требуется для основного решения.

## История диагностики и снимки

![cod-gw-zabbix-generic-template-settings.png](../images/module-B/14/cod-gw-zabbix-generic-template-settings.png)

![cod-gw-zabbix-generic-template-updated.png](../images/module-B/14/cod-gw-zabbix-generic-template-updated.png)

![cod-gw-zabbix-latest-data.png](../images/module-B/14/cod-gw-zabbix-latest-data.png)

![cod-srv-zabbix-cod-gw-snmp-errors.png](../images/module-B/14/cod-srv-zabbix-cod-gw-snmp-errors.png)

![cod-gw-snmp-manual-diagnostics.png](../images/module-B/14/cod-gw-snmp-manual-diagnostics.png)

![cod-srv-snmp-cod-gw-interfaces.png](../images/module-B/14/cod-srv-snmp-cod-gw-interfaces.png)

![cod-gw-zabbix-snmp-walk-not-supported.png](../images/module-B/14/cod-gw-zabbix-snmp-walk-not-supported.png)

![cod-gw-zabbix-latest-data-after-optimization.png](../images/module-B/14/cod-gw-zabbix-latest-data-after-optimization.png)

![cod-srv-zabbix-snmp-log-after-optimization.png](../images/module-B/14/cod-srv-zabbix-snmp-log-after-optimization.png)

![zabbix-generic-snmp-template-search.png](../images/module-B/14/zabbix-generic-snmp-template-search.png)

![cod-gw-zabbix-generic-discovery-rules.png](../images/module-B/14/cod-gw-zabbix-generic-discovery-rules.png)

![cod-gw-zabbix-generic-latest-data.png](../images/module-B/14/cod-gw-zabbix-generic-latest-data.png)

![cod-gw-zabbix-generic-interface-metrics.png](../images/module-B/14/cod-gw-zabbix-generic-interface-metrics.png)

![cod-gw-zabbix-generic-unsupported-items.png](../images/module-B/14/cod-gw-zabbix-generic-unsupported-items.png)

![cod-gw-zabbix-generic-server-log.png](../images/module-B/14/cod-gw-zabbix-generic-server-log.png)

Оставшиеся ошибки Cisco: предварительная обработка system.sw.os[sysDescr.0] и entity_sn.discovery. Не считать их устранёнными до отдельной проверки. Старые тайм-ауты не доказывают текущую неисправность.

![Журнал повторной проверки](../images/module-B/14/cod-srv-zabbix-cisco-snmp-retest-log.png)
