DFP40443 - Practical Work 1

Lab Equipment Loan System

1. Project Description

This project is a Lab Equipment Loan System developed using MySQL. The system is designed to manage laboratory equipment categories, equipment details, borrowing records and maintenance records.

2. Technologies Used

- Visual Studio Code
- MySQL / MariaDB
- XAMPP
- phpMyAdmin
- GitHub

3. Database Name

"lab_loan"

4. Database Tables

The database consists of five tables:

1. categories – Stores equipment categories.
2. equipment – Stores laboratory equipment information.
3. loans – Stores borrower information and loan dates.
4. loan_items – Stores equipment items included in each loan.
5. maintenance – Stores equipment maintenance records.

## 5. SQL Files
- `schema.sql` — Struktur jadual dan kekangan `lab_loan`
- `sample_data.sql` — Data contoh termasuk rekod `maintenance`
- `lab_loan (2).sql` — Fail eksport penuh pangkalan data `lab_loan`


6. How to Run the Project

1. Open XAMPP Control Panel.
2. Start Apache and MySQL.
3. Open phpMyAdmin at "http://localhost/phpmyadmin".
4. Import "schema.sql".
5. Import "sample_data.sql".
6. Check the database and tables.

7. Database Relationships

- Categories to Equipment: One-to-Many (1:M).
- Loans to Equipment: Many-to-Many (M:N) through loan_items.

8. Student Information

- Name: [MUHAMMAD ANIQ AKMAL BIN MUHAMAD SHABANI]
- Registration Number: [18DIT25F1107]
- Course: DFP40443 Full Stack Web Development
- Practical Work: Practical Work 1

9. Repository

GitHub: https://github.com/aniq610/dfp40443_lab5.git
