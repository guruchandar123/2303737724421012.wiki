CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    salary INT
);

INSERT INTO employee (employee_id, employee_name, department, age, salary) 
VALUES 
(1, 'guru', 'CS', 20, 85000),
(2, 'ravi', 'CS', 21, 92000),
(3, 'ak', 'ECE', 19, 76000),
(4, 'ram', 'ME', 22, 89000),
(5, 'sai', 'CS', 20, 95000);



<img width="487" alt="8" src="https://github.com/user-attachments/assets/a9911026-8a95-478c-882d-3a84d380df28">



COUNT

SELECT COUNT(*) FROM employee WHERE department = 'CS';
<img width="440" alt="9" src="https://github.com/user-attachments/assets/00d68502-f793-48ef-9bba-9364b9b76be4">



SUM
SELECT SUM(salary) FROM employee WHERE department = 'CS';
<img width="545" alt="12" src="https://github.com/user-attachments/assets/f6a64aef-0422-41c0-85f3-b9e2f24535a3">




avg
SELECT AVG(salary) FROM employee;
<img width="533" alt="11" src="https://github.com/user-attachments/assets/18b3b8c6-08cb-47c3-a75b-6e45e5868917">




MAX AND MIN
SELECT MAX(salary) FROM employee;
<img width="532" alt="13" src="https://github.com/user-attachments/assets/4a1f1fad-cc37-4d7a-b93c-067a61940c7f">



MIN
SELECT MIN(salary) FROM employee;
<img width="562" alt="14" src="https://github.com/user-attachments/assets/f204fda9-58c4-4cb2-9269-46c19e5384c3">




STRING FUNCTIONS
UPPER
SELECT UPPER(employee_name) FROM employee WHERE employee_name = 'guru';
<img width="559" alt="15" src="https://github.com/user-attachments/assets/f04ac00a-7b19-49ab-ac0e-6e29f3828d5f">
