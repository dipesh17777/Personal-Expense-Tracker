# Personal Expense Tracker

A complete, production-ready web application for tracking personal income and expenses with user authentication, data visualization, and comprehensive transaction management.

## Features

###🔐 User Authentication
- Secure user registration and login
- Password hashing with Werkzeug
- Session management with Flask-Login
- Route protection for authenticated users only

###💰 Transaction Management
- Add, edit, and delete transactions
- Categorize transactions (income/expense)
- Filter transactions by category and date range
- Detailed transaction descriptions
- Responsive transaction forms

###📊 Dashboard & Analytics
- Real-time financial summary (income, expenses, balance)
- Interactive pie chart visualization using Chart.js
- Category-wise expense breakdown
- Recent transactions overview
- Clean, modern dashboard interface

###🛠️ Technical Features
- SQLAlchemy ORM with proper relationships
- SQLite database (easily switchable to PostgreSQL)
- WTForms for form validation
- Responsive design with mobile support
- RESTful API endpoints
- Error handling and 404/500 pages

## Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    username VARCHAR(80) UNIQUE NOT NULL,
    email VARCHAR(120) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Transactions Table
```sql
CREATE TABLE transactions (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    amount FLOAT NOT NULL,
    category VARCHAR(100) NOT NULL,
    type VARCHAR(20) NOT NULL, -- 'income' or 'expense'
    description VARCHAR(255),
    date DATE NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Relationships
- One-to-Many: Users → Transactions
- Each user can have multiple transactions
- Transactions are automatically deleted when user is deleted

## Project Structure

```
expense-tracker/
├── app.py                 # Main Flask application
├── models.py             # SQLAlchemy models
├── forms.py              # WTForms definitions
├── config.py             # Configuration settings
├── requirements.txt      # Python dependencies
├── templates/            # HTML templates
│   ├── base.html         # Base template with navbar
│   ├── login.html        # Login page
│   ├── register.html     # Registration page
│   ├── dashboard.html   # Main dashboard with charts
│   ├── transactions.html # Transaction management
│   ├── add_transaction.html
│   ├── edit_transaction.html
│   ├── 404.html          # Error page
│   └── 500.html          # Error page
├── static/               # Static assets
│   ├── style.css         # Main stylesheet
│   └── script.js         # JavaScript functionality
└── README.md             # Project documentation
```

## Setup Instructions

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation Steps

1. **Clone or navigate to the project directory:**
   ```bash
   cd "d:\Mandar\myProjects\personal expense tracker"
   ```

2. **Create a virtual environment (recommended):**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment:**
   - **Windows:**
     ```bash
     venv\Scripts\activate
     ```
   - **macOS/Linux:**
     ```bash
     source venv/bin/activate
     ```

4. **Install required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Set environment variables (optional but recommended):**
   Create a `.env` file in the project root:
   ```bash
   SECRET_KEY=your-secret-key-here
   ```

6. **Run the application:**
   ```bash
   python app.py
   ```

7. **Access the application:**
   Open your browser and go to `http://localhost:5000`

## How to Use

### 1. Registration
- Navigate to the registration page
- Create an account with username, email, and password
- You'll be redirected to login after successful registration

### 2. Login
- Use your registered credentials to log in
- You'll be redirected to your dashboard

### 3. Dashboard Overview
- View your total income, expenses, and current balance
- See category-wise expense distribution in the pie chart
- Check recent transactions at a glance

### 4. Add Transactions
- Click "Add Transaction" in the navigation
- Fill in amount, category, type (income/expense), date, and description
- Submit to add the transaction

### 5. Manage Transactions
- View all transactions in the "Transactions" page
- Filter by category or date range
- Edit or delete existing transactions
- See transaction history with proper categorization

### 6. Logout
- Click "Logout" in the navigation menu
- Your session will be terminated securely

## SQL Queries Used

The application uses various SQL aggregation queries for data analysis:

### Total Income Calculation
```sql
SELECT SUM(amount) FROM transactions 
WHERE user_id = ? AND type = 'income';
```

### Total Expenses Calculation
```sql
SELECT SUM(amount) FROM transactions 
WHERE user_id = ? AND type = 'expense';
```

### Category-wise Expense Summary
```sql
SELECT category, SUM(amount) as total 
FROM transactions 
WHERE user_id = ? AND type = 'expense' 
GROUP BY category;
```

