# Superheroes API

**Author:** Sang 

A Flask REST API for tracking superheroes and their superpowers. This application allows you to manage heroes, powers, and the relationships between them through a many-to-many association.

## Features

- **Hero Management**: Create, read, and manage superhero profiles
- **Power Management**: Create, read, and update superpower information
- **Hero-Power Relationships**: Associate heroes with powers and specify strength levels
- **Email Notifications**: Send email notifications using Flask-Mail
- **RESTful API**: Clean, RESTful endpoints following standard conventions
- **Data Validation**: Comprehensive validation for all models
- **CORS Support**: Cross-origin resource sharing enabled

## Technology Stack

- **Backend**: Flask (Python)
- **Database**: SQLite with SQLAlchemy ORM
- **Migrations**: Flask-Migrate
- **Email**: Flask-Mail
- **CORS**: Flask-CORS

## Setup Instructions

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd cc1
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables for email (optional)**
   ```bash
   export MAIL_USERNAME=your-email@gmail.com
   export MAIL_PASSWORD=your-app-password
   ```

5. **Initialize the database**
   ```bash
   python -c "from app import app, db; app.app_context().push(); db.create_all()"
   ```

6. **Seed the database**
   ```bash
   python seed.py
   ```

7. **Run the application**
   ```bash
   python app.py
   ```

The API will be available at `http://localhost:5555`

## API Endpoints

### Heroes

- **GET /heroes** - Get all heroes
  ```json
  [
    {
      "id": 1,
      "name": "Kamala Khan",
      "super_name": "Ms. Marvel"
    }
  ]
  ```

- **GET /heroes/:id** - Get a specific hero with their powers
  ```json
  {
    "id": 1,
    "name": "Kamala Khan",
    "super_name": "Ms. Marvel",
    "hero_powers": [
      {
        "hero_id": 1,
        "id": 1,
        "power": {
          "description": "gives the wielder the ability to fly through the skies at supersonic speed",
          "id": 2,
          "name": "flight"
        },
        "power_id": 2,
        "strength": "Strong"
      }
    ]
  }
  ```

### Powers

- **GET /powers** - Get all powers
  ```json
  [
    {
      "description": "gives the wielder super-human strengths",
      "id": 1,
      "name": "super strength"
    }
  ]
  ```

- **GET /powers/:id** - Get a specific power
- **PATCH /powers/:id** - Update a power's description

### Hero Powers

- **POST /hero_powers** - Create a new hero-power relationship
  ```json
  {
    "strength": "Average",
    "power_id": 1,
    "hero_id": 3
  }
  ```

### Email

- **POST /send-email** - Send an email notification
  ```json
  {
    "recipient": "user@example.com",
    "subject": "Hero Update",
    "body": "A new hero has been added!"
  }
  ```

## Data Models

### Hero
- `id`: Primary key
- `name`: Hero's real name
- `super_name`: Hero's superhero name

### Power
- `id`: Primary key
- `name`: Power name
- `description`: Power description (minimum 20 characters)

### HeroPower
- `id`: Primary key
- `strength`: Power strength level ('Strong', 'Weak', 'Average')
- `hero_id`: Foreign key to Hero
- `power_id`: Foreign key to Power

## Validation Rules

- **Power description**: Must be present and at least 20 characters long
- **HeroPower strength**: Must be one of 'Strong', 'Weak', or 'Average'

## Testing

Use the provided Postman collection to test all endpoints. Import the `challenge-2-superheroes.postman_collection.json` file into Postman.

## Email Configuration

To enable email functionality, set the following environment variables:
```bash
export MAIL_USERNAME=your-email@gmail.com
export MAIL_PASSWORD=your-app-password
```

For Gmail, you'll need to use an App Password instead of your regular password.

## Support

For questions or issues, please contact:
- **Email**: sang.nguyen@example.com
- **GitHub**: Create an issue in the repository

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

---

**Note**: This API was built as part of a coding challenge to demonstrate Flask API development skills, including model relationships, validations, and RESTful design patterns.