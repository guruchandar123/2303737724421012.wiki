CREATE TABLE Employeeattendance (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(10)
);

INSERT INTO Employeeattendance (employee_id, employee_name, status) 
VALUES (1, 'guru', 'Present');

SELECT * FROM Employeeattendance;
<img width="566" alt="3" src="https://github.com/user-attachments/assets/371d5fe7-f5ea-4aa3-9128-38929fcc93e4">
