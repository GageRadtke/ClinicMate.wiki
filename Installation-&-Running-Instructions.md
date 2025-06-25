

### This document provides comprehensive instructions for setting up and running the ClinicMate application.


# Overview


ClinicMate is a full-stack application with a React frontend and a Node.js backend. This guide will walk you through the necessary steps to get both components operational on your local machine.



# Tested Platforms
### Tested on linux & Windows 

### Repository: Pulled from GitHub 




# Prerequisites 

#### Before running the application, ensure the following software is installed on your machine: 
&nbsp; 
&nbsp; 

| Software   | Version   | Notes   |
| -------- | ------- | -----------|
| Node.js  | 22.16.0   | Required |
| NPM      | 10.9.2    | Installed with Node.js  |
| MongoDB Atlas | Latest |Local or cloud instance  |

&nbsp; 
&nbsp; 

# MongoDB Setup

ClinicMate requires a MongoDB database. You have two primary options:

Local MongoDB Instance: If you choose to run MongoDB locally, ensure it is installed and running.

MongoDB Atlas (Cloud): Create an account and set up a cluster.

Important: Regardless of your choice, you will need to configure the MONGO_URI environment variable with your MongoDB connection string. This is typically done in a .env file within the backend directory.

# JWT Secret

For authentication, the application requires a JSON Web Token (JWT) secret. You must add your own JWT_SECRET environment variable. This should also be configured in a .env file within the backend directory.

&nbsp; 
&nbsp; 

 
# Repository and Folder Structure

First, clone the ClinicMate repository from GitHub:

``` 
git clone https://github.com/your-username/ClinicMate.git
 
cd ClinicMate
``` 

Once pulled, you should have the following directory structure: 

* ClinicMate 
	* .github 
		* Workflows 
		* Node-ci.yml 
	* backend 
		* src 
			* controllers
				* appointmentController
				* authController
				* messageController
				* prescriptionController
			* middleware
				* validators
					* appointmentValidator
				* authMiddleware
				* errorHandler
			* models
				* Appointment
				* Message
				* Prescription
				* User
			* routes
				* appointmentRoutes
				* authRoutes
				* messageRoutes
				* prescriptionRoutes
			* services
				* appointmentService
			*tests
				* appointment.test
				* auth.test
				* message.test
				* prescription.test
				* utils
					* db
			* index.js
			* .gitignore
		* Dockerfile
		* Jest.config
		* Package.json
		* Temp.md
			* index
	* frontend
		* src
			* components
				* Aboutsection.jsx
				* AppointmentForm.jsx
				* Dashboard.jsx
				* HelpSection.jsx
				* MessageInbox.jsx
				* NavBar.jsx
				* NotexSection.jsx
				* NotificationSection.jsx
				* PrescriptionList.jsx
				* RecordViewer.jsx
				* ScheduleManager.jsx
				* SecureMessageForm.jsx
				* WelcomeSection.jsx
			* Context
				* Authcontext.jsx
			* Pages
				* AdminPanel.jsx
				* ContactPage.jsx
				* DoctorPage.jsx
				* LoginPage.jsx
				* PatientPage.jsx 
				* RegisterPage.jsx
			* Services
				* Api.jsx
				* Authservice.jsx
			* Tests
				* App.test.jsx
				* Components.test.jsx 
			* app.jsx
			* index.jsx
			* tailwind 
		* Public
			* index.html
			* main.css 
			* output.css
		* .gitignore
		* Jest.config
		* Package.json
		* Postcss.config
		* Tailwind.config
		* Temp.md
	* .gitignore
	* LICENSE
	* README.md 

 

# Installation Instructions

Follow these steps to install and run both the backend and frontend components.

## Backend Installation
Open your terminal or command prompt (CMD or PowerShell on Windows).

Navigate to the backend directory:

``` 
cd ClinicMate/backend 
```

Create a .env file: In the backend directory, create a new file named .env.

Add environment variables to .env:


