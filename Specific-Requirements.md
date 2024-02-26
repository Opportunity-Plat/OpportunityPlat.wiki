## External Interfaces

**User Registration Form**
* Description of purpose: Allows new users to create an account.
* Source of input or destination of output: Input from users. 
* Valid range, accuracy, and/or tolerance: Email (valid email format), Birthdate (18+) Password (at least 8 characters long).
* Units of measure: N/A
* Timing: User-triggered.
* Relationships to other inputs/outputs: Related to user authentication.
* Screen formats/organization: Form fields for Name, Email, Birthdate, Title, Graduation Year, University, and Password.
* Window formats/organization: N/A
* Data formats: Name (text), Email  (text), Birthdate (date), Title (text), Graduation Year (date), University (text), and Password (text).
* End messages: Successful confirmation or error messages.

**User Login Form**
* Description of purpose: Allows registered users to access their accounts.
* Source of input or destination of output: Input from users.
* Valid range, accuracy, and/or tolerance: Email (valid email format), Password (at least 8 characters long).
* Units of measure: N/A
* Timing: User-triggered.
* Relationships to other inputs/outputs: Related to the user authentication.
* Screen formats/organization: Form fields for an Email and Password.
* Window formats/organization: N/A
* Data formats: Email address (text), Password (text).
* Command formats: N/A
* End messages: Successful Login or error messages.


## Functional requirements
* Landing page with options menu.
* Register users (Graduate or Career Director).
* Assign roles to users.
* Users login.
* Users must have access to different menus based on their roles.
* Search mechanism with filters.
* Show current trends in the workplace.
* Users can consult inquiries.
* Show the database through a dashboard.
* Companies must be able to insert job opportunities.
* Companies should be able to define the skills and education needed for a job.
* Show the careers and skills that current companies are looking for.
* Carrer directors are the only ones who will be able to access the control panel.
* Carrer directors are the only ones who will be able to observe data analysis. 
* Graduates will be able to see their opportunities in the labor market.
* The system must display current trends in education.
* Graduates can upload their resumes.
* Career directors can track the progress of graduates in their job search.
* Graduates can receive notifications about job opportunities that match their skills and interests.
* Graduates can update their skills and qualifications on their profiles.
* Career directors can provide feedback and recommendations to graduates for improving their job search.

**Note:** For more information please go to the [dashboard board](https://github.com/orgs/Opportunity-Plat/projects/1/views/1) 

## Usability Requirements
* The platform should have an intuitive interface for easy navigation.
* The platform should be accessible on multiple devices.
* Users should be able to easily register and create an account.
* Users should be able to customize their profiles according to their preferences.
* The search mechanism should be fast and efficient.

## Performance Requirements
* The platform should support a minimum of 250 simultaneous users during peak hours.
* Response times for user interactions should be less than 1 second.
* The system should be able to process at least 100 search queries per minute.
* The platform should be able to handle up to 200 user registrations per day.
* Response times for generating reports should be less than 20 seconds.
* Response times for loading dashboard data should be less than 10 seconds.

## Logical database requirements
* The database should store user information such as name, email, birthdate, title, graduation year, university, and role.
* Based on their role, the database should store additional information about a user. Graduates (Skill, work experience, any other education) - Career director (Experience, last syllabus edition date).
* Job postings should be stored in the database, including details such as job title, description, required skills, and company information.
* User access rights and roles should be stored in the database to control access to different parts of the platform.
* The database should store historical data for reporting purposes.

## Design constraints
The process should keep in mind the [Magneto](https://www.magneto365.com/es) identity. 