### Recent Transactions
```sql
SELECT * FROM transactions 
WHERE user_id = ? 
ORDER BY date DESC, created_at DESC 
LIMIT 10;
```

## Security Features

- **Password Hashing**: All passwords are securely hashed using Werkzeug
- **Session Management**: Flask-Login handles secure session management
- **CSRF Protection**: WTForms provides CSRF protection for forms
- **Input Validation**: Server-side validation for all form inputs
- **SQL Injection Prevention**: SQLAlchemy ORM prevents SQL injection
- **Route Protection**: Authentication required for protected routes

## Customization Options

### Database Configuration
To switch from SQLite to PostgreSQL:
1. Update `config.py`:
   ```python
   SQLALCHEMY_DATABASE_URI = 'postgresql://username:password@localhost/dbname'
   ```
2. Install PostgreSQL adapter:
   ```bash
   pip install psycopg2-binary
   ```

### Styling
- Modify `static/style.css` for custom styling
- Adjust colors, fonts, and layout
- Responsive design works on all screen sizes

### Additional Features
- Add more transaction categories
- Implement budget tracking
- Add export functionality (CSV/PDF)
- Include more chart types
- Add multi-currency support

## Example Screenshots

*[Dashboard showing financial summary and pie chart]*
*[Login page with clean form design]*
*[Transactions page with filtering options]*
*[Add transaction form with validation]*

## API Endpoints

### Authentication
- `GET /login` - Login page
- `POST /login` - Process login
- `GET /register` - Registration page
- `POST /register` - Process registration
- `GET /logout` - Logout user

### Dashboard
- `GET /dashboard` - Main dashboard with charts
- `GET /api/chart-data` - JSON data for charts

### Transactions
- `GET /transactions` - List all transactions
- `GET /transactions/add` - Add transaction form
- `POST /transactions/add` - Process new transaction
- `GET /transactions/edit/<id>` - Edit transaction form
- `POST /transactions/edit/<id>` - Process transaction update
- `POST /transactions/delete/<id>` - Delete transaction

## Error Handling

The application includes comprehensive error handling:
- **404 Page**: Custom page for not found errors
- **500 Page**: Custom page for server errors
- **Form Validation**: Real-time validation feedback
- **Flash Messages**: User-friendly notifications

## Testing

To test the application:

1. **Run the development server:**
   ```bash
   python app.py
   ```

2. **Test user flows:**
   - Register a new user
   - Login with credentials
   - Add various transactions
   - Test filtering functionality
   - Verify dashboard calculations
   - Test edit/delete operations

3. **Test edge cases:**
   - Empty transaction lists
   - Invalid form submissions
   - Date range filtering
   - Category filtering

## Deployment

### Production Considerations

1. **Environment Variables:**
   ```bash
   SECRET_KEY=your-production-secret-key
   DATABASE_URL=your-production-database-url
   FLASK_ENV=production
   ```

2. **Database Migration:**
   - Use Flask-Migrate for production database migrations
   - Set up proper database backups

3. **Security:**
   - Use HTTPS in production
   - Set secure session cookies
   - Implement rate limiting
   - Add proper logging

4. **Performance:**
   - Use a production WSGI server (Gunicorn, uWSGI)
   - Implement caching for dashboard data
   - Optimize database queries
   - Add pagination for large transaction lists

## Troubleshooting

### Common Issues

1. **Database Errors:**
   - Ensure SQLite database file has proper permissions
   - Check if database tables are created properly

2. **Authentication Issues:**
   - Verify SECRET_KEY is set
   - Check user credentials in database
   - Ensure session cookies are enabled

3. **Chart Not Displaying:**
   - Verify Chart.js is loaded properly
   - Check browser console for JavaScript errors
   - Ensure there's data to display

4. **Form Validation:**
   - Check browser console for errors
   - Verify all required fields are filled
   - Ensure proper data types are entered

### Getting Help

If you encounter issues:
1. Check the browser console for JavaScript errors
2. Check the terminal for Python/Flask errors
3. Verify all dependencies are installed correctly
4. Ensure the database file is accessible

## Contributing

This is a complete application ready for production use. For enhancements:
- Follow the existing code structure
- Maintain consistent styling
- Add proper error handling
- Include tests for new functionality

## License

This project is for educational and personal use.

## Author

Senior Python Full-Stack Developer

---
*Built with Flask, SQLAlchemy, and Chart.js*