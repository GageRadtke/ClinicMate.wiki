Platform: Tested on linux & Windows 

Repository: Pulled from GitHub 

 

Prerequisites 

Before running the application, ensure the following software is installed on your machine: 

| Software   | Version   | Notes   |
| -------- | ------- | -----------|
| Node.js  | 22.16.0   | Required |
| NPM      | 10.9.2    | Installed with Node.js  |
| MongoDB Atlas | Latest |Local or cloud instance  |
	


**MongoDB connection additional MongoDB setup is required** 
** You will also need to add your own JWT_SECRET

 

    Folder Structure 

Once pulled, you should have the following directory structure: 

ClinicMate 

    .github 

    Workflows 

    Node-ci.yml 

    backend 

    src 

    controllers 

    appointmentController 

    authController 

    messageController 

    prescriptionController 

    middleware 

    validators 

    appointmentValidator 

    authMiddleware 

    errorHandler 

    models 

    Appointment 

    Message 

    Prescription 

    User 

    routes 

    appointmentRoutes 

    authRoutes 

    messageRoutes 

    prescriptionRoutes 

    services 

    appointmentService 

    tests 

    appointment.test 

    auth.test 

    message.test 

    prescription.test 

    utils 

    db 

    index 

    node_modules (after install) 

    [node_modules 324 items] 

    .gitignore 

    Dockerfile 

    Jest.config 

    Package.json 

    Package-lock.json 

    Temp.md 

    index 

    frontend 

    src 

    components 

    Aboutsection.jsx 

    AppointmentForm.jsx 

    Dashboard.jsx 

    HelpSection.jsx 

    MessageInbox.jsx 

    NavBar.jsx 

    NotexSection.jsx 

    NotificationSection.jsx 

    PrescriptionList.jsx 

    RecrodViewer.jsx 

    ScheduleManager.jsx 

    SecureMessageForm.jsx 

    WelcomeSection.jsx 

    Context 

    Authcontext.jsx 

    Pages 

    AdminPanel.jsx 

    ContactPage.jsx 

    DoctorPage.jsx 

    LoginPage.jsx 

    PatientPage.jsx 

    RegisterPage.jsx 

    Services 

    Api.jsx 

    Authservice.jsx 

    Tests 

    App.test.jsx 

    Components.test.jsx 

    app.jsx 

    index.jsx 

    tailwind 

    Node_modules (after install) 

    [node modules 916 items] 

    Public 

    index 

    main 

    output 

    .gitignore 

    Jest.config 

    Package.json 

     Postcss.config 

    Tailwind.config 

    Temp.md 

    .gitignore 

    Firebase.json 

    LICENSE 

    README.md 

 

Installation Instructions 

Backend Installation 

    Open CMD or PowerShell and navigate to backend directory: 

    Install dependencies: 

npm install 

npm start

 

Frontend Installation 

    Open another terminal window. Navigate to frontend directory: 

    Install dependencies: 

npm install 

npm start

 


Accessing the Application 

Once both servers are running: 

    Visit: http://localhost:3000/ 


 
Troubleshooting
  
| Issue   | Solution  | 

| React-scripts not found | Run npm install again inside /frontend |  

| Backend crash  | Check MONGO_URI  | 

|MongoDB connection error | Ensure MongoDB instance is running and accessible | 

| Frontend fails to compile  | Run npm install again to ensure dependencies are correctly installed 
