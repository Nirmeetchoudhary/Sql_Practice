## 1️⃣ Show First 1000 Records

📊 Cap India Sales Analysis – SQL Project
🗂 Database Used

Microsoft SQL Server (SSMS)

🧾 Table Name
Cap_india.dbo.capes_india
📌 Dataset Columns

order_id

order_date

customer_name

device_model

skin_texture

quantity

unit_price

discount_pct

total_price

city

```sql
SELECT TOP 1000 *
FROM Cap_india.dbo.capes_india;
```

<img width="1918" height="918" alt="image" src="https://github.com/user-attachments/assets/19c35957-7d01-4b26-89a4-cae10e31b864" />


## 2️⃣ Find Total Revenue
```sql
SELECT SUM(total_price) AS Total_Revenue
FROM Cap_india.dbo.capes_india;
```
<img width="1266" height="533" alt="image" src="https://github.com/user-attachments/assets/b13c9780-43f8-46a5-bc5d-3b2eef834cf1" />

## 3️⃣ Total Number of Orders
```sql
SELECT COUNT(order_id) AS Total_Orders
FROM Cap_india.dbo.capes_india;
```
<img width="1035" height="518" alt="image" src="https://github.com/user-attachments/assets/c2cf31ef-dca0-4a37-b2b6-909df1deafd4" />


## 4️⃣ Highest Order Value
```sql 
SELECT MAX(total_price) AS Highest_Order
FROM Cap_india.dbo.capes_india;
```
<img width="737" height="486" alt="image" src="https://github.com/user-attachments/assets/943d08fb-4545-4f25-910b-ec18b411f742" />


## 5️⃣ Lowest Order Value
```sql
SELECT order_id, total_price
FROM Cap_india.dbo.capes_india
WHERE total_price = (
    SELECT MIN(total_price)
    FROM Cap_india.dbo.capes_india
);
```
<img width="931" height="567" alt="image" src="https://github.com/user-attachments/assets/0a824995-c648-49c4-8512-c8311d32037f" />


## 6️⃣ Revenue by City
```sql
SELECT 
    city,
    SUM(total_price) AS Revenue
FROM Cap_india.dbo.capes_india
GROUP BY city
ORDER BY Revenue DESC;
```
<img width="1082" height="857" alt="image" src="https://github.com/user-attachments/assets/84434885-cf97-456e-8afd-c31b23ddaa01" />


## 7️⃣ Orders Placed in 2025
```sql
SELECT *
FROM Cap_india.dbo.capes_india
WHERE order_date >= '2025-01-01'
  AND order_date < '2026-01-01';
```
<img width="1392" height="890" alt="image" src="https://github.com/user-attachments/assets/697540be-6057-4bfe-a65e-5a2fbcab5437" />


## 8️⃣ Top 5 Most Expensive Orders
```sql
SELECT TOP 5 *
FROM Cap_india.dbo.capes_india
ORDER BY total_price DESC;
```
<img width="1441" height="643" alt="image" src="https://github.com/user-attachments/assets/5619f6f4-8f4c-4674-93cd-e7a42b9f6f74" />


## 9️⃣ Customer Names Starting With 'A'
```sql
SELECT customer_name
FROM Cap_india.dbo.capes_india
WHERE customer_name LIKE 'A%';
```
<img width="1367" height="873" alt="image" src="https://github.com/user-attachments/assets/12e0814d-19e2-49f3-bf05-a4b7ddef3aac" />


## 🔟 Create Discount Amount Column
```sql
SELECT 
    unit_price,
    discount_pct,
    unit_price * (discount_pct / 100.0) AS discount_amount
FROM Cap_india.dbo.capes_india;
```
<img width="1033" height="876" alt="image" src="https://github.com/user-attachments/assets/c13fe033-3549-4a9c-86f9-ecce8929f9ac" />


## 1️⃣1️⃣ Categorize Orders (CASE Statement)
```sql
SELECT 
    total_price,
    CASE 
        WHEN total_price > 1000 THEN 'High Value'
        WHEN total_price > 500 THEN 'Medium Value'
        ELSE 'Low Value'
    END AS Order_Category
FROM Cap_india.dbo.capes_india;
```
<img width="1169" height="849" alt="image" src="https://github.com/user-attachments/assets/a5b543c5-2ae1-40e5-8859-81680b6fc9e8" />


## 1️⃣2️⃣ Most Sold Device
```sql
SELECT 
    device_model,
    SUM(quantity) AS Total_Quantity_Sold
FROM Cap_india.dbo.capes_india
GROUP BY device_model
ORDER BY Total_Quantity_Sold DESC;
```
<img width="996" height="507" alt="image" src="https://github.com/user-attachments/assets/2060ddd7-9b7f-4fbc-9800-831beaf06237" />


## 1️⃣3️⃣ Average Order Value
```sql
SELECT AVG(total_price) AS Average_Order_Value
FROM Cap_india.dbo.capes_india;
```
<img width="1020" height="414" alt="image" src="https://github.com/user-attachments/assets/c07d0246-dc85-420f-b08c-eeead92989e1" />


## 1️⃣4️⃣ Check NULL Values in City
```sql
SELECT *
FROM Cap_india.dbo.capes_india
WHERE city IS NULL;
```
<img width="1271" height="443" alt="image" src="https://github.com/user-attachments/assets/a8027e1a-8502-46ae-9f12-fbe02b8cea73" />


## 1️⃣5️⃣ Running Revenue (Window Function – Advanced)
```sql
SELECT 
    order_date,
    total_price,
    SUM(total_price) OVER (ORDER BY order_date) AS Running_Revenue
FROM Cap_india.dbo.capes_india;
```
<img width="1297" height="903" alt="image" src="https://github.com/user-attachments/assets/92cff39c-1d8a-49ae-acc3-f2a762c310a4" />




