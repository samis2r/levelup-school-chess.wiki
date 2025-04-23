

# System Architecture Overview

![levelup_architecture (1)](https://github.com/user-attachments/assets/16f13201-8485-4fb4-85ff-ec7946d22f82)


## Client Layer
The **Client Layer** is responsible for all the user-facing interfaces that allow interaction with the application. This layer supports both desktop and mobile browsers, providing a seamless experience across devices. Users, including Guests, Trainers, and Admins, access different features of the system, such as viewing organizational information, browsing the gallery and events, submitting registration forms, and receiving notifications.

## Access Layer
The **Access Layer** acts as a bridge between the Client Layer and the Service Layer. It handles incoming requests from the client side, ensures secure data transmission, enforces access control rules, and directs requests to the appropriate services in the Service Layer. This layer supports multiple devices and platforms, ensuring compatibility with popular browsers like Chrome and Edge.

## Service Layer
The **Service Layer** contains the core business logic of the application. It processes requests from the Access Layer, interacts with the Database Layer for data storage and retrieval, and performs essential functions for the application. Below are the key features and **Use Cases** handled within this layer:

1. **View Organization Information**  
   Allows users (especially Guests) to access and view basic information about the organization, including its mission, objectives, and contact details.

2. **Browse Gallery and Events**  
   Enables users to explore the gallery of images and view upcoming or past events organized by the nonprofit.

3. **Submit Student Registration**  
   Handles the process of submitting student registration forms, validating the data, and saving it to the database for further processing.

4. **User Authentication and Login**  
   Manages user login and authentication, ensuring secure access for Trainers and Admins via their credentials.

5. **Track and Manage Attendance**  
   Allows Trainers to record and manage student attendance for each session, ensuring accurate logs for every lesson.

6. **Search and Access Lesson Materials**  
   Lets Trainers search and filter through lesson plans, presentations, and other teaching materials.

7. **View Notifications**  
   Allows Trainers and Admins to view system notifications, alerts, and updates regarding lessons or organization-related events.

8. **Manage Trainer and Student Accounts**  
   Enables Admins to add, update, or remove Trainer and Student accounts, keeping the system up-to-date with the current members.

9. **Manage Lesson Materials**  
   Provides tools for Admins and Trainers to add, update, and organize lesson materials, such as slides, notes, and resources.

10. **Manage Gallery and Events**  
   Admins can update and manage the gallery of images and events, ensuring the website reflects the latest organizational activities and visual content.

11. **Send Notifications**  
   Admins can send notifications to Trainers and Students to inform them about new events, updates, or important reminders.

12. **Review and Manage Student Registrations**  
   Admins can view, approve, or reject student registration forms submitted through the site, ensuring proper enrollment for the chess programs.

## Database Layer
The **Database Layer** is responsible for the storage and retrieval of all the data necessary for the application. Firebase serves as the database solution, handling user data, student registrations, attendance records, lesson materials, and event information. The Service Layer interacts with this layer to perform operations such as storing new entries, retrieving data for display, and updating existing information.

