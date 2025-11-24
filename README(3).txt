



?? Vehicle Service Management System (CLI)
This project is a simple Command-Line Interface (CLI) application written in Python that manages vehicle service records. It supports full CRUD operations-Create, Read, Update, and Delete-using an in-memory data store.

?? Features
1. Create Service Records
* Automatically generates unique service IDs (SVC001, SVC002, ...)
* Stores owner name, vehicle model, service description, and initial status (Pending)
2. Read Service Records
* View all existing service records
* View a specific service record by ID
3. Update Service Records
* Edit owner name, vehicle model, service description, and status
* Blank input keeps existing values
* Status is restricted to:
Pending, In Progress, Completed, Canceled
4. Delete Service Records
* Delete a service record by ID
* Includes a safety confirmation prompt
5. User-Friendly Menu System
* Main menu loop for continuous operation
* Input validation and helpful feedback messages

?? How It Works
All service records are stored in:
service_records = {}
Each record follows this structure:
{
    "owner": "John Doe",
    "model": "Toyota Camry",
    "description": "Oil change and tire rotation",
    "status": "Pending"
}
Unique service IDs are generated using:
SVC001, SVC002, SVC003, ...

? Running the Program
1. Ensure you have Python 3.x installed.
2. Save the script as service_management.py
3. Run:
python service_management.py
The main menu will appear:
1. Create New Service
2. Read All Services
3. Read Specific Service
4. Update Service
5. Delete Service
6. Exit

?? Code Entry Point
Make sure your file ends with:
if __name__ == "__main__":
    main()
(Current code uses _name_ and _main_, which should be corrected 
