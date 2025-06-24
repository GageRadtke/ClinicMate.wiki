# Platform: 
### Tested on linux & Windows 

### Repository: Pulled from GitHub 
&nbsp; 
&nbsp; 
 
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

** MongoDB connection additional MongoDB setup is required** 

&nbsp; 

** You will also need to add your own JWT_SECRET** 

&nbsp; 
&nbsp; 
&nbsp; 
 
# Folder Structure 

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

 

Installation Instructions 

Backend Installation:
* 1 Open CMD or PowerShell
* 2 navigate to backend directory 
* 3 Install dependencies 
* 4```npm install``` 
* 5```npm start```

 

Frontend Installation:
* 1 Open another terminal window. 
* 2 Navigate to frontend directory
* 3 Install dependencies 
* 4```npm install```
*5```npm start```

 


# Accessing the Application 
Once both servers are running: 
Visit: ```http://localhost:3000/``` In Browser


 
# Troubleshooting
  
| Issue   | Solution  | 
| ------- | -----------|
| React-scripts not found | Run npm install again inside /frontend |  
| Backend crash  | Check MONGO_URI  | 
|MongoDB connection error | Ensure MongoDB instance is running and accessible | 
| Frontend fails to compile  | Run npm install again to ensure dependencies are correctly installed | 