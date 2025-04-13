Для начала нужно скачать утилиту frr apt install frr

Следующим шагом необходимо произвести изменения конфигурационных файлов
nano /etc/frr/daemons и изменить параметры на YES для протокола OSPF :

![25](https://github.com/user-attachments/assets/cad7eee0-3494-417f-8c60-d1bbb88af631)

После сохранения конфига, следующим шагом необходимо, перезапустить frr.service командой systemctl restart frr
Далее, после перезагрузки, посредством команды vtysh перейти в режим конфигурирования (Настройки идентичны Cisco IOS).

![26](https://github.com/user-attachments/assets/dc4c2119-4c04-404d-964a-39cf6a5eb9db)

HQ-RTR

![27](https://github.com/user-attachments/assets/72b50569-1173-4b15-8360-dd1dbe968030)

BR-RTR

Выходим из frr командой exit и перезапускаем службу systemctl restart frr

Проверяем настройку:

![28](https://github.com/user-attachments/assets/f39a11e1-1885-4730-9466-d96be315c967)

