Class: User
* Responsibilities:
    * Maintain user profile
    * Join or leave waiting lists
    * Accept or decline invitations
* Collaborators:
    * Event
    * Notification
    * QR Code

Class: Organizer
* Responsibilities:
    * Maintain facility profile
    * Create and manage Events
    * Maintain participant lists
* Collaborators:
    * Event
    * Notification
    * QR Code
    * Image Manager

Class: Administrator
* Responsibilities:
    * Monitor all events, profiles, images, QR code data
    * Remove contents and facilities that violate app policy
* Collaborators
    * Event
    * User
    * Organizer
    * QR Code
    * Image Manager

Class: Event
* Responsibilities:
    * Store and manage event information
    * Manage waiting list and pooling system
    * Handle cancellations and re-selection
* Collaborators:
    * User
    * Organizer
    * Administrator
    * Notification

Class: Notification
* Responsibilities:
    * Send notifications to entrants and organizers
    * Provide opt out options
* Collaborators:
    * Event
    * User
    * Organizer

Class: QR Code
* Responsibilities:
    * Generate and store QR codes for events
    * Handle QR code scanning
* Collaborators:
    * Event
    * User
    * Organizer
    * Administrator

Class Firebase
* Responsibilities
    * Store event and user data
* Collaborators:
    * Event
    * Administrator

Class Image Manager
* Responsibilities:
    * Upload or remove images
* Collaborators:
    * Event
    * Organizer
    Administrator
