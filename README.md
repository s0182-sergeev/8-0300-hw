# Домашнее задание к занятию "Система мониторинга Zabbix. Часть 2" - Сергеев Александр


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в чате учебной группы и/или в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

ДЗ выполнил на трех ВМ Ubuntu 22.04, развернутых в Yandex Cloud через манифесты terraform и ansible.
На первой ВМ (имя zabbix, с публичным адресом 93.77.180.187) развернул сервер Zabbix.
На двух других ВМ (имена agent-a и agent-b, без публичного адреса IP) установил агенты Zabbix.

1. Выполняя ДЗ, сверялся с процессом, отражённым в записи лекции.
2. В веб-интерфейсе сервера Zabbix http://93.77.180.187/zabbix в разделе "Data collection/Templates"
создал мой шаблон "Test Template":

![Cкриншот 2](screenshot/screen01.png)

![Cкриншот 2](screenshot/screen02.png)

3. Создал Item для сбора информации об загрузке CPU в процентах (key system.cpu.util[,user]):

![Cкриншот 3](screenshot/screen03.png)

4. Создал Item для сбора инфо об загрузке RAM в процентах (key vm.memory.size[pused]):

![Cкриншот 4](screenshot/screen04.png)

---

### Задание 2

1. Выполняя ДЗ, сверялся с процессом, отражённым в записи лекции.
2. Раскомментировал описание ВМ agent-a и agent-b в файл agents.tf и строки в файле inventory.tf. Создал эти ВМ:
```
terraform validate && terraform apply
```
Подготовил файл install_zabbix_agent.yml для установки агента Zabbix на ВМ agent-a и agent-b: указал адрес сервера
Zabbix 10.0.1.24 во внутренней сети и адрес репозитория Zabbix
https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu22.04_all.deb.
В терминале своей ОС проверил доступ и выполнил плейбук:
```
ansible agents -m ping
ansible-playbook install_zabbix_agent.yml
```
3. Проверил корректность настройки файла конфигурации агента Zabbix на ВМ agent-a и состояние службы агента:
```
sudo nano /etc/zabbix/zabbix_agentd.conf
sudo systemctl status zabbix-agent
```
4. В веб-интерфейсе сервера Zabbix вручную добавил агентов Zabbix в разделе "Monitoring/Hosts".
5. Прикрепил хосты агентов Zabbix к шаблону "Linux by Zabbix Agent":

![Cкриншот 5](screenshot/screen05.png)

![Cкриншот 6](screenshot/screen06.png)

![Cкриншот 7](screenshot/screen07.png)

6. Проверил, что в разделе "Monitoring/Latest Data" начали появляться данные с добавленных агентов:

![Cкриншот 8](screenshot/screen08.png)

---

### Задание 3

1. Выполняя ДЗ, сверялся с процессом, отражённым в записи лекции.
2. В разделе "Data collection/Templates" в настройках каждого хоста прикрепил его к своему шаблон "Test Template".
3. Шаблон "Linux by Zabbix Agent" не удается привязать, потому что Item "system.cpu.util[,user]" из моего шаблона
дублирует Item в шаблоне "Linux by Zabbix Agent":

![Cкриншот 9](screenshot/screen09.png)

![Cкриншот 10](screenshot/screen10.png)

![Cкриншот 11](screenshot/screen11.png)

![Cкриншот 12](screenshot/screen12.png)

![Cкриншот 13](screenshot/screen13.png)

4. Проверил в разделе "Monitoring/Latest Data", что начали поступать данные Item из моего шаблона:

![Cкриншот 14](screenshot/screen14.png)

---

### Задание 4

1. Выполняя ДЗ, сверялся с процессом, отражённым в записи лекции.
2. В разделе Dashboards создал новый дашборд:

![Cкриншот 16](screenshot/screen16.png)

3. Разместил на новом дашборде несколько графиков:

![Cкриншот 15](screenshot/screen15.png)
