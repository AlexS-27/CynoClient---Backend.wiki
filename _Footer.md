Author: Development Team (Niels D., Kilian T., Alexandre R., Alex K.)

🎯 Project Objective
CynoClient is a professional backend solution designed for dog trainers to manage their business. This initial release establishes a robust RESTful API to handle clients, animals, training locations, and service tracking.

🛠 Technical Architecture
Runtime: Node.js (v22.18.0)

Framework: Express.js

Database: MySQL

Documentation: Swagger / OpenAPI 3.0

Communication: JSON (Application/JSON)

🚀 Key Features & API Endpoints
1. Client Management (/clients)
Comprehensive management of dog owners.

CRUD Operations: Create, Read, Update, and Delete clients.

Smart Filtering: Search by last_name, first_name, or gender.

Relational Data: Dedicated endpoint /clients/with-dogs to fetch owners with their associated pets in a single request.

2. Canine Registry (/dogs)
Detailed database for tracking dogs.

Properties: Tracks name, sex, birthdate, breed, and ownership.

Filtering: Filter dogs by name or by client_id (owner).

3. Location Tracking (/locations)
Management of training sites.

Geographic Data: Stores names, postal codes, toponyms, and canton codes.

Efficiency: Integrated filtering by canton and postal code for regional planning.

4. Service & Appointment Logging (/services)
The core business logic for sessions.

Scheduling: Links a dog to a location with a specific date and duration.

Tracking: Ability to filter services by date to generate daily or weekly schedules.

5. Global Search (/global)
Universal Fetch: Endpoint / to retrieve all data across all tables for dashboard overviews.

ID Lookup: /{id} endpoint to find a specific record across the entire system.

📋 Implementation Criteria & Code Standards
🛡 Security & Validation
SQL Injection Prevention: All database interactions use prepared statements (? placeholders).

Input Sanitization: Middleware express.json() ensures proper parsing of request bodies.

Error Handling: A centralized error-handling middleware manages HTTP status codes (404 for not found, 400 for bad requests, 500 for server errors).

📖 API Documentation
Swagger UI: Automatically generated documentation at /api-docs.

Interactive Sandbox: Every endpoint includes a "Try it out" feature with pre-defined schemas for PUT and POST requests.

Constraint Visibility: Enums (e.g., Gender: M, F, O) and required fields are explicitly defined in the OpenAPI schema.

⚙ Database Connectivity
Pool Management: Dynamic connection and disconnection logic to optimize database resources.

Dynamic Queries: WHERE 1=1 logic in models allows for flexible, multi-parameter filtering without breaking SQL syntax.

📦 How to Start
Environment: Ensure MySQL is running and the schema is imported.

Install: npm install

Launch: npm run dev (uses nodemon for development).

Verify: Visit http://localhost:3000/api-docs to view the full specification.