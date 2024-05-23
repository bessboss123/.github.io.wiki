Предисловие
Модули настоящего задания очень сильно связаны друг с другом. Например, это касается VPN (Модуль 3. Пункт 7) и Контроллера домена (Модуль 2. Пункт 3). Несмотря на то, что они находятся в разных модулях логичнее сначала настроить всю сетевую связанность, в том числе и VPN, а уже после Контроллер домена.
По идеи задания временное подключение используется для быстрого ввода устройства CLI в домен. Тем не менее в данном решении данное подключение не осуществляется, так как было принято решение предоставить устройству CLI функциональный VPN до HQ-R, что обосновано необходимостью для студентов обладать данным навыком в дисциплине.
Настоящее задание предполагает, что в стенд не имеет доступа к Интернету, тем не менее в данном решение Интернет подключён к устройству ISP для скачивание пакетов с общедоступного репозитория.
Выбор операционной системы зависит от образовательной организации. В данном решении предполагается использования только [RedOS 7.3.3 Minimal installation](https://files.red-soft.ru/redos/7.3/x86_64/iso/redos-MUROM-7.3.3-20230815.0-Everything-x86_64-DVD1.iso) и [RedOS 7.3.3 Workstation (MATE)](https://files.red-soft.ru/redos/7.3/x86_64/iso/redos-MUROM-7.3.3-20230815.0-Everything-x86_64-DVD1.iso)

Топология
![image](https://github.com/bessboss123/.github.io/assets/147850014/69bffac5-bb1f-4377-b6ba-048b48489173)
<html>
<body>
<!--StartFragment--><h2 id="таблица-ip-адресов" class="toc-header" style="box-sizing: inherit; background-repeat: no-repeat; padding: 0px; margin: 1rem 0px 0px; position: relative; color: rgb(66, 66, 66); font-family: Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Таблица IP-адресов</h2><div class="table-container" style="box-sizing: inherit; background-repeat: no-repeat; padding: 0px; margin: 0px; width: 1870.16px; overflow-x: auto; color: rgb(66, 66, 66); font-family: Roboto, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
Устройство | IPv4 | IPv6 | Сеть
-- | -- | -- | --
ISP | 192.168.106.X (DHCP) | None | Internet
  | 172.16.10.1/30 | 2001:172:10::1/126 | ISP-HQ
  | 172.16.20.1/30 | 2001:172:20::1/126 | ISP-BR
  | 192.168.111.1/24 | 2001:111::1/120 | ISP-CLI
HQ-R | 172.16.10.2/30 | 2001:172:10::2/126 | ISP-HQ
  | 192.168.10.1/26 | 2001:192:10::1/122 | HQ-NET
  | 10.0.0.1/29 | 2001:10::1/125 | VPN
BR-R | 172.16.20.2/30 | 2001:172:20::2/126 | ISP-BR
  | 192.168.20.1/28 | 2001:192:20::1/123 | BR-NET
  | 10.0.0.2/29 | 2001:10::2/125 | VPN
HQ-SRV | 192.168.10.5/26 | 2001:192:10::5/122 | HQ-NET
BR-SRV | 192.168.20.5/28 | 2001:192:20::5/123 | BR-NET
CLI | 192.168.111.2/24 | 2001:111::1/120 | ISP-CLI
  | 10.0.0.3/29 | 2001:10::3/125 | VPN

</div><!--EndFragment-->
</body>
</html>