### MainActivity
| Responsibilities | Collaborators |
| --- | --- |
| System's initial starting point where it replaces the screen with different fragments that users can interact with, depending on the different buttons or interactables they clicked | FragmentSignUp, EventLottery, FragmentRoleSelection, FragmentOrganizer, EventFragmentEntrant, FirebaseAuth, FirebaseFirestore, User |

### User
| Responsibilities | Collaborators |
| --- | --- |
| Stores user information such as name, email, phone number, device id, and role, which is then uploaded to firebase within the app. Depending on if they are an Entrant or Organizer, they will have access to different screens. | MainActivity, FragmentSignUp, FragmentRoleSelection, EventFragmentEntrant, FirestoreFirestore, FirebaseAuth |

### FragmentSignUp
| Responsibilities | Collaborators |
| --- | --- |
| Allows users of the app to sign up by entering their name, email, and phone number (optional). | User, FragmentRoleSelection, MainActivity |

### FragmentRoleSelection
| Responsibilities | Collaborators |
| --- | --- |
| Allows users to select their role as Entrant or Organizer, then leads them to the correct screen depending on their role | MainActivity, FragmentSignUp, FirebaseAuth, FirebaseFirestore, User |

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Stores all the event details, including eventid, name, description, start date, end date, time, location, price, poster URL, waiting list, registration limits, registration start and end date, and QR code URL. This is then uploaded to firebase | EventArrayAdapter, EventCreationActivity, EventFragmentEntrant, EventLottery, FragmentOrganizer, QRScannerActivity, FirebaseFirestore, Event | 

### EventLottery
| Responsibilities | Collaborators |
| --- | --- |
| Main menu for Entrants where they can search for events using a QR code, or just by filtering it. Entrants can click events for more information. | MainActivity, FragmentRoleSelection, QRScannerActivity, EventFragmentEntrant, Event, FirebaseFirestore |

### EventFragmentEntrant
| Responsibilities | Collaborators |
| --- | --- |
| Allows Entrants to view more information about an event and also join the waiting list | Event, EventLottery, FirebaseFirestore, User |

### QRScannerActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows the app to access the device camera so that users can scan a QR code to find an event to register for | EventLottery | 

### FragmentOrganizer
| Responsibilities | Collaborators |
| --- | --- |
| Main menu for Organizers. They can view events, event details, and create new events. | MainActivity, Event, EventArrayAdapter, EventCreationActivity, FirebaseFirestore | 

### EventArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| An adapter used to organize how the custom class "Event" will be displayed in a listview | Event, FragmentOrganizer | 

### EventCreationActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows Organizers to create new events that is then added to firebase. | Event, FragmentOrganizer, FirebaseFirestore |
