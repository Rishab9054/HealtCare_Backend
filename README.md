# Django Healthcare Backend

## 🛠️ Project Setup Steps

### 1. **Install Python**
- Download and install Python 3.8+ from [python.org](https://www.python.org/downloads/).

### 2. **Install PostgreSQL**
- Download and install PostgreSQL from [postgresql.org](https://www.postgresql.org/download/).
- During installation, set a password for the `postgres` user and remember it.

### 3. **Create a PostgreSQL Database**
- Open the **pgAdmin** tool or use the command line.
- Create a new database (e.g., `healthcare_db`).
- Create a new user (e.g., `healthuser`) and set a password.
- Give this user all privileges on the new database.

### 4. **Clone the Project**
```sh
git clone <your-repo-url>
cd <project-folder>
```

### 5. **Create and Activate a Virtual Environment**
```sh
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate
```

### 6. **Install Dependencies**
```sh
pip install -r requirements.txt
```

### 7. **Create a `.env` File**
- In the project root, create a file named `.env` with the following content (replace values as needed):
  ```
  SECRET_KEY=your-secret-key
  DEBUG=True
  DB_NAME=healthcare_db
  DB_USER=healthuser
  DB_PASSWORD=your_db_password
  DB_HOST=localhost
  DB_PORT=5432
  ```

### 8. **Run Database Migrations**
```sh
python manage.py makemigrations
python manage.py migrate
```

### 9. **Create a Superuser (for admin access)**
```sh
python manage.py createsuperuser
```

### 10. **Start the Development Server**
```sh
python manage.py runserver
```

---

## Features
- User registration and JWT login
- Patient and doctor management
- Patient-doctor mapping
- PostgreSQL database

## API Endpoints

### Authentication
- `POST /api/auth/register/` — Register user
- `POST /api/auth/login/` — Login, get JWT

### Patients
- `POST /api/patients/` — Add patient (auth required)
- `GET /api/patients/` — List your patients
- `GET /api/patients/<id>/` — Patient details
- `PUT /api/patients/<id>/` — Update patient
- `DELETE /api/patients/<id>/` — Delete patient

### Doctors
- `POST /api/doctors/` — Add doctor (auth required)
- `GET /api/doctors/` — List doctors
- `GET /api/doctors/<id>/` — Doctor details
- `PUT /api/doctors/<id>/` — Update doctor
- `DELETE /api/doctors/<id>/` — Delete doctor

### Patient-Doctor Mapping
- `POST /api/mappings/` — Assign doctor to patient
- `GET /api/mappings/` — List all mappings
- `GET /api/mappings/<patient_id>/` — Doctors for a patient
- `DELETE /api/mappings/<id>/` — Remove doctor from patient

## Notes
- Use JWT token in `Authorization: Bearer <token>` header for protected endpoints.
- Test with Postman or any API client.
