## General
### MainActivity
| Responsibilities | Collaborators |
| --- | --- |
| System's initial starting point where it replaces the screen with different fragments that users can interact with, depending on the different buttons or interactables they clicked | FragmentSignUp, EventLottery, FragmentRoleSelection, FragmentOrganizer, EventFragmentEntrant, FirebaseAuth, FirebaseFirestore, BrowseEventsFragment, User |

### User
| Responsibilities | Collaborators |
| --- | --- |
| Stores user information such as name, email, phone number, device id, and role, which is then uploaded to firebase within the app. Depending on if they are an Entrant or Organizer, they will have access to different screens. | None |

### FragmentSignUp
| Responsibilities | Collaborators |
| --- | --- |
| Allows users of the app to sign up by entering their name, email, and phone number (optional). | User, FragmentRoleSelection, MainActivity, FirebaseFirestore |

### FragmentRoleSelection
| Responsibilities | Collaborators |
| --- | --- |
| Allows users to select their role as Entrant or Organizer, then leads them to the correct screen depending on their role | MainActivity, EventLottery, FragmentOrganizer, FirebaseAuth, FirebaseFirestore |

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Stores all the event details, including eventid, name, description, start date, end date, time, location, price, poster URL, waiting list, registration limits, registration start and end date, and QR code URL. This is then uploaded to firebase | None | 

### QRScannerActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows the app to access the device camera so that users can scan a QR code to find an event to register for | ZXingScannerView | 

### FinalListEntrant
| Responsibilities | Collaborators |
| --- | --- |
| Represents an Entrant that is in the final, accepted list of an Event after the lottery and after Entrants confirm their enrollment | None |

## Entrant-Specific
### EventLottery
| Responsibilities | Collaborators |
| --- | --- |
| Main menu for Entrants where they can search for events using a QR code, or just by filtering it. Entrants can click events for more information. | MainActivity, FragmentRoleSelection, QRScannerActivity, EventFragmentEntrant, FirebaseFirestore, HistoryFragment, MyEventsActivity, NotificationCenterFragment, UpdateProfileFragment |

### EventFragmentEntrant
| Responsibilities | Collaborators |
| --- | --- |
| Allows Entrants to view more information about an event and also join the waiting list | FirebaseFirestore |

### HistoryFragment
| Responsibilities | Collaborators |
| --- | --- |
| Displays the history of actions that the Entrant committed on the app, such as which events they signed up for | FirebaseFirestore, FirebaseAuth, EventFragmentEntrant |

### MyEventAdapter
| Responsibilities | Collaborators |
| --- | --- |
| An adapter that helps display the Entrant's status in Events they have registered for, such as the waiting status and selected Events | Event |

### MyEventsActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays the Entrant's current Events that they were selected for as well as any Events they are waiting to be selected for | Event, FirebaseFirestore, MyEventAdapter, FirebaseUser, EventFragmentEntrant, NotificationLogger |

### NotificationCenterFragment
| Responsibilities | Collaborators |
| --- | --- |
| Displays a screen that allows Entrants to choose whether or not they want to be notified when selected for an event, in addition to clearing all notifications they have received | FirebaseFirestore |

### UpdateProfileFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows Entrants to update their profile information as well as delete their account | FirebaseFirestore, FirebaseAuth, FirebaseUser |

## Organizer-Specific
### FragmentOrganizer
| Responsibilities | Collaborators |
| --- | --- |
| Main menu for Organizers. They can view events, event details, and create new events. | MainActivity, Event, EventArrayAdapter, EventCreationActivity, FirebaseFirestore, ManageEvents, FragmentRoleSelection | 

### EventArrayAdapter
| Responsibilities | Collaborators |
| --- | --- |
| An adapter used to organize how Events will be displayed in a listview | Event | 

### ManageEvents
| Responsibilities | Collaborators |
| --- | --- |
| Displays the information of a selected event in addition to its poster and Event QR code for the Organizer that created the event. The Organizer can then edit the event | FirebaseFirestore, FragmentWaitingList, FragmentSelectedEntrants, FragmentFinalList, FragmentCancelledEntrants, FragmentEditEvent, FragmentOrganizer, FragmentUpdatePoster, Event |

### EventCreationActivity
| Responsibilities | Collaborators |
| --- | --- |
| Allows Organizers to create new events that is then added to firebase. | Event, FirebaseFirestore |

