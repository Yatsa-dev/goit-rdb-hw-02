# Neoversity. RDB. Homework 2

## Опис домашнього завдання

1. Переведіть початкову таблицю в першу нормальну форму.
2. Переведіть нові таблиці в другу нормальну форму.
3. Переведіть нові таблиці в третю нормальну форму.
4. Розробіть ER-діаграму отриманих таблиць.
5. Використовуючи ER-діаграму, створіть таблиці в базі даних. Оформіть ці таблиці без конкретних значень, тільки з урахуванням колонок та їхніх зв'язків, вручну або автоматично.

Початкова табиця

![Base table](data/p0_base_table.png)

## Рішення

1. 1НФ

   ![1NF](data/p1_1_form.png)

2. 2НФ

   ![2NF](data/p2_2_form.png)

3. 3НФ

   ![3NF](data/p3_3_form.png)

4. ER-діаграма

   ![ER diagram](data/p4_er_diagram.png)

5. Структура таблиць

   SQL скрипт таблиць [Scheme tables](data/tables.sql)

   ![Scheme customers](data/p5_customers.png)
   ![Scheme items](data/p6_items.png)
   ![Scheme orders](data/p7_orders.png)
   ![Scheme order_details](data/p8_order_details.png)
