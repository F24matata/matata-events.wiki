# System Design Overview

## UML Diagram
![CMPUT301UML drawio](https://github.com/user-attachments/assets/7cc373e0-583f-43f2-bd78-c1998ab24226)

## Class: User
<img width="310" alt="Screen Shot 2024-10-14 at 5 54 25 PM" src="https://github.com/user-attachments/assets/01ae17b8-a949-4fb2-b636-7f8b66550df9">

**Responsibilities:**
- Maintain user profile
- Join or leave waiting lists
- Accept or decline invitations

**Collaborators:**
- **Event**
- **Notification**
- **QR Code**

## Class: Organizer
<img width="310" alt="Screen Shot 2024-10-15 at 1 47 42 PM" src="https://github.com/user-attachments/assets/112f02a8-f639-4293-abb9-8c1f16e54bc6">

**Responsibilities:**
- Maintain facility profile
- Create and manage Events
- Maintain participant lists

**Collaborators:**
- **Event**
- **Notification**
- **QR Code**
- **Image Manager**

## Class: Administrator
<img width="342" alt="Screen Shot 2024-10-15 at 1 48 50 PM" src="https://github.com/user-attachments/assets/eaa31f13-c312-49f6-a4dd-41289ca2da5d">

**Responsibilities:**
- Monitor all events, pro
files, images, QR code data
- Remove contents and facilities that violate app policy

**Collaborators:**
- **Event**
- **User**
- **Organizer**
- **QR Code**
- **Image Manager**

## Class: Event
<img width="323" alt="Screen Shot 2024-10-15 at 1 52 02 PM" src="https://github.com/user-attachments/assets/a5689f75-334a-455e-b3af-d745c5b7d1eb">

**Responsibilities:**
- Store and manage event information
- Manage waiting list and pooling system
- Handle cancellations and re-selection

**Collaborators:**
- **User**
- **Organizer**
- **Administrator**
- **Notification**

## Class: Notification
<img width="325" alt="Screen Shot 2024-10-15 at 1 54 19 PM" src="https://github.com/user-attachments/assets/911e110a-ee18-4741-a67c-e449f325a693">

**Responsibilities:**
- Send notifications to entrants and organizers
- Provide opt-out options

**Collaborators:**
- **Event**
- **User**
- **Organizer**

## Class: QR Code
<img width="325" alt="Screen Shot 2024-10-15 at 1 56 07 PM" src="https://github.com/user-attachments/assets/fb97c794-eb78-475c-b52a-8ec0976435c2">

**Responsibilities:**
- Generate and store QR codes for events
- Handle QR code scanning

**Collaborators:**
- **Event**
- **User**
- **Organizer**
- **Administrator**

## Class: Image Manager
<img width="262" alt="Screen Shot 2024-10-15 at 1 58 41 PM" src="https://github.com/user-attachments/assets/f481f8a2-5feb-4225-b209-550c8c0ef988">

**Responsibilities:**
- Upload or remove images

**Collaborators:**
- **Event**
- **Organizer**
- **Administrator**

## Class: Waiting List
<img width="323" alt="Screen Shot 2024-11-02 at 5 39 55 PM" src="https://github.com/user-attachments/assets/874ee576-d1ae-41e3-9973-66cdf8615b25">

**Responsibilities:**
- Maintain a functional waiting list
- Store information of users currently in the waiting list
- Return necessary information to entrants and organizers respectively

**Collaborators:**
- **Event**
- **Notification**
- **Entrant**
- **Organizer**

## Class: Facility
<img width="371" alt="Screen Shot 2024-11-02 at 5 48 14 PM" src="https://github.com/user-attachments/assets/c7ef605f-5376-4a63-bc59-602d94326875">

**Responsibilities:**
- Store and return venue details
- Interact with geolocation services to get precise location

**Collaborators:**
- **Image Manager**
- **Organizer**
- **Geolocation Manager**

## Class: Geolocation Manager
<img width="312" alt="Screen Shot 2024-11-02 at 5 39 40 PM" src="https://github.com/user-attachments/assets/b6988d57-e6eb-4237-bb50-94c471a54023">

**Responsibilities:**
- Store location data for users
-Enables the use of geolocation for all users

**Collaborators:**
- **Event**
- **Entrant**
- **Admin**
- **Organizer**