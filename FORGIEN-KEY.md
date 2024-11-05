CREATE TABLE worker (
    worker_id INT PRIMARY KEY, 
    worker_name VARCHAR(50) NOT NULL, 
    start_date DATE, 
    end_date DATE
);

CREATE TABLE EMP (
    emp_id INT PRIMARY KEY, 
    emp_name VARCHAR(30) NOT NULL, 
    job_title VARCHAR(20) DEFAULT 'unassigned', 
    worker_id INT, 
    FOREIGN KEY (worker_id) REFERENCES worker(worker_id)
);

INSERT INTO worker (worker_id, worker_name, start_date, end_date) 
VALUES 
    (1, 'Web devop', '2024-01-01', '2024-06-30'), 
    (2, 'Financial management', '2024-02-15', '2024-08-15');

INSERT INTO EMP (emp_id, emp_name, job_title, worker_id) 
VALUES 
    (1, 'guru', 'Developer', 1), 
    (2, 'ram', 'Manager', 2);

SELECT * FROM worker;

SELECT * FROM EMP;
<img width="364" alt="7" src="https://github.com/user-attachments/assets/a3efadde-1943-4ee1-8d6f-760442e9fc0e">
