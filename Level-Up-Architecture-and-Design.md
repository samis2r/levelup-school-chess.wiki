

# System Architecture Overview

![levelup_architecture (1)](https://github.com/user-attachments/assets/16f13201-8485-4fb4-85ff-ec7946d22f82)


## Client Layer
The **Client Layer** is responsible for all the user-facing interfaces that allow interaction with the application. This layer supports both desktop and mobile browsers, providing a seamless experience across devices. Users, including Guests, Trainers, and Admins, access different features of the system, such as viewing organizational information, browsing the gallery and events, submitting registration forms, and receiving notifications.

## Access Layer
The **Access Layer** acts as a bridge between the Client Layer and the Service Layer. It handles incoming requests from the client side, ensures secure data transmission, enforces access control rules, and directs requests to the appropriate services in the Service Layer. This layer supports multiple devices and platforms, ensuring compatibility with popular browsers like Chrome and Edge.





# Database Design

This section describes the structure of the Firestore database used in the Chess Club Management Web Application. Each collection contains documents with specific fields and relationships, designed to support the needs of trainers, admins, students, and schools.


![Screenshot (47)](https://github.com/user-attachments/assets/3cd7a87b-ffd5-4fc9-ab8b-4b4e4de1967a)


---

## Users Collection
The `users` collection stores information about all application users, including trainers and admins. Each document represents a single user.

**Fields:**
- `user_id` (number): Unique identifier for the user.
- `name` (string): Full name of the user.
- `email` (string): User's email address.
- `password_hash` (string): Hashed version of the user's password.
- `role` (string): Defines user role – either 'trainer' or 'admin'.
- `assigned_groups_id` (array of references): References to student groups the trainer is responsible for.
- `created_at` (timestamp): Account creation time.

---

## Schools Collection
The `schools` collection holds records of all schools participating in the program.

**Fields:**
- `school_id` (number): Unique identifier for the school.
- `name` (string): School name.
- `address` (string): School address.
- `contact_person` (string): Name of the contact person at the school.
- `phone` (string): Contact phone number.

---

## StudentGroups Collection
The `student_groups` collection represents groups of students assigned to a specific trainer.

**Fields:**
- `group_id` (string): Unique identifier for the group.
- `school_id` (reference): Reference to the school the group belongs to.
- `trainer_id` (reference): Reference to the trainer responsible for the group.
- `group_name` (string): Name of the student group.
- `studentsId` (array): Array of student IDs belonging to this group.

---

## Students Collection
The `students` collection stores data about individual students.

**Fields:**
- `student_id` (number): Unique identifier for the student.
- `name` (string): Full name of the student.
- `group_id` (reference): Reference to the student group.
- `school_id` (reference): Reference to the student's school.
- `parent_contact` (string): Contact information for the student's parent or guardian.

---

## Lessons Collection
The `lessons` collection records the details of each lesson conducted.

**Fields:**
- `lesson_id` (number): Unique identifier for the lesson.
- `group_id` (string): Reference to the student group.
- `trainer_id` (string): ID of the trainer who led the lesson.
- `date` (timestamp): Date and time the lesson took place.
- `topic` (string): Lesson topic.
- `materials_id` (array of references): IDs of learning materials used in the lesson.

---

## LearningMaterials Collection
The `learning_materials` collection contains educational content used in lessons.

**Fields:**
- `material_id` (number): Unique identifier for the material.
- `title` (string): Title of the material.
- `file_url` (string): URL linking to the uploaded file.
- `uploaded_at` (timestamp): Time the material was uploaded.
- `type` (string): Material type – e.g., "presentation", "worksheet".

---

## RegistrationForms Collection
The `registration_forms` collection stores registration submissions from parents or guardians.

**Fields:**
- `form_id` (number): Unique identifier for the form.
- `student_name` (string): Name of the student.
- `parent_contact` (string): Parent or guardian contact information.
- `student_school` (string): Name of the school the student attends.
- `submitted_at` (timestamp): Submission time of the form.
- `status` (string): Current status of the form – e.g., "pending", "approved".

---

## Events Collection
The `events` collection logs information about upcoming or past events.

**Fields:**
- `event_id` (number): Unique identifier for the event.
- `title` (string): Title of the event.
- `description` (string): Description of the event.
- `date` (timestamp): Date of the event.

---

## Notifications Collection
The `notifications` collection tracks alerts sent to users.

**Fields:**
- `notification_id` (number): Unique identifier for the notification.
- `recipient_id` (reference): Reference to the recipient user.
- `message` (string): Notification message.
- `sent_at` (timestamp): When the notification was sent.
- `read` (boolean): Indicates whether the user has read the notification.

---

## Image Collection
The `image` collection holds metadata about gallery images.

**Fields:**
- `image_id` (number): Unique identifier for the image.
- `image_url` (string): URL to the image file.
- `description` (string): Description of the image.
- `uploaded_at` (timestamp): When the image was uploaded.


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

