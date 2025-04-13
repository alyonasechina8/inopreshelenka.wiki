В etc/modules добавить там строку ip_gre:

![21](https://github.com/user-attachments/assets/c367141f-ec06-415d-a0fe-162460657dda)

Вся последующая настройка проводится в файле /etc/network/interfaces

![22](https://github.com/user-attachments/assets/d0195e4e-d3a7-417b-9a71-3a81725a717b)

HQ-RTR

![23](https://github.com/user-attachments/assets/d19fdebc-99f6-4e49-9098-5de6065cd711)

BR-RTR

Ping 10.10.0.1 и ping 10.10.0.2 для проверки работоспособности туннеля с обеих сторон:

![24](https://github.com/user-attachments/assets/f9e0f09a-d502-4197-946b-9c41e3fe5d3d)
