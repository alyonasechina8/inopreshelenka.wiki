Установка apt install bind9 -y

В nano /etc/bind/named.conf.default-zones удаляем или комментируем имеющиеся зоны и добавляем свои. Редактируем файл nano /etc/bind/named.conf.options :

![32](https://github.com/user-attachments/assets/d8e292d9-e22a-4244-91eb-a321db08aed0)

![33](https://github.com/user-attachments/assets/332b263e-3fbd-4cf3-a876-f48a6834b9b0)

Настроим зоны, копируем шаблоны для зон из существующего файла

![34](https://github.com/user-attachments/assets/20cd3c71-13a3-4c0a-8136-64f0d22a99dc)

Редактируем конфиги в nano /etc/bind/au-team.irpo, /etc/bind/au-team.irpo_obr, /etc/bind/au-team.irpo_hqobr :

![35](https://github.com/user-attachments/assets/b83cb479-9a03-4507-8cf9-64407387eb09)

![37](https://github.com/user-attachments/assets/7c6520a0-5d5e-4fa1-b64e-e395e3c1e76c)

![36](https://github.com/user-attachments/assets/d2ef136f-526c-4a51-9ea7-607822329565)

После настройки прописываем команду systemctl restart bind9
Проверяем настройку :

![38](https://github.com/user-attachments/assets/0569e291-2fb3-46e9-a049-cbe1b273c934)

В /etc/resolv.conf меняем dns сервер и перезапускаем systemctl restart networking

![39](https://github.com/user-attachments/assets/128ecba4-9e20-42e6-9941-e59a1b0f331e)

Проверяем хосты:

![40](https://github.com/user-attachments/assets/e334a183-ffa0-4227-bd95-f4d8189da4fa)
