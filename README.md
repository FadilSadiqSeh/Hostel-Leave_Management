# Hostel Leave Management System

A modern, automated platform for managing student leave requests at Baba Ghulam Shah Badshah University (BGSBU). This system simplifies the leave application process for students and provides a streamlined dashboard for wardens and administrators to review and manage requests.

## 📁 Project Structure

```text
Hostel Leave Management System/
├── backend/
│   ├── app.py              # Main Flask application
│   ├── database.py         # MongoDB Atlas connection and schema
│   ├── Procfile            # Deployment configuration for Render
│   ├── requirements.txt    # Python dependencies
│   └── runtime.txt         # Python version specification
├── frontend/
│   ├── index.html          # Landing page
│   ├── dashboard.html      # Main student/warden dashboard
│   ├── admin.html          # Admin management portal
│   ├── style.css           # Modern CSS styling
│   └── script.js           # Frontend logic and API integration
├── .gitignore              # Git ignore rules
└── README.md               # This documentation
```

## ✨ Features

### 🎓 Student Portal
- **Secure Registration/Login**: OTP-verified email registration.
- **Leave Application**: Apply for leave with reasons and dates.
- **Live Tracking**: Monitor request status (Pending/Approved/Rejected).
- **Profile Management**: Update personal and hostel details.

### 👨‍🏫 Warden Portal
- **Dashboard**: View leave requests for assigned hostels.
- **Bulk Actions**: Approve or reject multiple requests at once.
- **Active Leaves**: Real-time list of students currently away from the hostel.
- **Contact Access**: Quick access to parent/student contact details.

### 👨‍💼 Admin Portal
- **System Settings**: Configure system-wide parameters.
- **Contact Management**: Update hostel warden contact details dynamically.
- **Analytics**: View statistics on student strength and leave trends.
- **User Management**: Manage warden and student accounts.

## 🚀 Technology Stack

- **Backend**: Python Flask
- **Database**: MongoDB Atlas (Cloud)
- **Email Service**: Flask-Mail (SMTP integration)
- **Frontend**: Vanilla HTML5, CSS3, JavaScript (ES6)
- **Authentication**: Role-based access control with session security & OTP.

## 🛠️ Local Installation

### 1. Prerequisites
- Python 3.10+
- A MongoDB Atlas cluster (or local MongoDB)

### 2. Setup Environment
```bash
# Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r backend/requirements.txt
```

### 3. Environment Variables
Create a `backend/.env` file:
```env
MONGO_URI=your_mongodb_atlas_connection_string
SECRET_KEY=your_secret_key
MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USE_TLS=True
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_DEFAULT_SENDER=your_email@gmail.com
```

### 4. Run Application
```bash
cd backend
python app.py
```
The application will be available at `http://127.0.0.1:5000`.

## ☁️ Deployment (Render)

This project is pre-configured for deployment on **Render**.

1. **Connect Repository**: Connect your GitHub repo to Render.
2. **Select Web Service**: Choose "Web Service" and select Python as the environment.
3. **Root Directory**: Set this to `backend` (or leave as root and use the root Procfile).
4. **Build Command**: `pip install -r requirements.txt`
5. **Start Command**: Render will automatically use the `Procfile` (`gunicorn app:app`).
6. **Environment Variables**: Add all variables from your `.env` file to Render's "Environment" tab.

## 🔒 Security
- Password hashing using `werkzeug.security`.
- CSRF Protection on all sensitive API endpoints.
- Role-based route protection.
- Secure session cookies for production.

## 📄 License
This project is for use by the BGSBU Hostel Management. All rights reserved.