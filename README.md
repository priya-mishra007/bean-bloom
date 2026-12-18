# Bean \& Bloom Cafe

A cafe website built with **Python and Django**, featuring a cafe landing page and a contact enquiry workflow. Customer enquiries are stored in the database and email notifications are attempted through the Brevo API.



\*\*Live Website:\*\* \[Visit Bean \& Bloom Cafe](https://cafe-demo-website.onrender.com/)



\---

## Features

* Cafe landing page with menu, about, contact and location sections.
* Contact form with required-field validation.
* Saves customer enquiries in the database.
* Sends an enquiry notification to the cafe owner and a confirmation email to the customer using Brevo.
* Django admin interface to review enquiries and update their reply status.
* Static CSS and JavaScript assets.

## Tech Stack

* Python
* Django
* HTML5, CSS3 and JavaScript
* MySQL-compatible TiDB database
* Brevo transactional email API

## Project Structure

```text
Bean-and-Bloom/
├── cafe/
│   ├── migrations/
│   ├── templates/cafe/home.html
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   └── views.py
├── cafe\\\_project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
├── static/cafe/
│   ├── css/style.css
│   └── js/main.js
├── .env.example
├── .gitignore
├── manage.py
├── requirements.txt
└── README.md
```

## Run Locally

### 1\. Clone the repository

```bash
git clone YOUR\\\_REPOSITORY\\\_URL
cd Bean-and-Bloom
```

### 2\. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\\\Scripts\\\\Activate.ps1
```

Windows Command Prompt:

```bat
.venv\\\\Scripts\\\\activate.bat
```

### 3\. Install dependencies

```bash
pip install -r requirements.txt
```

### 4\. Configure environment variables

Copy `.env.example` to `.env` and fill in your own Django, TiDB/MySQL and Brevo credentials. Never commit `.env` or share real API keys/passwords.

### 5\. Set up the database

Create a database in your TiDB/MySQL instance and enter its connection details in `.env`. Then run:

```bash
python manage.py migrate
```

### 6\. Create an admin user

```bash
python manage.py createsuperuser
```

### 7\. Start the development server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser. The Django admin is available at http://127.0.0.1:8000/admin/.

## Contact Enquiry Flow

1. A visitor submits the contact form.
2. The enquiry is saved as a `ContactEnquiry` record.
3. The application attempts to email the cafe owner and send a confirmation to the visitor through Brevo.
4. If email delivery fails, the saved enquiry remains available in the Django admin.

## Security Notes

* Keep `.env` out of version control.
* Use a strong, private `SECRET\\\_KEY`.
* Set `DEBUG=False` and configure production hosts/security settings before deployment.
* Use your own verified Brevo sender address and API key.

\---

If you find this project useful, feel free to star the repository!

