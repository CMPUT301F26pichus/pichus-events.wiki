### **User**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Browse campsites                                      | App            |
| Enter/leave waiting lists                             | Campsite       |
| Accept/reject a campsite if they’ve won a lottery     | WaitingList    |
| View notifications                                    | Campsite Owner |
| View reservations                                     | Lottery        |
| Manage profile                                        | Reservation    |
|                                                       | Bookings       |
|                                                       | Message        |
|                                                       | Notification   |
|                                                       | Photo          |


### **Campsite Owner**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Add/Delete/Update their campsites                     | App            |
| Set lottery winner limits                             | Campsite       |
| Set booking/reservation timelines                     | WaitingList    |
| Reject reservations                                   | User           |
| View reservations                                     | Lottery        |
| Message users                                         | Reservation    |
| View notifications                                    | Bookings       |
| Manage profile                                        | Message        |
|                                                       | Notification   |
|                                                       | Photo          |


### **Admin**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| View message logs                                     | App            |
| Browse + delete profiles                              | User           |
| Act as a campsite owner and user                      | Campsite Owner |
| Browse + remove campsites                             | Campsite       |
|                                                       | Photo          |
|                                                       | Message        |


### **Reservation**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Record user                                           | App            |
| Record campsite + owner                               | Lottery        |
| Record start + end dates                              | Notification   |
| Viewed/managed by users + campsite owners             | Campsite       |
| Prompt confirmation notifications                     | Campsite Owner |
|                                                       | User           |
|                                                       | Bookings       |


### **Campsite**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Information to user                                   | App            |
| Able to be booked by lottery-winning users            | Lottery        |
| Have waiting lists that can be joined/left by users and adjusted by campsite owners | Reservation   |                      
|                                                       | WaitingList    |
|                                                       | Lottery        |
|                                                       | User           |
|                                                       | Campsite Owner |
| | Bookings|
| | Photo|


### **Photo**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Promote campsites                                     | App            |
| Part of a user/campsite owner's profile               | Campsite       |
|                                                       | Campsite Owner |
|                                                       | User           |
|                                                       | Admin          |






