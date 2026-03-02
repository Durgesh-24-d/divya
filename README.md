# Teacher Login Backend System

A comprehensive Flask-based backend system for teacher authentication and dashboard management.

## Features

- **Secure Authentication**: Password hashing, session management, and login attempt tracking
- **Teacher Registration**: Complete registration system with validation
- **Dashboard**: Interactive teacher dashboard with attendance tracking
- **Security Features**: Rate limiting, session timeout, and secure password requirements
- **Modern UI**: Responsive design with beautiful animations and user feedback

## Project Structure

```
c:\divya\
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── teacher_portal.db     # SQLite database (created automatically)
├── templates/
│   ├── login.html        # Teacher login form
│   ├── register.html     # Teacher registration form
│   └── dashboard.html    # Teacher dashboard
└── README.md            # This file
```

## Installation & Setup

### 1. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the Application

```bash
python app.py
```

The application will start on `http://localhost:5000`

### 3. Default Admin Account

A default admin account is created automatically:
- **Teacher ID**: `ADMIN001`
- **Password**: `admin123`
- **Email**: `admin@school.edu`

## Database Models

### Teacher Model
- `id`: Primary key
- `teacher_id`: Unique teacher identifier
- `name`: Full name
- `email`: Email address (unique)
- `password_hash`: Encrypted password
- `department`: Teacher's department
- `phone`: Phone number (optional)
- `is_active`: Account status
- `created_at`: Registration timestamp
- `last_login`: Last login timestamp

### LoginAttempt Model
- `id`: Primary key
- `teacher_id`: Teacher identifier
- `ip_address`: Login IP address
- `success`: Login success status
- `timestamp`: Attempt timestamp

## API Endpoints

### Authentication Routes
- `GET/POST /login` - Teacher login
- `GET/POST /register` - Teacher registration
- `GET /logout` - Logout and clear session
- `GET /` - Redirect to login or dashboard

### Dashboard Routes
- `GET /dashboard` - Teacher dashboard (login required)
- `GET /api/teacher/profile` - Get teacher profile data (JSON)

## Security Features

### Password Security
- Minimum 6 characters required
- Passwords are hashed using Werkzeug's secure hash functions
- Password strength indicator on registration

### Login Protection
- Maximum 5 failed attempts per 15 minutes
- IP address tracking for login attempts
- Session-based authentication
- Secure session cookies

### Input Validation
- Server-side validation for all forms
- Email format validation
- Unique teacher ID and email enforcement
- XSS protection through Jinja2 templating

## Usage Instructions

### For Teachers

1. **Registration**:
   - Visit `/register` to create a new account
   - Fill in all required fields (Teacher ID, Name, Email, Department, Password)
   - Choose a strong password (6+ characters recommended)
   - Click "Create Account"

2. **Login**:
   - Visit `/login` or the root URL
   - Enter your Teacher ID and Password
   - Click "Sign In"

3. **Dashboard**:
   - View your profile information
   - Access attendance details
   - Manage OD (On Duty) requests
   - Check low attendance alerts

### For Administrators

1. **Database Management**:
   - The SQLite database is created automatically
   - Use the default admin account to access the system
   - Teacher accounts can be managed through the web interface

2. **Security Monitoring**:
   - Login attempts are logged in the `LoginAttempt` table
   - Failed login attempts are rate-limited
   - Monitor for suspicious activity

## Customization

### Adding New Departments
Edit the department options in `templates/register.html`:

```html
<option value="New Department">New Department</option>
```

### Changing Security Settings
Modify these settings in `app.py`:

```python
# Maximum failed login attempts
if recent_attempts >= 5:  # Change this number

# Attempt window (currently 15 minutes)
LoginAttempt.timestamp > datetime.utcnow() - timedelta(minutes=15)
```

### Database Configuration
To use a different database, modify the connection string in `app.py`:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'your-database-url'
```

## Development

### Adding New Features

1. **New Routes**: Add routes in `app.py`
2. **New Templates**: Create HTML files in `templates/`
3. **Database Changes**: Modify models and run migrations
4. **Static Files**: Add CSS/JS files in a `static/` directory

### Testing

Test the application with different scenarios:
- Valid and invalid login attempts
- Registration with duplicate data
- Session timeout behavior
- Password strength validation

## Production Deployment

### Security Checklist

1. **Change the Secret Key**:
   ```python
   app.config['SECRET_KEY'] = 'your-production-secret-key'
   ```

2. **Use Environment Variables**:
   ```python
   import os
   app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY')
   ```

3. **Use Production Database**:
   - Replace SQLite with PostgreSQL or MySQL
   - Configure proper database credentials

4. **Enable HTTPS**:
   - Use SSL certificates
   - Configure secure cookie settings

5. **Set Debug to False**:
   ```python
   app.run(debug=False)
   ```

## Troubleshooting

### Common Issues

1. **Database Errors**:
   - Delete `teacher_portal.db` and restart the application
   - Check file permissions

2. **Template Not Found**:
   - Ensure `templates/` directory exists
   - Check template file names match route references

3. **Import Errors**:
   - Verify all dependencies are installed: `pip install -r requirements.txt`
   - Check Python version compatibility

4. **Session Issues**:
   - Clear browser cookies
   - Restart the Flask application

## Support

For issues or questions:
1. Check the troubleshooting section
2. Review the Flask documentation
3. Examine the application logs for error messages

## License

This project is for educational purposes. Modify and use as needed for your institution.
