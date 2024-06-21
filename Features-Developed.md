## Features
### 1 - Sign-Up Email for Students
#### User Story:
As an administrator, I want to send a sign-up email to each student so they can register themselves on the system.
#### Status:
[DEVELOPED] [MOCKED]
#### Description:
The system currently does not send the actual sign-up key to the student's email. Instead, the sign-up key is mocked with a standard value: "TOKEN_587".

### 2 - Import data from SIGAA
#### User Story:
As an administrator, I want to import data from SIGAA so that the system will have the current classes of the semester and the students emails.
#### Status:
[DEVELOPED] [MOCKED]
#### Description:
The system imports the json data from the path: db/data.

### 3 - Update data from SIGAA
#### User Story:
As an administrator, I want to update data from SIGAA so that the system will have the current classes of the semester and the students emails.
#### Status:
[DEVELOPED] [MOCKED]
#### Description:
The system imports the json data from the path: db/data.

### 4 - User Registration
#### User Story:
As a user, I want to register in the system using my registration key so that I can access the system.
#### Status:
[DEVELOPED]
#### Description:
Users can register themselves using the '/create' page.

### 5 - Password Changing
#### User Story:
As a user, I want to change my password so that I can access the system with a new password.
#### Status:
[DEVELOPED]
#### Description:
Users can change their password by logging in and using the '/redefine_password' page.

### 6 - Viewing Forms to Respond
#### User Story:
As a student, I want to view forms from the classes I am enrolled in, so that I can choose which one to respond.
#### Status:
[DEVELOPED]
#### Description:
Users view wich forms they are able to responde by logging in and using the '/evaluations' page.

### 7 - Accessing the System
#### User Story:
As a user, I want to access the system using either my email and a previously registered password, so that I can use the system.
#### Status:
[DEVELOPED]
#### Description:
Users can log in on the system using the '/login' page.

### 8 - Creating Evaluation Forms
#### User Story:
As an administrator, I want to create a form based on a template for selected classes, in order to assess the performance of classes.
#### Status:
[DEVELOPED]
#### Description:
An administrator can send a form on the '/manager' page and se the results of the '/manager' or in the '/evaluations' page.