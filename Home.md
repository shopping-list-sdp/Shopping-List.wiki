# Welcome to the Shopping-List wiki!

## Architecture Style

The 3-tier architectural style is well suited for the Pantry App. Due to the nature of the application, the necessities required include some form of middle-management services (to handle user registration, event handling, database communication, etc) and a real-time database for storing application and user data. A 3-tier style therefore is suitable.

Furthermore, the 3-tier style overall tends itself to faster performance, a less complex development environment and greater scalability.

<img width="380" alt="image" src="https://user-images.githubusercontent.com/69194234/188872780-5bcebdfa-e926-4873-92fb-d1db5c7602ad.png">

## The 4+1 view points

### # Logical

The logical view of the system is concerned with the overall functionality that is provided to the user from a class perspective.
<img width="676" alt="image" src="https://user-images.githubusercontent.com/69194234/188873227-444c501d-71ff-4d12-9869-eda538ce2e08.png">

### Development

The mobile application contains most of the logic and computational responsibilities. The application component of the system contains several realizations that contain the core functionality of the application. The application component communicates with the Firebase console component and Google Cloud component through the respective Google Firebase and Google Cloud APIs.

The Firebase console and Google Cloud components are independent in nature and handle all provided services/analytics. The Firebase console component further handles data requests by communicating through a NoSQL interface with the Cloud Firestore database component which is responsible for storing all the Pantry logic data and user data.
<img width="541" alt="image" src="https://user-images.githubusercontent.com/69194234/188873374-5c140805-5477-41ed-ace1-428ed2c00261.png">

### Process

The above below diagram is a graphical representation of process flow, from activity to activity, of the current functionality of the Pantry mobile application.

Upon opening the application, the user is intuitively presented with the option of either registering or logging into the Pantry. If registration is selected the user is prompted to fill in their personal information. If the registration is successful the user is taken to the log in screen. If the user chooses login and logs in successfully, they are taken to the home screen.

Once present at the home screen, the user will be presented with several options for the user to choose from based on what they want to do.


