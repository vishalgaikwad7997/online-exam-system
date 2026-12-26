# Online Examination System

A web-based exam system built with Python (Django), HTML, CSS, JavaScript and Bootstrap.

## Features
- Student registration and login
- Email OTP verification for registration and password reset
- Subject-wise exams with a countdown timer and auto-submit
- Automatic result with correct answers
- Student profile with exam history
- Ranking page
- Subjects and questions managed from the Django admin panel

## How to run
1. `pip install -r requirements.txt`
2. Copy `online_exam/local_settings_example.py` to `online_exam/local_settings.py` and add your Gmail and app password
3. `python manage.py migrate`
4. `python manage.py loaddata questions`
5. `python manage.py createsuperuser`
6. `python manage.py runserver`

Open http://127.0.0.1:8000/ in the browser.
