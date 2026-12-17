# Student Record Management System

A web-based **Student Record Management System** developed using Python and Django. This application helps manage student information through a simple and user-friendly dashboard.

## Features

- **Dashboard:** View and manage student records.
- **Add Student:** Register new students.
- **View Students:** Display student details.
- **Update Student:** Edit existing student information.
- **Delete Student:** Remove student records.
- **CRUD Operations:** Perform Create, Read, Update, and Delete operations.
- **Responsive Design:** User-friendly interface for easy navigation.

## Technologies Used

- **Frontend:** HTML, CSS, Bootstrap 5
- **Backend:** Python, Django
- **Database:** SQLite (if configured as the default Django database)
- **Development Tools:** Visual Studio Code, Git, GitHub

## Project Structure

```text
Student Record Management/
│
├── manage.py
├── requirements.txt
├── README.md
│
├── students/
│   ├── migrations/
│   ├── templates/
│   ├── forms.py
│   ├── models.py
│   ├── views.py
│   └── urls.py
│
├── static/
├── templates/
└── config/
```

*Note: The folder structure may vary depending on your project configuration.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/navithanaraboyana-pixel/Student-Records.git
```

### 2. Navigate to the Project Folder

```bash
cd Student-Records
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

http://127.0.0.1:8000/

## CRUD Operations

| Operation | Description |
|---|---|
| Create | Add new student records |
| Read | View student details |
| Update | Modify student information |
| Delete | Remove student records |

## Future Enhancements

- Student search and filtering
- Student profile management
- Authentication and authorization
- Export student details to PDF or Excel
- Advanced dashboard analytics

*Developed as a learning project to understand Django web development and database management.*
