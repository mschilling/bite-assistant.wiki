
Conversation Flow:

All actions except "help" will require the user to be logged in.
Deep linking will not be possible as the welcome intent must always be exectuted to log in.

[Welcome Intent]
The User gets logged in automatically or is prompted to sign up.

    log in  =>
       user is logged in, get user orders and ask if the user wants to start a new order or edit one.

    sign up =>
        asks the user for the email of his current Bite account (and a code?) and connects the user if the email matches.

(choice)

user can choose from multiple actions:

    quick ordering =>
        technically does the same as start ordering but in just one sentence.
        user can say the location, store & snacks without any previous contexts needed.

    start ordering =>
        starts the main dialogue, user selects a location, an active Bite and food + sauce* and then confirms the order.
        this happens in multiple actions and prompts (holds the user by the hand while ordering)
        requires multiple contexts to be set so the user is forced in a conversation flow.

    edit orders => 
        gets the open orders made by the user and allow the user to change or delete the order.

    create a Bite =>
        lets the user create a Bite if he has the right permissions, this action can be performed during "start ordering" as well.

*certain functionalities may require changes to the existing database 