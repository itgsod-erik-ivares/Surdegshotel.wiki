# Application Description
***
###Step by step description
When starting the program the user will be presented the check in screen and will have the other parts of the program available through tabs on the top of the screen. the following tables will be available:
* check in/out: this will be the one you start with. Check in/out will contain a list of all checked in dough with the user information available and also information about the handling of the dough. from this list there will be options to check out the dough. when the dough is checked out a screen containing an accounting of the times the dough have men mended and also a bill of the total price of the st at the hotel.
* Day Schedule: this tab will contain a list of the dough that is scheduled to be nursed today. In this list the information about the amount of ingredients that should me added and the type of flour that should be used. Any special requests will also be available in this list. When the dough is nursed the staff will be able to press the "Send Notification" button to automatically send an email to the customer notifying then that there dough have been nursed.
* Statistics: this tab will contain the economic statistics for the hotel and will also be the place where you can change the price of staying at the hotel.  

***
###Deviations
There are quite a few deviations that can occur in a program like this and i won be able to cover them all.
* There is a risk that the user will type the wrong type of data in to the forms in the program and this will be handled by checking the data before it is sent on to the backend systems.
* i am doing to be using files as a replacement for databases so there is a possibility that the file might be removed or otherwise compromised and that will create serious crashes unless handled properly by the program.  this will have to be dome by some exception throwing and catching in combination with error  messages to inform the user of the problem.

***
### Mockups
![statistics](https://www.dropbox.com/s/b6tju682zlbna37/Wireframe2.png?dl=0)