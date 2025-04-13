Устанавливаем DHCP сервер через команду apt install isc-dhcp-server -y
(Будет много красных строк, не пугаемся, это служба пыталась запуститься, но без правильной настройки конфига она не запустится.)

В nano/etc/default/isc-dhcp-server и в строчке INTERFACESv4= прописываем интерфейс, КОТОРЫЙ ИДЕТ В СТОРОНУ HQ-CLI!!

![29](https://github.com/user-attachments/assets/a1fbc6ff-0e93-4bdf-92a0-0524cc32d8dd)

Далее, переходим в nano /etc/dhcp/dhcpd.conf, комментируем все белые строки и прописываем следующее :

![30](https://github.com/user-attachments/assets/cea5c348-eee5-49d8-8b30-bc3ad8fa3de7)

Перезагружаем службу systemctl restart isc-dhcp-server и проверяем статус, в случае если не было ошибки о неудачном запуске DHCP, systemctl status isc-dhcp-server. Видим зеленую строку active (running), служба запущена.

Проверим выдачу ip-адреса на HQ-CLI. Перейдем в терминал, заходим на root su root, пишем systemctl restart networking и проверяем ip-адрес с помощью команды
ip -br a :

![31](https://github.com/user-attachments/assets/d1c5aeae-ba9f-4b4d-b466-646aa3653efb)
