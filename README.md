Voting Eligibility Checker – Django Project

This is a simple beginner-friendly Django project that checks whether a person is eligible to vote based on their age.
The user enters their name and age, and the backend determines if the user is eligible (18+).

📌 Features
Simple and clean HTML form
Backend calculation using Django views
Shows eligibility result on a separate page
Easy to understand for non-CS students
No database required
📌 How It Works
User enters their name
User enters their age
Backend checks:
If age ≥ 18 → Eligible
If age < 18 → Not Eligible
Result is shown on a new page
📌 Technologies Used
Python 3
Django Framework
HTML (Frontend)
📌 Project Structure
voting_project/
│
├── voting_app/
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│   │   ├── home.html
│   │   └── result.html
│
├── voting_project/
│   ├── settings.py
│   ├── urls.py
│
└── manage.py
📌 Installation & Setup
1️⃣ Install Python

Download from: https://www.python.org/downloads/
Make sure to check: Add Python to PATH

2️⃣ Install Django

Open Command Prompt and run:

pip install django
3️⃣ Run the Project

Inside the project folder, run:

python manage.py runserver

Open the website in your browser:
http://127.0.0.1:8000/

📌 Purpose of Project

This project was created as a final submission for a university course.
It demonstrates:

Basic Django functionality
How frontend and backend communicate
Form handling in Django
📌 Author

Maharis Riaz Ahmed
