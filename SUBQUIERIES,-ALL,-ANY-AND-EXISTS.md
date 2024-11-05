CREATE TABLE home (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    city VARCHAR(50)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    home_id INT,
    amount DECIMAL(10, 2),
    FOREIGN KEY (home_id) REFERENCES home(id)
);

INSERT INTO home (id, name, city) 
VALUES 
(1, 'guru', 'Canada'), 
(2, 'ram', 'Chennai'), 
(3, 'raj', 'USA');

INSERT INTO orders (order_id, home_id, amount) 
VALUES 
(1, 1, 500), 
(2, 1, 1500), 
(3, 2, 200), 
(4, 3, 800);

SELECT * FROM home;

SELECT * FROM orders;
<img width="182" alt="23" src="https://github.com/user-attachments/assets/451b2e4e-472a-4c5e-ad6c-5a831a3ca835">


ALL
SELECT * 
FROM orders 
WHERE amount > ALL (SELECT amount FROM orders WHERE amount IS NOT NULL);
<img width="545" alt="24" src="https://github.com/user-attachments/assets/54d755ed-243e-4363-be09-e5fe9bc86d6c">


ANY
SELECT * 
FROM orders 
WHERE amount > ANY (SELECT amount FROM orders);
<img width="536" alt="25" src="https://github.com/user-attachments/assets/4c866649-f96f-4025-a0bb-641a8455cb15">




EXISTS
SELECT * 
FROM home h
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.home_id = h.id
);
<img width="544" alt="26" src="https://github.com/user-attachments/assets/69c3f856-9b4a-46de-b8ae-e20353d0724d">

