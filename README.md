# University of Boumerdès — Dynamic Web Application

This project contains a small Flask + PostgreSQL university information website.
The frontend uses plain HTML, CSS and JavaScript. No frontend framework is required.

## Project structure

```text
university_cloud_project_fixed/
├── frontend/
│   ├── index.html
│   ├── departments.html
│   ├── announcements.html
│   ├── login.html
│   ├── dashboard.html
│   ├── form.html
│   ├── style.css
│   ├── app.js
│   └── img/
└── backend/
    ├── app.py
    ├── create_admin.py
    ├── requirements.txt
    ├── Procfile
    ├── .env.example
    └── database/
        ├── connection.py
        └── init.sql
```

## 1. Requirements

- Python 3.10 or newer
- PostgreSQL
- pip

## 2. Create the database

Create a PostgreSQL database named `university`, then run the SQL initialization file against it:

```bash
createdb university
psql -U postgres -d university -f backend/database/init.sql
```

If you use pgAdmin, create the database named `university`, open its Query Tool, and execute `backend/database/init.sql`.

The SQL file creates the tables and inserts fictional sample departments and announcements. It does not create an administrator with a hard-coded password.

## 3. Configure the backend

Open a terminal in the `backend` folder.

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` and enter your PostgreSQL username and password. Replace `SECRET_KEY` with a long random value. Do not share or commit `.env`.

## 4. Create the administrator account

While the virtual environment is active and the terminal is still in `backend`:

```bash
python create_admin.py
```

Enter an administrator username and a password of at least 8 characters. The password is stored as a secure hash, not as plain text. Running this script again with the same username resets that account's password.

## 5. Start the application

From the `backend` folder:

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000/
```

