# AWS RDS Database Setup

## Overview
* Database Type: MySQL on AWS RDS
* Purpose: Shared database for the PetCare application
* Region: us-east-2
* Created: 03-22-25

## Database Schema
* Relational schema designed to support pet management functionality
* Key tables include:
   * **users** - Stores user account information
   * **pets** - Stores pet profiles and details
   * **pet_ownership** - Manages relationships between pets and owners, allowing for primary and secondary ownership
   * **pet_sharing** - Enables sharing of pet information with other owners as well as more limited sharing with external providers
   * **vaccinations** - Tracks pet vaccination history
   * **medications** - Tracks pet medication schedules
   * **diet_logs** - Records feeding information
   * **activity_logs** - Tracks pet activities
   * **appointments** - Manages pet-related appointments
   * **contacts** - Stores information about veterinarians, groomers, pet-sitters, trainers, and other service providers
* For a complete visualization of table relationships, refer to the ER diagram in the project repository

## Connection Information
* Host: petcare-db.cbyc0go6qmwd.us-east-2.rds.amazonaws.com
* Port: 3306
* Database Name: petcare_database

## Connecting to the Database
* Team members should pull the most current version from the test-backend branch
* AWS RDS connection details are already configured within the app.py file

## Testing Your Connection
* To verify your connection to the AWS RDS database is working properly:
   * Navigate to the backend directory: `cd path/to/PetCare/backend`
   * Run the Flask application: `python app.py`
   * Visit the database connection test endpoint in your browser: `http://localhost:5001/users/test-db-connection`
   * If successful, you should see: `{"message":"Connected to AWS RDS database successfully!","status":"success"}`
   * You can view actual user data from the database at: `http://localhost:5001/users`
   * You can view actual pet data from the database at: `http://localhost:5001/pets`

## Current Implementation Status
The database schema has been fully implemented on AWS RDS with test data. Two API endpoints are now fully functional with database integration:

1. **Users API (users.py)**:
   * Full CRUD operations implemented (Create, Read, Update, Delete)
   * GET `/users` - Retrieves all users from the database
   * GET `/users/{id}` - Retrieves a specific user by ID
   * POST `/users` - Creates a new user
   * PUT `/users/{id}` - Updates an existing user
   * DELETE `/users/{id}` - Deletes a user

2. **Pets API (pets.py)**:
   * Full CRUD operations implemented with pet-owner relationships
   * GET `/pets` - Retrieves all pets from the database
   * GET `/pets/{id}` - Retrieves a specific pet with owner information
   * GET `/pets/user/{id}` - Retrieves all pets owned by a specific user
   * POST `/pets` - Creates a new pet with ownership
   * PUT `/pets/{id}` - Updates an existing pet
   * DELETE `/pets/{id}` - Deletes a pet

All other API endpoints are structured but still need to be connected to the database.

## Future Work
The next development phases will include:
* Implementing database connectivity for remaining API endpoints
* Building out functionality for all planned features (pet tracking, medication management, etc.)
* Enhancing relationship handling between different entities

## Troubleshooting
If you encounter connection issues:
* Ensure you've installed required packages: `python -m pip install flask flask-mysqldb`
* Verify your Python environment is correctly configured
* Be sure that you've pulled the most current version from the test-backend branch