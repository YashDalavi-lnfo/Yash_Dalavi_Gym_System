🏋️ Gym Management System (Infosys Springboard Project)
This is a full-stack web application for a Gym Management System, developed as part of the Infosys Springboard Internship. It features a secure, role-based user system and foundational modules for member management, project tracking, and user engagement.

✨ Key Features
Secure User Authentication: JWT-based login and registration with bcrypt password hashing.

Role-Based Access Control (RBAC): Distinct permissions for 'admin' and 'member' roles.

Admin Dashboard: An admin-only "Members" page to view all registered users in the system.

Brag Board: A feature for users to create and view their own projects or accomplishments.

Shout-out System: An engagement feature allowing users to send public messages, tag others, upload images, and add comments.

Modern UI: A responsive frontend built with React, styled using a combination of Material-UI and Tailwind CSS.

🛠️ Technology Stack
Backend
Python

FastAPI: For building the high-performance API.

SQLAlchemy: As the ORM to communicate with the database.

SQLite: As the lightweight, file-based database for development.

PyJWT & bcrypt: For handling secure token generation and password hashing.

Uvicorn: As the ASGI server to run the application.

Frontend
React.js: For building the component-based user interface.

React Router: For handling client-side page navigation.

Material-UI (MUI): Used for professional, pre-built UI components like forms and buttons.

Tailwind CSS: Used for styling the main dashboard layout.

Axios: For making API calls from the frontend to the backend.

🚀 Getting Started
To run this project locally, you will need to have Python and Node.js installed on your machine.

Backend Setup
Navigate to the backend directory:

Bash

cd backend
Create and activate a virtual environment:

Bash

py -m venv venv
venv\Scripts\activate
Install the required Python packages (If you don't have a requirements.txt file, you can create one first with pip freeze > requirements.txt):

Bash

pip install -r requirements.txt
Start the backend server:

Bash

uvicorn main:app --reload
The backend will be running at http://localhost:8000.

Frontend Setup
Open a new terminal and navigate to the frontend directory:

Bash

cd frontend
Install the required Node.js packages:

Bash

npm install
Start the frontend application:

Bash

npm start
The frontend will open in your browser at http://localhost:3000.
