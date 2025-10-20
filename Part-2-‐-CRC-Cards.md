### Admin
| Responsibilities | Collaborators |
| --- | --- |
| Lets administrators add, remove, or edit events, entrants, organizers, and images. Reviews logs of notifications and actions to manage app content and enforce policies. | Event, Entrant, Organizer, WaitingList, Lottery, Notification, Firebase |

### Entrant
| Responsibilities | Collaborators |
| --- | --- |
| Stores the entrant’s personal profile and history of events, as well as their device. Lets them join or leave waiting lists, accept or decline invitations from lotteries, optionally provide location when joining an event, and receive notifications about event status or lottery results. | Event, WaitingList, Notification, Geolocation, Firebase |

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Stores all the event details, including name, description, date, time, location, poster, organizer, entrants, attendees, waiting list, registration limits, and whether geolocation is required. Provides information for lotteries and notifications. | Entrant, Organizer, WaitingList, Notification, Firebase | 

### EventActivityEntrant
| Responsibilities | Collaborators |
| --- | --- |
| Lets entrants view details about an event, scan a QR code to access event information, join or leave the waiting list, accept or decline invitations from the lottery, see how many people are on the waiting list, optionally share their location, and receive notifications about the lottery results or event changes. | Entrant, Event, WaitingList, Notification, Geolocation, Firebase |

### EventActivityOrganizer
| Responsibilities | Collaborators |
| --- | --- |
| Lets organizers create, edit, or delete events; set registration periods and participant limits; upload or update posters; see entrants and attendees; run lotteries and draw replacement participants if needed; send notifications to entrants; optionally require geolocation; and export participant lists as CSV. | Organizer, Event, WaitingList, Lottery, Notification, Geolocation, Firebase |

### Firebase
| Responsibilities | Collaborators |
| --- | --- |
| Handles storage and retrieval of all data (such as user name, device, event name, etc.) including entrants, organizers, events, waiting lists, and notifications. Ensures real-time updates, security, and persistence. | Entrant, Organizer, Event, WaitingList, Notification, Lottery, Admin, SignUpActivity, MainActivityOrganizer, MainActivityEntrant, EventActivityEntrant, EventActivityOrganizer | 

### Geolocation
| Responsibilities | Collaborators |
| --- | --- |
| Gets the entrant’s device location, checks it if the event requires verification, and provides location information to organizers to display on maps. | Entrant, Organizer, EventActivityEntrant, EventActivityOrganizer | 

### Lottery
| Responsibilities | Collaborators |
| --- | --- |
| Randomly selects entrants from waiting lists to participate in events. Draws replacements if someone declines and triggers notifications to inform entrants of their status. | Entrant, Event, WaitingList, Notification, Firebase | 

### MainActivityEntrant
| Responsibilities | Collaborators |
| --- | --- |
| Shows entrants a simple main menu where they can see events available to join, filter events by their interests or schedule, check their event participation history, and go to event pages to join or leave waiting lists. | Entrant, Event, EventActivityEntrant, Firebase |

### MainActivityOrganizer
| Responsibilities | Collaborators |
| --- | --- |
| Gives organizers a main menu to create new events, edit or view existing events, manage participants, run lotteries, and send notifications. | Organizer, EventActivityOrganizer, Event, Firebase | 

### Notification
| Responsibilities | Collaborators |
| --- | --- |
| Sends messages to entrants, organizers, and admins about lottery results, event updates, cancellations, and other important information. Lets users opt in or out of receiving notifications. | Entrant, Event, WaitingList, Organizer, Admin, Lottery, Firebase |

### Organizer
| Responsibilities | Collaborators |
| --- | --- |
| Stores the organizer’s profile and device and allows them to create and manage events. They can set registration rules, participant limits, enable or disable geolocation verification, see entrants’ information, run lotteries, and send notifications to entrants. | Event, WaitingList, Notification, Geolocation, Firebase |

### SignUpActivity
| Responsibilities | Collaborators |
| --- | --- |
| Lets entrants and organizers create an account by entering their personal information, such as name, email, and optional phone number. It registers the device of the user and saves the data to Firebase. Also sends the user to the correct main menu based on their role. | Entrant, Organizer, MainActivityEntrant, MainActivityOrganizer, Firebase |

### WaitingList
| Responsibilities | Collaborators |
| --- | --- |
| Keeps a list of entrants who want to join an event, updates the list when entrants accept, decline, or cancel, interacts with the lottery system to select participants, and triggers notifications when status changes. | Entrant, Event, Lottery, Notification |
