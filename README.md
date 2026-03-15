-- Valentin Esparza
--Q1
CREATE TABLE sec0607_employees
AS
SELECT *
FROM l_employees
WHERE 1=0;

INSERT INTO sec0607_employees
SELECT *
FROM l_employees;

COMMIT;

-- Valentin Esparza
--Q2
ALTER TABLE sec0609_employees
ADD PRIMARY KEY (employee_id);

-- Valentin Esparza
--Q3
ALTER TABLE sec0611_departments
ADD manager_name VARCHAR2(50);

ALTER TABLE sec0611_departments
ADD annual_budget NUMBER;

-- Valentin Esparza
--Q4
ALTER TABLE sec0612_employees
MODIFY last_name VARCHAR2(50);

-- Valentin Esparza
--Q5
ALTER TABLE sec0613_employees
DROP COLUMN phone_number;

-- Valentin Esparza
--Q6
DELETE FROM sec0616_duplicate_rows
WHERE ROWID NOT IN
(
SELECT MIN(ROWID)
FROM sec0616_duplicate_rows
GROUP BY num_col, word_col
);

-- Valentin Esparza
--Q7
SELECT ROW_NUMBER() OVER (ORDER BY num_col) AS row_number,
       num_col,
       word_col
FROM sec0617_duplicate_rows;
