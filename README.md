# Домашнее задание к занятию «SQL. Часть 2» - Кищенко Сергей FOPS-41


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

# Домашнее задание к занятию «SQL. Часть 2»

Выполнено с использованием DBeaver

## Задание 1. 

Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:

фамилия и имя сотрудника из этого магазина;  
город нахождения магазина;  
количество пользователей, закреплённых в этом магазине.   
  
## Решение 1

SELECT  
    CONCAT(s.last_name, ' ', s.first_name) AS manager_full_name,  
    c.city AS store_city,  
    COUNT(cu.customer_id) AS customers_cnt  
FROM store st  
JOIN staff s          ON s.staff_id = st.manager_staff_id  
JOIN address a        ON a.address_id = st.address_id  
JOIN city c           ON c.city_id = a.city_id  
JOIN customer cu      ON cu.store_id = st.store_id  
GROUP BY st.store_id, s.last_name, s.first_name, c.city  
HAVING COUNT(cu.customer_id) > 300;

![Задание 1](https://github.com/SKISHCHENKO/12-04-HW/blob/main/img/task1_1.png)
  

## Задание 2. 

Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.  

## Решение 2

SELECT COUNT(*) AS films_cnt  
FROM film  
WHERE length > (SELECT AVG(length) FROM film);  

![Задание 2](https://github.com/SKISHCHENKO/12-04-HW/blob/main/img/task2_1.png)


## Задание 3. 

Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.  

## Решение 3  

WITH monthly_payments AS (  
    SELECT  
        DATE_FORMAT(payment_date, '%Y-%m') AS ym,  
        SUM(amount) AS total_amount  
    FROM payment  
    GROUP BY DATE_FORMAT(payment_date, '%Y-%m')  
),  
best_month AS (  
    SELECT ym, total_amount  
    FROM monthly_payments  
    ORDER BY total_amount DESC  
    LIMIT 1  
)  
SELECT  
    bm.ym AS month,  
    bm.total_amount,  
    (  
        SELECT COUNT(*)  
        FROM rental r  
        WHERE DATE_FORMAT(r.rental_date, '%Y-%m') = bm.ym  
    ) AS rentals_cnt  
FROM best_month bm;  

![Задание 3](https://github.com/SKISHCHENKO/12-04-HW/blob/main/img/task3_1.png)

## Задание 4. 

Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку «Премия». Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе должно быть значение «Нет».    

## Решение 4

SELECT  
    p.staff_id,  
    CONCAT(s.last_name, ' ', s.first_name) AS seller_full_name,  
    COUNT(*) AS sales_cnt,  
    CASE  
        WHEN COUNT(*) > 8000 THEN 'Да'  
        ELSE 'Нет'  
    END AS premium  
FROM payment p  
JOIN staff s ON s.staff_id = p.staff_id  
GROUP BY p.staff_id, s.last_name, s.first_name;   

![Задание 4](https://github.com/SKISHCHENKO/12-04-HW/blob/main/img/task4_1.png)


## Задание 5*  

Найдите фильмы, которые ни разу не брали в аренду.  

## Решение 5

SELECT  
    f.film_id,  
    f.title  
FROM film f  
LEFT JOIN inventory i ON i.film_id = f.film_id  
LEFT JOIN rental r    ON r.inventory_id = i.inventory_id  
WHERE r.rental_id IS NULL  
GROUP BY f.film_id, f.title  
ORDER BY f.title;  
 
![Задание 5](https://github.com/SKISHCHENKO/12-04-HW/blob/main/img/task5_1.png)
