# Grishin_rsync_hw

Задание 1

    Составьте команду rsync, которая позволяет создавать зеркальную копию домашней директории пользователя в директорию /tmp/backup
    Необходимо исключить из синхронизации все директории, начинающиеся с точки (скрытые)
    Необходимо сделать так, чтобы rsync подсчитывал хэш-суммы для всех файлов, даже если их время модификации и размер идентичны в источнике и приемнике.
    На проверку направить скриншот с командой и результатом ее выполнения

<img width="974" height="36" alt="изображение" src="https://github.com/user-attachments/assets/5ae55e18-26d8-4720-b9df-b2a199d6cb35" />

<img width="974" height="467" alt="изображение" src="https://github.com/user-attachments/assets/946d7f79-5d36-48b6-a869-7a331ccfb114" />

<img width="441" height="75" alt="изображение" src="https://github.com/user-attachments/assets/e62b2c23-ce9f-4d75-8da7-e6522253ca6f" />


Задание 2

    Написать скрипт и настроить задачу на регулярное резервное копирование домашней директории пользователя с помощью rsync и cron.
    Резервная копия должна быть полностью зеркальной
    Резервная копия должна создаваться раз в день, в системном логе должна появляться запись об успешном или неуспешном выполнении операции
    Резервная копия размещается локально, в директории /tmp/backup
    На проверку направить файл crontab и скриншот с результатом работы утилиты.

```

# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').
# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command
0 2 * * * /usr/local/bin/backup_home.sh

```

```

#!/bin/bash

SOURCE="$HOME/"
DEST="/tmp/backup"
LOG_TAG="backup_home"

mkdir -p "$DEST"

rsync -av --delete --checksum --exclude='.*/' --no-perms --chmod=ugo=rwX "$SOURCE" "$DEST" > /tmp/backup_rsync.log 2>&1
RSYNC_EXIT=$?

if [ $RSYNC_EXIT -eq 0 ]; then
    logger -t "$LOG_TAG" "Резервное копирование домашней директории успешно завершено"
else
    logger -t "$LOG_TAG" "Ошибка при резервном копировании (код $RSYNC_EXIT), детали в /tmp/backup_rsync.log"
fi

exit $RSYNC_EXIT

```

<img width="974" height="712" alt="изображение" src="https://github.com/user-attachments/assets/480a4689-49c0-4200-87e0-32f8a2d0ffa9" />

<img width="974" height="632" alt="изображение" src="https://github.com/user-attachments/assets/90f96dd1-8d8d-4bb5-b477-711d036ef81f" />


