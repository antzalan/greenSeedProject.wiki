# MERGE THE LOGIN BRANCH. 

I have just completed the Initialization of the APP. Now we can start doing something from the MainActivity (for now it is only a message).

Here you have a brief summary of the structure:

* The launcher is DispatchActivity, only for go directly to MainActivity if the user is already logged.
* If not, WelcomeActivity allow the user to choose between Login or registration
       * LoginActivity if you are already a user
       * SignUpActivity if you are a new user
* ConfigHelper is to update the configuration from database and some no important things 
* Application is the __Global state__ of the App. I mean, where you get/set the values that must be saved and keeped even when the App is off. Maybe you have to modify it after.

The are a user created:
username = testUser
password= 11111111

just in case you need it. If you want you can try to create another user.


