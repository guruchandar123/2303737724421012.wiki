CREATE TABLE SalesData (
    sale_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

INSERT INTO SalesData (sale_id, product_name, sale_amount, sale_date) 
VALUES 
(1, 'Laptop', 1500.00, '2024-10-10'),
(2, 'Laptop', 1400.00, '2024-10-12'),
(3, 'Phone', 800.00, '2024-10-13'),
(4, 'Phone', 750.00, '2024-10-15'),
(5, 'Tablet', 300.00, '2024-10-15');


<img width="556" alt="16" src="https://github.com/user-attachments/assets/17be8ef6-f046-4e7d-b667-b076c0f6264f">



GROUP BY

SELECT product_name, COUNT(*) AS total_sales 
FROM SalesData 
GROUP BY product_name;


<img width="536" alt="17" src="https://github.com/user-attachments/assets/30d54884-51b9-418f-abd7-27428a05bb17">


HAVING


SELECT product_name, SUM(sale_amount) AS total_amount
FROM SalesData
GROUP BY product_name
HAVING SUM(sale_amount) > 1000;


<img width="558" alt="18" src="https://github.com/user-attachments/assets/e034b278-910a-42e4-978c-7ac9fbf634be">

