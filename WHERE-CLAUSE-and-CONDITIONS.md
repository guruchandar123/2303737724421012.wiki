CREATE TABLE emp (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    jobdesp VARCHAR(100),
    salary DECIMAL(10, 2)
);

INSERT INTO emp (id, name, jobdesp, salary) 
VALUES 
    (1, 'guru', 'Software Engineer', 70000.00),
    (2, 'amal', 'Data Analyst', 65000.00),
    (3, 'Kavin', 'HR Manager', 60000.00),
    (4, 'sam', 'Marketing Specialist', 55000.00),
    (5, 'ram', 'Product Manager', 80000.00);

SELECT * FROM emp;
<img width="551" alt="29" src="https://github.com/user-attachments/assets/7f9fe4f1-ad65-49e6-8ed7-78fe46cad2d6">


WHERE
SELECT * FROM emp
WHERE salary > 60000.00;
<img width="539" alt="30" src="https://github.com/user-attachments/assets/7aba0d78-4566-4c70-8c5b-0b1f93233f8d">


AND
SELECT * FROM emp
WHERE salary > 60000.00 AND jobdesp LIKE '%Engineer%';
<img width="545" alt="31" src="https://github.com/user-attachments/assets/b1035447-f500-42fb-8aa3-c61eb5870311">


OR
SELECT * FROM emp
WHERE jobdesp = 'Software Engineer' OR jobdesp = 'Product Manager';
<img width="533" alt="32" src="https://github.com/user-attachments/assets/a092b716-480c-4c1c-9445-ba1c2afd3421">



IN
SELECT * FROM emp
WHERE jobdesp IN ('Software Engineer', 'Data Analyst', 'Product Manager');
<img width="541" alt="33" src="https://github.com/user-attachments/assets/bf215566-2f00-480c-b10b-7015cbe9779b">



UPDATE

UPDATE emp
SET salary = 75000.00
WHERE id = 1;
<img width="542" alt="34" src="https://github.com/user-attachments/assets/c3741a1b-5bb9-4a58-ac98-c0c7cdb1fb71">

