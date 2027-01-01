# Rohi Library API

A RESTful Library Management API built using Django and Django REST Framework.

## Project Overview

Rohi Library API allows users to manage library books through HTTP requests. It supports creating, retrieving, updating, deleting, searching, and filtering books.

## Technologies Used

- Python
- Django
- Django REST Framework
- SQLite
- Postman

## Features

- Create new books
- Retrieve all books and individual books
- Update books using PUT and PATCH
- Delete books
- Search books by title
- Filter available books
- Custom validation for price and published year
- Book statistics (total books, available books, total copies)

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/amna-jameel/rohi-library.git
   ```

2. Navigate to the project folder:

   ```bash
   cd rohi-library
   ```

3. Create a virtual environment:

   ```bash
   python -m venv venv
   ```

4. Activate the virtual environment (Windows):

   ```bash
   venv\Scripts\activate
   ```

5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Set a secret key (Windows PowerShell):

   ```powershell
   $env:DJANGO_SECRET_KEY = python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

7. Apply migrations:

   ```bash
   python manage.py migrate
   ```

8. Create an admin account:

   ```bash
   python manage.py createsuperuser
   ```

9. Run the development server:

   ```bash
   python manage.py runserver
   ```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/books/` | Get all books |
| POST | `/api/books/` | Create a book |
| GET | `/api/books/<id>/` | Get book details |
| PUT | `/api/books/<id>/` | Full book update |
| PATCH | `/api/books/<id>/` | Partial book update |
| DELETE | `/api/books/<id>/` | Delete a book |
| GET | `/api/books/?search=python` | Search books |
| GET | `/api/books/?available=true` | Filter available books |
| GET | `/api/books/stats/` | Get book statistics |

## Validation

- Price must be greater than zero.
- Published year cannot be in the future.
- ISBN must be unique.
- Required fields cannot be empty.

## Testing

All API endpoints are tested using Postman.

Screenshots:

- Successful book creation (201 Created)
- Invalid data validation (400 Bad Request)
- Book not found (404 Not Found)

## Author

Developed as a Django REST Framework learning project at Rohi eSkills Learning Hub.
