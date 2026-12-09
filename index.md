# Сквозной указатель протоколов


## A–Z

| Протокол | Файл | Уровень | Транспорт | Порты | Кратко |
|----------|------|---------|-----------|-------|--------|
| **BGP** | [Core](Core-Protocols.md#bgp) | L7 поверх L4 → L3 | TCP | 179 | Маршрутизация между автономными системами |
| **Captive Portal** | [Application](Application-Protocols.md#captive-portal) | L7 | TCP | 80 / 443 | Принудительная авторизация в публичных сетях |
| **DHCP** | [Application](Application-Protocols.md#dhcp) | L7 | UDP | 67 / 68 | Автоматическая выдача IP-адресов (DORA) |
| **DNS** | [Application](Application-Protocols.md#dns) | L7 | UDP (TCP) | 53 | Преобразование доменных имён в IP |
| **DNS over HTTPS** | [Security](Security-Protocols.md#dns-over-https) | L7 | TCP / QUIC | 443 | Шифрование DNS внутри HTTPS |
| **DNSSEC** | [Security](Security-Protocols.md#dnssec) | L7 | UDP / TCP | 53 | Криптоподпись DNS-записей |
| **Ethernet** | [Core](Core-Protocols.md#ethernet) | L2 | Физическая среда | — (MAC) | Передача кадров в проводной LAN |
| **FTP** | [Application](Application-Protocols.md#ftp) | L7 | TCP | 21 | Передача файлов |
| **HTTP** | [Application](Application-Protocols.md#http) | L7 | TCP | 80 / 443 | Передача гипертекста в Web |
| **HTTP Proxy** | [Application](Application-Protocols.md#http-proxy) | L7 | TCP | 3128 / 8080 | Прямой прокси для HTTP |
| **HTTPS** | [Security](Security-Protocols.md#https) | L7 | TCP / QUIC | 443 | HTTP поверх TLS |
| **ICMP** | [Core](Core-Protocols.md#icmp) | L3 | IP (протокол № 1) | — | Диагностика (`ping`, `traceroute`) |
| **IGMP** | [Core](Core-Protocols.md#igmp) | L3 | IP (протокол № 2) | — | Управление мультикаст-группами |
| **IMAP** | [Application](Application-Protocols.md#imap) | L7 | TCP | 143 / 993 | Доступ к почте с синхронизацией |
| **IP** | [Core](Core-Protocols.md#ip) | L3 | Канальный уровень | — (протоколы 6/17) | Логическая адресация и маршрутизация (IPv4) |
| **IPsec** | [Security](Security-Protocols.md#ipsec) | L3 | IP / UDP | 500 / 4500 (ESP/AH) | Шифрование IP-пакетов для VPN |
| **IPv6** | [Core](Core-Protocols.md#ipv6) | L3 | Канальный уровень | — (`Next Header`) | 128-битная адресация, SLAAC, NDP |
| **Modbus** | [Application](Application-Protocols.md#modbus) | L7 | TCP | 502 | Обмен с промышленным оборудованием |
| **NTP** | [Application](Application-Protocols.md#ntp) | L7 | UDP | 123 | Синхронизация времени |
| **POP3** | [Application](Application-Protocols.md#pop3) | L7 | TCP | 110 / 995 | Получение почты со скачиванием |
| **PPPoE** | [Core](Core-Protocols.md#pppoe) | L2 | Ethernet | — (`Session ID`) | Инкапсуляция PPP поверх Ethernet |
| **QUIC** | [Core](Core-Protocols.md#quic) | L4 | UDP | 443 | Быстрый мультиплексированный транспорт (HTTP/3) |
| **RADIUS** | [Security](Security-Protocols.md#radius) | L7 | UDP | 1812 / 1813 | Централизованная AAA-аутентификация |
| **Reverse Proxy** | [Application](Application-Protocols.md#reverse-proxy) | L7 | TCP | 80 / 443 | Балансировка и TLS-терминация |
| **RTMP** | [Application](Application-Protocols.md#rtmp) | L7 | TCP | 1935 | Доставка потокового медиа |
| **RTSP** | [Application](Application-Protocols.md#rtsp) | L7 | TCP (UDP) | 554 | Управление потоковым медиа (IP-камеры) |
| **SIP** | [Application](Application-Protocols.md#sip) | L7 | UDP / TCP | 5060 / 5061 | Установка мультимедийных сессий (VoIP) |
| **SMB** | [Application](Application-Protocols.md#smb) | L7 | TCP | 445 / 137–139 | Доступ к файлам и принтерам в LAN |
| **SMTP** | [Application](Application-Protocols.md#smtp) | L7 | TCP | 25 / 587 / 465 | Отправка электронной почты |
| **SOCKS5** | [Application](Application-Protocols.md#socks5) | L5 | TCP (UDP associate) | 1080 | Универсальный прокси для TCP/UDP |
| **SSH** | [Security](Security-Protocols.md#ssh) | L7 | TCP | 22 | Защищённое удалённое управление |
| **TCP** | [Core](Core-Protocols.md#tcp) | L4 | IP | 0–65535 | Гарантированная упорядоченная доставка |
| **TLS/SSL** | [Security](Security-Protocols.md#tlsssl) | L5–L6 | TCP (DTLS — UDP) | зависит от L7 | Шифрование, целостность, аутентификация |
| **UDP** | [Core](Core-Protocols.md#udp) | L4 | IP | 0–65535 | Быстрая доставка дейтаграмм без гарантий |
| **WebRTC** | [Application](Application-Protocols.md#webrtc) | L7 | UDP (медиа), TCP (сигналинг) | динамический | P2P аудио/видео/данные в реальном времени |
| **WebSocket** | [Application](Application-Protocols.md#websocket) | L7 | TCP | 80 / 443 | Постоянное двустороннее соединение |
| **Wi-Fi** | [Core](Core-Protocols.md#wi-fi) | L2 / L1 | Радио (2.4/5/6 ГГц) | — (MAC, SSID) | Беспроводная передача в LAN |
| **WireGuard** | [Security](Security-Protocols.md#wireguard) | L3 | UDP | 51820 | Современный высокопроизводительный VPN |
| **WPA3** | [Security](Security-Protocols.md#wpa3) | L2 | Wi-Fi (802.11) | — | Защита Wi-Fi-сетей (SAE, PMF) |


