# System Design Overview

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
**Responsibilities:**
- Monitor all events, profiles, images, QR code data
- Remove contents and facilities that violate app policy

**Collaborators:**
- **Event**
- **User**
- **Organizer**
- **QR Code**
- **Image Manager**

## Class: Event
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
**Responsibilities:**
- Send notifications to entrants and organizers
- Provide opt-out options

**Collaborators:**
- **Event**
- **User**
- **Organizer**

## Class: QR Code
**Responsibilities:**
- Generate and store QR codes for events
- Handle QR code scanning

**Collaborators:**
- **Event**
- **User**
- **Organizer**
- **Administrator**

## Class: Image Manager
**Responsibilities:**
- Upload or remove images

**Collaborators:**
- **Event**
- **Organizer**
- **Administrator**
