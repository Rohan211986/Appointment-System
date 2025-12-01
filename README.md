Technologies Used -
Django 5.2
Python 3.13
MySQL
HTML/CSS (Bootstrap 5)

Setup Instructions -

1. Extract the Project
Download and extract the ZIP file provided.

cd appointment_system

2. Create a Virtual Environment
python -m venv myenv

3. Activate the Environment
On Windows:
myenv\Scripts\activate
On macOS/Linux:
source myenv/bin/activate

4. Install Dependencies
pip install -r requirements.txt

5. Configure the MySQL Database
Open MySQL shell and run:

CREATE DATABASE appointment_db;
CREATE USER 'appointment_user'@'localhost' IDENTIFIED BY '1973';
GRANT ALL PRIVILEGES ON appointment_db.* TO 'appointment_user'@'localhost';
FLUSH PRIVILEGES;

6. Check AppointSys/settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'appointment_db',
        'USER': 'appointment_user',
        'PASSWORD': '1973',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}

7. Apply Migrations
python manage.py makemigrations
python manage.py migrate

8. Create Superuser (Admin)
python manage.py createsuperuser

9. Run the Server
python manage.py runserver

10. Access the App
Visit: http://127.0.0.1:8000/