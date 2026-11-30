![image](https://github.com/user-attachments/assets/013cfec9-38ec-4d1c-8dd2-c7bbe757dd7e)

### General Notes 
   - AdminPage, AdminToolCard, BackButton, BottomNavigationBar, CampsiteCard, CampsiteImage, CampsiteImageCard, CampsiteImageCarousel, CampsiteMapView, ImageUtils, ProfilePicture, and UserProfileCard are additional composable functions used in the screens

   - UserDB: update functions include: 
       - updateName(user: User, newName: String) 
       - updateEmail(user: User, newEmail: String) 
       - updatePhoneNum(user: User, newNum: String) 
       - updateProfilePicture(user: User, imageId: String) 
       - updateDeviceID(user: User, deviceID: String)
       - updateNotificationsEnabled(user: User, enabled: Boolean)  

  - CampsiteDB: update functions include: 
    - updateOccupancy(newOccupancy: String, campsite: Campsite) 
    - updatePrice(newPrice: String, campsite: Campsite) 
    - updatePolicy(newPolicy: String, campsite: Campsite)
    - updateDescription(newDescription: String, campsite: Campsite)
    - updateTags(newTags: String, campsite: Campsite)
    - updateRating(campsiteId: String, newRating: Double, onSuccess: function, onFailure: function) 

### Design Patterns
    - DB classes follow the Singleton pattern 