#### Code snippet 
``` 
MONGO_URI=your_mongodb_connection_string_here
JWT_SECRET=your_secret_key_for_jwt_here
PORT=5000 # Or your desired port
```


Replace your_mongodb_connection_string_here with your actual MongoDB connection URI (e.g., from MongoDB Atlas or your local instance).
Replace your_secret_key_for_jwt_here with a strong, unique secret key for JWT authentication.


Install dependencies:
```
npm install
```
Start the backend server:
```
npm start
```
You should see output indicating the backend server has started, usually on http://localhost:5000 (or the port you specified in .env).

## Frontend Installation

Open a new terminal window. (Keep the backend terminal running).

Navigate to the frontend directory:
```
cd ClinicMate/frontend
```
Install dependencies:
```
npm install
```

Start the frontend development server:
```
npm start
```
This will typically open the application in your default web browser at http://localhost:3000/. If not, you can manually navigate there.

# Accessing the Application

Once both the backend and frontend servers are running successfully, you can access the ClinicMate application by visiting:

http://localhost:3000/

in your web browser.

# Troubleshooting

Here are solutions for common issues you might encounter during installation and running.
  

|Issue | Common Cause(s) | Solution |
| -----|-----------------|----------|
|react-scripts not found | Dependencies not fully installed or corrupted. | Run npm install again inside the frontend directory (cd ClinicMate/frontend && npm install). Ensure you have a stable internet connection. If the issue persists, try deleting node_modules and package-lock.json in the frontend directory, then run npm install again.|
| Backend crash upon npm start | Incorrect MONGO_URI or JWT_SECRET, port conflict, missing .env file. | 1. Check your .env file in the backend directory (ClinicMate/backend/.env). Ensure MONGO_URI is correct and JWT_SECRET is set. 2. Verify MongoDB is running and accessible at the specified MONGO_URI. 3. Check terminal output for specific error messages (e.g., "EADDRINUSE" indicates a port conflict; change the PORT in your .env file). 4. Ensure you have the .env file created and correctly named (not .env.txt). |
| MongoDB connection error | MongoDB instance not running, incorrect MONGO_URI, network issues, firewall. | 1. Ensure your MongoDB instance is running. If using a local MongoDB, start the service. If using MongoDB Atlas, verify your cluster is active. 2. Double-check your MONGO_URI in the backend/.env file for typos or incorrect credentials. 3. Verify network connectivity to your MongoDB instance. For Atlas, ensure your IP address is whitelisted in the network access settings. 4. Temporarily disable your firewall if it's blocking the connection (for testing purposes only). |
| Frontend fails to compile | Missing or corrupted frontend dependencies, syntax errors in code. | 1. Run npm install again inside the frontend directory. 2. Check your terminal for specific compilation errors. These messages often point to a specific file and line number. 3. If you have made recent code changes, review them for any syntax errors. 4. Clear the React cache by deleting the node_modules and package-lock.json files in the frontend directory and then running npm install followed by npm start. |
| Application not loading in browser after both servers start (blank page/connection refused) | Incorrect URLs, servers not actually running, firewall. | 1. Verify both backend and frontend servers are indeed running by checking their respective terminal outputs for "listening on port..." messages. 2. Ensure you are visiting the correct URL: http://localhost:3000/. 3. Check your browser's developer console (F12) for any network errors or console logs that might indicate a problem. 4. Temporarily disable your firewall if it's potentially blocking the connection (for testing purposes). |
| npm command not found | Node.js/NPM not installed or not in PATH.| Verify Node.js and NPM are installed by running node -v and npm -v in your terminal. If they are not found, re-install Node.js from [nodejs.org](https://nodejs.org/). Ensure the installation adds Node.js to your system's PATH environment variable. You may need to restart your terminal or computer after installation. |
| Inability to connect to GitHub (during git clone) | Network issues, incorrect repository URL, SSH key issues. | 1. Check your internet connection. 2. Verify the GitHub repository URL is correct. 3. If using SSH, ensure your SSH keys are set up correctly and added to your GitHub account. Try cloning with HTTPS instead if you suspect an SSH issue. |

