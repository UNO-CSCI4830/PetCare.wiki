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
The database schema has been fully implemented on AWS RDS with test data. Most API endpoints are now fully functional with database integration, with the exception of pet sharing functionality, which is planned for future development. Some endpoints may require additional testing and refinement:

1. **Users API (users.py)**:
   * Full CRUD operations implemented (Create, Read, Update, Delete)
   * GET [`http://localhost:5001/users`](http://localhost:5001/users) - Retrieves all users from the database
   * GET `http://localhost:5001/users/{id}` - Retrieves a specific user by ID (e.g., [`http://localhost:5001/users/1`](http://localhost:5001/users/1))
   * POST `http://localhost:5001/users` - Creates a new user
   * POST `http://localhost:5001/users/login` - Authenticates a user using email and password (returns user details if valid, error if invalid)
   * PUT `http://localhost:5001/users/{id}` - Updates an existing user
   * DELETE `http://localhost:5001/users/{id}` - Deletes a user

2. **Pets API (pets.py)**:
   * Full CRUD operations implemented with pet-owner relationships
   * GET [`http://localhost:5001/pets`](http://localhost:5001/pets) - Retrieves all pets from the database
   * GET `http://localhost:5001/pets/{id}` - Retrieves a specific pet with owner information (e.g., [`http://localhost:5001/pets/1`](http://localhost:5001/pets/1))
   * GET `http://localhost:5001/pets/user/{id}` - Retrieves all pets owned by a specific user (e.g., [`http://localhost:5001/pets/user/1`](http://localhost:5001/pets/user/1))
   * POST `http://localhost:5001/pets` - Creates a new pet with ownership
   * PUT `http://localhost:5001/pets/{id}` - Updates an existing pet
   * DELETE `http://localhost:5001/pets/{id}` - Deletes a pet

3. **Activities API (activities.py)**:
   * Full CRUD operations implemented
   * GET [`http://localhost:5001/activities`](http://localhost:5001/activities) - Retrieves all activities from the database
   * GET `http://localhost:5001/activities/{id}` - Retrieves a specific activity by ID (e.g., [`http://localhost:5001/activities/1`](http://localhost:5001/activities/1))
   * POST `http://localhost:5001/activities` - Creates a new activity
   * PUT `http://localhost:5001/activities/{id}` - Updates an existing activity
   * DELETE `http://localhost:5001/activities/{id}` - Deletes an activity

4. **Appointments API (appointments.py)**:
   * Full CRUD operations implemented
   * GET [`http://localhost:5001/appointments`](http://localhost:5001/appointments) - Retrieves all appointments from the database
   * GET `http://localhost:5001/appointments/{id}` - Retrieves a specific appointment by ID (e.g., [`http://localhost:5001/appointments/1`](http://localhost:5001/appointments/1))
   * POST `http://localhost:5001/appointments` - Creates a new appointment
   * PUT `http://localhost:5001/appointments/{id}` - Updates an existing appointment
   * DELETE `http://localhost:5001/appointments/{id}` - Deletes an appointment

5. **Vaccinations API (vaccinations.py)**:
   * Full CRUD operations implemented
   * GET [`http://localhost:5001/vaccinations`](http://localhost:5001/vaccinations) - Retrieves all vaccination records from the database
   * GET `http://localhost:5001/vaccinations/{id}` - Retrieves a specific vaccination by ID (e.g., [`http://localhost:5001/vaccinations/1`](http://localhost:5001/vaccinations/1))
   * GET `http://localhost:5001/vaccinations/pet/{id}` - Retrieves all vaccinations for a specific pet (e.g., `http://localhost:5001/vaccinations/pet/1`)
   * POST `http://localhost:5001/vaccinations` - Creates a new vaccination record
   * PUT `http://localhost:5001/vaccinations/{id}` - Updates an existing vaccination record
   * DELETE `http://localhost:5001/vaccinations/{id}` - Deletes a vaccination record

6. **Medications API (medications.py)**:
   * Full CRUD operations implemented
   * GET [`http://localhost:5001/medications`](http://localhost:5001/medications) - Retrieves all medication records from the database
   * GET `http://localhost:5001/medications/{id}` - Retrieves a specific medication by ID (e.g., [`http://localhost:5001/medications/1`](http://localhost:5001/medications/1))
   * GET `http://localhost:5001/medications/pet/{id}` - Retrieves all medications for a specific pet (e.g., `http://localhost:5001/medications/pet/1`)
   * POST `http://localhost:5001/medications` - Creates a new medication record
   * PUT `http://localhost:5001/medications/{id}` - Updates an existing medication record
   * DELETE `http://localhost:5001/medications/{id}` - Deletes a medication record

7. **Diet Logs API (diets.py)**:
   * Full CRUD operations implemented
   * GET `http://localhost:5001/diets` - Retrieves all diet logs from the database
   * GET `http://localhost:5001/diets/{id}` - Retrieves a specific diet log (e.g., `http://localhost:5001/diets/1`)
   * GET `http://localhost:5001/diets/pet/{id}` - Retrieves all diet logs for a specific pet (e.g., `http://localhost:5001/diets/pet/1`)
   * POST `http://localhost:5001/diets` - Creates a new diet log
   * PUT `http://localhost:5001/diets/{id}` - Updates an existing diet log
   * DELETE `http://localhost:5001/diets/{id}` - Deletes a diet log

8. **Resources API (resources.py)**:
   * Basic operations implemented
   * GET `http://localhost:5001/resources` - Retrieves all resources
   * POST `http://localhost:5001/resources` - Creates a new resource

9. **Contacts API (contacts.py)**:
   * Basic operations implemented
   * GET `http://localhost:5001/contacts` - Retrieves all contacts from the database
   * POST `http://localhost:5001/contacts` - Creates a new contact
   * PUT `http://localhost:5001/contacts/{id}` - Updates a contact
   * DELETE `http://localhost:5001/contacts/{id}` - Deletes a contact

10. **Notifications API (notifications.py)**:
     * Basic operations implemented
     * Base URL: `http://localhost:5001/notifications`
     * GET `http://localhost:5001/notifications?user_id={id}` - Retrieves all notifications for a specific user (e.g.,[`http://localhost:5001/notifications?user_id=1`](http://localhost:5001/notifications?user_id=1))
     * POST `http://localhost:5001/notifications` - Creates a new notification
     * PATCH `http://localhost:5001/notifications/{id}/read` - Marks a specific notification as read
     * DELETE `http://localhost:5001/notifications/{id}` - Deletes a specific notification

## Image Serving for Pet Profiles

### Implementation Details
* Images are stored in `backend/static/pet_images/`
* Accessible via `/pet_images/{filename}` endpoint
* Each pet object now includes a `profile_picture_url` field in API responses

### Frontend Usage
* Use `profile_picture_url` directly in image src attributes
* Example: `<img src={pet.profile_picture_url} alt={pet.name} />`

## Future Work
The next development phases will include:
* Finalizing remaining endpoints and frontend integration, with a focus on testing and interface functionality
* Building out functionality for all planned features (pet tracking, medication management, etc.)
* Enhancing relationship handling between different entities

## Troubleshooting
If you encounter connection issues:
* Ensure you've installed required packages: `python -m pip install flask flask-mysqldb`
* Verify your Python environment is correctly configured
* Be sure that you've pulled the most current version from the test-backend branch