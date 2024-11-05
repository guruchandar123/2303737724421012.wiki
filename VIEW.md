CREATE TABLE product (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10, 2),
    stock_quantity INT
);

INSERT INTO product (product_id, product_name, category, price, stock_quantity) 
VALUES 
    (1, 'Laptop', 'Electronics', 899.99, 50),
    (2, 'Smartphone', 'Electronics', 499.99, 100),
    (3, 'T-shirt', 'Clothing', 19.99, 200),
    (4, 'Washing Machine', 'Appliances', 350.00, 30),
    (5, 'Headphones', 'Electronics', 79.99, 150);

SELECT * FROM product;
<img width="542" alt="27" src="https://github.com/user-attachments/assets/874f6a17-9608-496b-90ed-4fbd2f273e8a">



VIEW
SELECT * FROM first_three_products;
<img width="542" alt="28" src="https://github.com/user-attachments/assets/8c50d7c8-b1a1-40fa-bfd2-2f7d443c9e74">
