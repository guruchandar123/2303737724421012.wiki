CREATE TABLE product (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(50),
    price DECIMAL(10, 2)
);

INSERT INTO product (product_id, product_name, price) 
VALUES 
    (1, 'Laptop', 750.00),
    (2, 'Smartphone', 500.00),
    (3, 'Tablet', 300.00),
    (4, 'Monitor', 200.00);

SELECT * FROM product;
<img width="236" alt="2" src="https://github.com/user-attachments/assets/f2c94c62-35d0-45e5-851a-1393999880ab">
