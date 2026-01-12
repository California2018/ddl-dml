# Домашнее задание к занятию "`DDL/DML`" - `Захаров Роман `



### Задание 1. Развертывание MySQL и восстановление БД Sakila

**Цель:** Развернуть инстанс MySQL 8.0, создать пользователя, настроить права и восстановить учебную базу данных из дампа.

**1. Создание пользователя и настройка прав**

В контейнере Docker был поднят инстанс MySQL. Выполнены SQL-запросы для создания пользователя `sys_temp`, выдачи полных прав и изменения метода аутентификации на `mysql_native_password` для совместимости.

**SQL-скрипт:**
```sql
CREATE USER 'sys_temp'@'%' IDENTIFIED BY 'password';

-- 1.3. Список пользователей
SELECT user, host FROM mysql.user;

-- 1.4. Выдача прав
GRANT ALL PRIVILEGES ON *.* TO 'sys_temp'@'%' WITH GRANT OPTION;

SHOW GRANTS FOR 'sys_temp'@'%';

-- 1.6. Смена типа аутентификации
ALTER USER 'sys_temp'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
FLUSH PRIVILEGES;
```
![](/img/1.png)
![](/img/2.png)
![](/img/3.png)


### Задание 2. Таблица первичных ключей

**Цель:** Составить список всех таблиц базы данных `sakila` и соответствующих им первичных ключей.

Для получения точных данных был выполнен запрос к системной схеме `information_schema`, содержащей метаданные о структуре базы данных.

**SQL-запрос:**
```sql
SELECT 
    TABLE_NAME as "Название таблицы", 
    COLUMN_NAME as "Название первичного ключа"
FROM 
    information_schema.COLUMNS
WHERE 
    TABLE_SCHEMA = 'sakila' 
    AND COLUMN_KEY = 'PRI'
ORDER BY 
    TABLE_NAME;

```

![](/img/4.png)
![](/img/5.png)




### Задание 3*. Ограничение прав доступа

**Цель:** Запретить пользователю `sys_temp` вносить изменения (INSERT, UPDATE, DELETE) в базу данных `sakila`, оставив только права на просмотр данных.

**Выполнение:**
Поскольку ранее пользователю были выданы глобальные права суперпользователя, изменение прав производилось в два этапа: полный отзыв всех привилегий (`REVOKE ALL`) и последующая выдача только права на чтение (`SELECT`) для конкретной базы.

**SQL-скрипт:**
```sql


REVOKE ALL PRIVILEGES, GRANT OPTION FROM 'sys_temp'@'%';

GRANT SELECT ON sakila.* TO 'sys_temp'@'%';

FLUSH PRIVILEGES;

-- 3.2. Проверяем итоговый список прав
SHOW GRANTS FOR 'sys_temp'@'%';
```

![](/img/6.png)


