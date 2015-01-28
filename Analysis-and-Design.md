###Planed class diagram
I originally planned on making the main class a center class for all backend code. this whould mean that i whould be able to access all information handling classes from one place and therefor make the amount of code as little ass possible. The design i originally thought of was the following:
**********!!!!! add a picture here!!!!!**************

this men that the GUI would have no access to the information available in the files and would not be able to use the string handler class which both are things that would on occasions be needed in the code to reduce the amount of coded having to be written. So during the coding i therefor changed the original class design to make the information handling classes static and therefor accessible from anywhere. This made the code more flexible but slightly more confusing. I deemed this a necessary sacrifice and stuck with it. The new class diagram is therefor the following:
**********!!!!! add a picture here!!!!!**************

