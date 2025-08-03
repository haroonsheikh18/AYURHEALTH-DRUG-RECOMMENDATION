Ayurvedic Drug Recommendation System

Project Description
The Ayurvedic Drug Recommendation System is a web-based application designed to help patients find suitable Ayurvedic medicines based on their medical parameters. The system utilizes machine learning techniques, specifically supervised learning, to predict and recommend appropriate medicines. It is developed using Microsoft technologies, including Visual Studio, SQL Server, C#, and C++, and runs as a browser-based application.

Technology Stack
Frontend
- HTML, CSS, JavaScript
- jQuery, Bootstrap
- C#

Backend
- C++

Database
- Microsoft SQL Server

IDE
- Microsoft Visual Studio Code


Installation and Setup Instructions
1. Clone the Repository:
   git clone https://github.com/your-username/ayurvedic-drug-recommendation.git
   cd ayurvedic-drug-recommendation
2. Database Setup:
   - Create a new database in Microsoft SQL Server (e.g., ayurvedic_db).
   - Import the provided SQL file (ayurvedic_db.sql) into the created database.
3. Configuration:
   - Open config.cs in the project folder and update the database credentials:
     string connectionString = "Server=localhost;Database=ayurvedic_db;User Id=root;Password=yourpassword;";
4. Run the Project:
   - Open the project in Microsoft Visual Studio Code.
   - Compile and run the application.
   - Access the project via http://localhost/ayurvedic-drug-recommendation/ in your web browser.

Users and Modules
Users
1. Administrator - Manages the entire application.
2. Member (Patient) - A registered user seeking Ayurvedic medicine recommendations.
3. Visitor - An unregistered user who can browse general information.

Admin Modules
1. Login - Admin authentication using ID and password.
2. Add Cities - Admin can add new cities.
3. New Members Module - View newly registered users and their profiles.
4. Existing Users - View existing doctors and their profiles.
5. Prediction Module - The core module where the system finds suitable medicines based on patient parameters using supervised learning techniques.
    - Training the Datasets
    - Building Model (ML)
    - Model Evaluation (Confusion Matrix)
    - Selecting Best Model
    - Result Analysis
6. ML Model Results - Displays results from machine learning predictions.
7. Update Password - Allows admin to change their password.
8. Logout - Securely logs out of the system.

Member (Patient) Modules
1. Registration Module - Allows users to create an account.
2. Login Module - Registered users can log in using their credentials.
3. Input Module - Users input medical parameters for Ayurvedic medicine prediction.
4. Prediction Module - The core functionality where the system recommends medicines using a Naïve Bayes algorithm.
5. Update Password - Users can update their password.
6. Logout - Securely logs out of the system.

Visitor Modules
1. Home Page - General information about the system.
2. About Us Page - Provides background and objectives of the system.
3. Contact Us - Allows visitors to get in touch with the system administrators.