### CancelledEntrant
| Responsibilities | Collaborators |
| --- | --- |
| A class that represent and holds Entrant information who rejected an event invitation or have been rejected by the Organizer after being picked by the lottery system. Shows reason for cancelling | None |

### FragmentCancelledEntrants
| Responsibilities | Collaborators |
| --- | --- |
| Allows Organizers to see all cancelled Entrants (whether that be Entrants who declined invitations or have been rejected by an Organizer) | FirebaseFirestore, CancelledEntrant, NotificationLogger |

### FragmentEditEvent
| Responsibilities | Collaborators |
| --- | --- |
| Allows Organizers to edit the information on an event that they created | Event, FirebaseFirestore, ManageEvents |

### FragmentUpdatePoster
| Responsibilities | Collaborators |
| --- | --- |
| Allows the Organizer of an event to update the poster for an Event they created | FirebaseFirestore, ManageEvents, MainActivity |

### FragmentSelectedEntrants
| Responsibilities | Collaborators |
| --- | --- |
| Displays all entrants that were selected by the lottery for an event. Can redraw entrants if they have declined the invitation | NotificationLogger, LotteryWinners FirebaseFirestore |

### LotteryWinners
| Responsibilities | Collaborators |
| --- | --- |
| A new data transfer object that represents users that have been chosen by the lottery system for an Event | None |

### FragmentFinalList
| Responsibilities | Collaborators |
| --- | --- |
| Displays the finalized list of all Entrants that got chosen by the lottery and accepted | FirebaseFirestore, FinalListEntrant, ManageEvents, NotificationLogger |

### FragmentMapView
| Responsibilities | Collaborators |
| --- | --- |
| Displays the location of the Entrant on a map | FirebaseFirestore |

### FragmentWaitingList
| Responsibilities | Collaborators |
| --- | --- |
| Displays the waiting list for an Event | FirebaseFirestore, WaitingListEntrants, FragmentMapView |

### WaitingListEntrants
| Responsibilities | Collaborators |
| --- | --- |
| Stores Entrant name, join date, and acceptance status for an Event waiting list | None |

## Admin-Specific
### BrowseEventsAdapter
| Responsibilities | Collaborators |
| --- | --- |
| An adapter used to organize how Events are displayed for Admins | Event |

### BrowseEventsFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows Admins to see all events, if they are active or inactive, delete events, and view event details. Can switch between other Admin fragments | Event, BrowseEventsAdapter, BrowseImagesFragment, BrowseNotificationsFragment, BrowseProfilesFragment, FirebaseFirestore |

### BrowseImagesFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows Admins to see all images/posters uploaded onto the app for an Event, as well as select and delete them. Can switch between other Admin fragments | Event, FirebaseFirestore, BrowseEventsFragment, BrowseNotificationsFragment, BrowseProfilesFragment, ImageBrowserAdapter |

### ImageBrowserAdapter
| Responsibilities | Collaborators |
| --- | --- |
| An adapter used to display images uploaded for Events within the BrowseImagesFragment for Admins | Event |

### BrowseNotificationsFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows Admins to see all notifications from all users of the app | Event, BrowseEventsFragment, BrowseImagesFragment, BrowseProfileFragment, FirebaseFirestore, NotificationLogAdapter, NotificationLog |

### BrowseProfileAdapter
| Responsibilities | Collaborators |
| --- | --- |
| An adapter used to organize and display user information for Admins | User |

### BrowseProfileFragment
| Responsibilities | Collaborators |
| --- | --- |
| Allows Admin to view all User information and delete Users from the app | User, BrowseEventsFragment, BrowseImagesFragment, BrowseNotificationsFragment, BrowseProfileAdapter, FirebaseFirestore |

### NotificationLog
| Responsibilities | Collaborators |
| --- | --- |
| Stores all information about a notification for a certain Event such as the notification log ID, Organizer name, Entrant name, etc. that can be displayed for Admin's in the notification log | None |

### NotificationLogAdapter
| Responsibilities | Collaborators |
| --- | --- |
| An adapter to properly show all information about a notification to an Admin | NotificationLog |

### NotificationLogger 
| Responsibilities | Collaborators |
| --- | --- |
| Helper class that assists in adding notification logs into the FirebaseFirestore database | FirebaseFirestore, FirebaseAuth, NotificationLog |