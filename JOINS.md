CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);

CREATE TABLE Employees (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(50),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

INSERT INTO Departments (DeptID, DeptName) 
VALUES 
(1, 'HR'),
(2, 'Engineering'),
(3, 'Marketing');

INSERT INTO Employees (EmpID, Name, DeptID) 
VALUES 
(1, 'guru', 1),
(2, 'sai', 2),
(3, 'sam', NULL),
(4, 'raj', 1);

SELECT * FROM Employees;
SELECT * FROM Departments;

<img width="151" alt="19" src="https://github.com/user-attachments/assets/7e34a97e-f6f7-40f7-898f-ae5d72a9d3eb">



INNER JOIN
SELECT Employees.EmpID, Employees.Name, Departments.DeptName
FROM Employees
INNER JOIN Departments
    ON Employees.DeptID = Departments.DeptID;

<img width="551" alt="20" src="https://github.com/user-attachments/assets/361e0b8e-2853-4337-ae58-4511c9e06257">


RIGHT JOIN

SELECT Employees.EmpID, Employees.Name, Departments.DeptName
FROM Employees
RIGHT JOIN Departments
    ON Employees.DeptID = Departments.DeptID;


<img width="556" alt="21" src="https://github.com/user-attachments/assets/ce80590c-9b0a-4ef2-8349-921f3f39cb8d">


LEFT JOIN
SELECT Employees.EmpID, Employees.Name, Departments.DeptName
FROM Employees
LEFT JOIN Departments
    ON Employees.DeptID = Departments.DeptID;
<img width="545" alt="22" src="https://github.com/user-attachments/assets/1754a375-1f3a-42e3-b154-e16fb7f48f29">


