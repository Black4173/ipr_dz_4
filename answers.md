ФИО: Черняев Кирилл Вадимович

Ожидаемая оценка: 6 баллов

Terraform-бонусы: 0

## 4 балла

Зарегистрировался в Yandex Cloud и получил грант

![console](./yandex%20console.png)

## 6 баллов

Создал сеть ipr-network и в ней подсеть int\_subnetwork

![network](./network.png)

![subnetwork](./subnetwork.png)

Создал виртуальную машину ipr-virtual-machine и подключил её к подсети

![vm](./vm.png)

![vm settings](./vm%20settings.png)

Диапазон подсети: 10.0.0.0/24

Внутренний IP: 10.0.0.4

Публичный IP: 153.51.169.22

Подключился по SSH и выполнил команды:

```
PS> ssh chirkir@153.51.169.22

chirkir@ipr-virtual-machine:\~$ hostname

ipr-virtual-machine

chirkir@ipr-virtual-machine:\~$ ip -brief address

lo               UNKNOWN        127.0.0.1/8 ::1/128

eth0             UP             10.0.0.4/24 metric 100 fe80::d20d:1cff:fe46:9427/64

```
