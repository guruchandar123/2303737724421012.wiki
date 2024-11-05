CREATE TABLE student (
    student_id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    course VARCHAR(50) DEFAULT 'Not Assigned',
    fees INT,
    roll_number VARCHAR(10) UNIQUE
);

INSERT INTO student (student_id, name, course, fees, roll_number)
VALUES
    (1, 'Guru', 'Computer Science', 50000, 'CS1234'),
    (2, 'Ezhil', 'Electrical Engineering', 55000, 'EE5678'),
    (3, 'sai', 'Not Assigned', 45000, 'ME8765');

SELECT * FROM student;
<img width="407" alt="1" src="https://github.com/user-attachments/assets/a80afa27-a7f7-4f8f-9a27-3302dc4c9d2b">
