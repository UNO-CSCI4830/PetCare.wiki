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
* Team members should pull the most current version of the app.py file from GitHub/test-backend/backend
* AWS RDS connection details are configured within the app.py file

## Testing Your Connection
* To verify your connection to the AWS RDS database is working properly:
  * Navigate to the backend directory:  `cd path/to/PetCare/backend`
  * Run the Flask application:  `python app.py`
  * Visit the database connection test endpoint in your browser:  `http://localhost:5001/users/test-db-connection`
  * If successful, you should see:  `{"message":"Connected to AWS RDS database successfully!","status":"success"}`
  * You can also view the mock user data at:  `http://localhost:5001/users`

## Current Implementation Status
At this stage, the database schema has been fully implemented on AWS RDS. The API endpoints are structured but currently return mock data. For example, the users endpoint returns pre-defined sample data rather than querying the database.

## Future Work
The next development phases will include:
* Implementing database queries to add initial data to the tables
* Modifying API endpoints to query the database instead of returning mock data
* Building out functionality for all planned features (pet tracking, medication management, etc.)

## Troubleshooting
If you encounter connection issues:
* Ensure you've installed required packages:  `python -m pip install flask flask-mysqldb`
* Verify your Python environment is correctly configured
* Be sure that you've pulled the most current version of the app.py file from GitHub/test-backend/backend