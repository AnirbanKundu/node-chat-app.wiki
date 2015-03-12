Welcome to the node-chat-app wiki!

To deploy the app in heroku Download the Heroku Toolbelt for Mac OSX. Once it is installed type the following commands :

    //From the application root folder :
    $ heroku login
    //Enter your Heroku credentials.
    $ Email: <email address registered in heroku>
    $ Password : <pwd>
    $ heroku create
    $ git push heroku master
    //The application is now deployed. Ensure that at least one instance of the app is running:
    $ heroku ps:scale web=1
    $ heroku open
    // The app will open up in a browser

 