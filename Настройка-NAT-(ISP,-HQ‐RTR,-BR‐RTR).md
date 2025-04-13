Прописываем в nano /etc/nftables.conf правило для nat и указываем интерфейс в сторону Интернета

![11](https://github.com/user-attachments/assets/759ad7b1-5d86-4ff8-a0e0-eec22f42092a)

systemctl enable nftables - добавление службы в автозапуск
systemctl start nftables - включение службы

![12](https://github.com/user-attachments/assets/1f30436c-2f1e-4524-8ed1-1e5fc8904a60)

В /etc/sysctl.conf нужно расскомментить строку:

![13](https://github.com/user-attachments/assets/1c650d05-a36f-4cf9-aef0-2810b52fbefc)

выполнить команду sysctl -p для проверки:

![14](https://github.com/user-attachments/assets/9ac98fe0-c47a-4be8-a899-a99afb40b32f)

Итогом должен быть успешный пинг между роутерами:

![15](https://github.com/user-attachments/assets/9d738438-4e85-46fb-aae2-6765a862d07e)

