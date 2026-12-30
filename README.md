# Library Management System

A beginner-friendly Library Management System built with **Python Flask**, **Flask-SQLAlchemy**, **HTML**, and **Bootstrap**. It supports SQLite by default and can be configured to use PostgreSQL.

## Main Features

- Admin and student login
- Admin dashboard with book, user, and active-loan counts
- Add and browse books
- Issue available books
- View issued books
- Admin can mark books as returned
- Passwords stored as secure hashes

## Requirements

- Windows 10/11
- Python 3.10 or newer
- VS Code (recommended)
- Internet connection for installing Python packages
- PostgreSQL only if you want to use PostgreSQL; SQLite works by default

## Installation on Windows (VS Code)

### Step 1 — Extract the ZIP

1. Download and extract `Library_Management_System.zip`.
2. Open VS Code.
3. Select **File → Open Folder**.
4. Choose the extracted `Library_Management_System` folder.

Make sure the VS Code terminal is opened in the folder containing `app.py`.

### Step 2 — Check Python

Open **Terminal → New Terminal** in VS Code and run:

```powershell
python --version
```

If that command is not recognized, try:

```powershell
py --version
```

Install Python from https://www.python.org/downloads/ if it is not installed. During installation, enable **Add Python to PATH**.

### Step 3 — Create a virtual environment

```powershell
py -m venv venv
```

Activate it:

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can skip activation and use the virtual environment's Python directly in the next commands:

```powershell
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

If activation works, use:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Step 4 — Database setup

#### Option A: SQLite (easiest; default)

No separate database installation is required. The app creates its SQLite database automatically when it starts.

#### Option B: PostgreSQL

1. Install and start PostgreSQL.
2. Open pgAdmin or SQL Shell.
3. Create a database named `library_db`.
4. Copy `.env.example` and rename the copy to `.env`.
5. Edit `.env` and set the connection string, replacing `YOUR_PASSWORD` with your PostgreSQL password:

```env
SECRET_KEY=replace-with-a-long-random-secret
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/library_db
```

Do not include angle brackets around the password. If the password contains special URL characters, URL-encode them.

### Step 5 — Create an admin account

Run this command from the folder containing `create_admin.py`:

```powershell
python create_admin.py
```

Enter an admin username and a password of at least 8 characters when prompted. The password is entered without being displayed.

If you did not activate the virtual environment, run:

```powershell
.\venv\Scripts\python.exe create_admin.py
```

### Step 6 — Start the application

```powershell
python app.py
```

Or, without activating the virtual environment:

```powershell
.\venv\Scripts\python.exe app.py
```

When Flask starts, open this address in your browser:

http://127.0.0.1:5000

Log in using the admin username and password you created.

### Step 7 — Create a student account

Open a second VS Code terminal in the same project folder. Activate the virtual environment if needed, then run:

```powershell
python create_student.py
```

Enter the student's username and a password of at least 8 characters. The student can then log in through the same login page.

## How to Use

### Admin

1. Log in with the admin account.
2. Open **Add book** to add a book title, author, optional ISBN, and quantity.
3. Open **Books** to see available books.
4. Use **Issue** to issue a book to a student by entering the student's username and a due date.
5. Open **Issued Books** to view loans and mark a book as returned.

### Student

1. Log in using the student account.
2. Browse **Books**.
3. Select **Issue** and choose a due date.
4. View your loans on the student dashboard or Issued Books page.

## Project Structure

```text
Library_Management_System/
│
├── app.py
├── create_admin.py
├── create_student.py
├── requirements.txt
├── .env.example
├── README.md
│
└── templates/
    ├── base.html
    ├── login.html
    ├── admin_dashboard.html
    ├── student_dashboard.html
    ├── books.html
    ├── add_book.html
    ├── issue_book.html
    └── issued_books.html
```

## Common Problems

### `can't open file 'manage.py'`

This is a Flask project, not a Django project. There is no `manage.py`. Start it with:

```powershell
python app.py
```

### `IndentationError`

Check the indentation in `app.py`. Python uses consistent indentation (normally 4 spaces). Do not add an extra indent before `return` statements.

### `ModuleNotFoundError`

Make sure the virtual environment is active and install dependencies:

```powershell
python -m pip install -r requirements.txt
```

### PostgreSQL says database does not exist

Create `library_db` in PostgreSQL and check the `DATABASE_URL` in `.env`. Alternatively, remove or rename `.env` temporarily to use the default SQLite database.

### Login fails

Check that the admin account was created successfully using `python create_admin.py`. Make sure you are using the same database configuration when creating the account and running the app.

## Security Notes

- Change `SECRET_KEY` in `.env` before using the application beyond local testing.
- Never share your database password or `.env` file.
- This starter project is intended for local learning and development. It is not production-hardened.
- The built-in Flask development server should not be exposed to the public internet.

## Stop the Server

In the terminal where Flask is running, press:

```text
Ctrl + C
```

## License

Educational project. Add your preferred license before redistributing.
