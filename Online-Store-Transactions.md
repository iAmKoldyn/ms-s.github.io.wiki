### Шаг 1: Запуск Docker контейнера

1. **Перейдите в директорию проекта:** 
   Откройте терминал и перейдите в директорию `transactions`, содержащую ваш файл `docker-compose.yml`.

2. **Запустите контейнер PostgreSQL:** 
   Выполните следующую команду для запуска вашего контейнера PostgreSQL:

   ```bash
   docker-compose up -d
   ```

   Эта команда запустит сервер PostgreSQL.

### Шаг 2: Подключение к базе данных PostgreSQL

1. **Найдите имя или ID контейнера:**
   После того как контейнер будет запущен и работает, найдите его имя или ID, используя:

   ```bash
   docker ps
   ```

2. **Подключитесь к базе данных PostgreSQL:**
   Используйте команду `docker exec` для подключения к работающему контейнеру:

   ```bash
   docker exec -it [container_name_or_id] psql -U user mydb
   ```

   Замените `[container_name_or_id]` на фактическое имя или ID вашего контейнера PostgreSQL.

### Шаг 3: Выполнение SQL-транзакций для каждого сценария

1. **Сценарий 1 - Размещение заказа:**
   В командной строке `psql` выполните следующую SQL-транзакцию. Не забудьте заменить плейсхолдеры вроде `1`, `1`, `2`, `20.00` на актуальные значения.

   ```sql
   DO $$
   DECLARE
       new_order_id INT;
   BEGIN
       INSERT INTO Orders (CustomerID, OrderDate, TotalAmount)
       VALUES (1, CURRENT_TIMESTAMP, 0) RETURNING OrderID INTO new_order_id;
       INSERT INTO OrderItems (OrderID, ProductID, Quantity, Subtotal)
       VALUES (new_order_id, 1, 2, 20.00);
       UPDATE Orders
       SET TotalAmount = (SELECT SUM(Subtotal) FROM OrderItems WHERE OrderID = new_order_id)
       WHERE OrderID = new_order_id;
   END $$;
   ```

2. **Сценарий 2 - Обновление электронной почты клиента:**
   Выполните эту транзакцию для обновления адреса электронной почты клиента:

   ```sql
   DO $$
   BEGIN
       UPDATE Customers
       SET Email = 'newemail@example.com'
       WHERE CustomerID = 1;
   END $$;
   ```

3. **Сценарий 3 - Добавление нового продукта:**
   Выполните эту транзакцию для добавления нового продукта:

   ```sql
   DO $$
   BEGIN
       INSERT INTO Products (ProductName, Price)
       VALUES ('New Product', 29.99);
   END $$;
   ```

### Шаг 4: Проверка транзакций

После выполнения каждой транзакции проверьте результаты:

- **Для сценария 1:**

  ```sql
  SELECT * FROM Orders;
  SELECT * FROM OrderItems;
  ```

- **Для сценария 2:**

  ```sql
  SELECT * FROM Customers WHERE CustomerID = 1;
  ```

- **Для сценария 3:**

  ```sql
  SELECT * FROM Products WHERE ProductName = 'New Product';
  ```

Чтобы выйти из сессии `psql`, введите:

```sql
\q
```