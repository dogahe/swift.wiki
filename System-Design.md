# Mobile System Design
Here are some considerations for a mobile system design:
* Think about the model, how would you pass model data between objects
* Networking API, caching data, testing
* What sort of UI elements are required
* Think about Battery consumption, cellular data consumption, on-device implications, how much storage are you using, are you interrupting UI thread to do something
* How are you giving a reasonable API to use for users who would take advantage of your service (for example a logging service)  
* Address the parts that you know the best first, for example the mobile aspect and address the ones that you know less for example backend infrastructure. 
* When digesting for example a number like 500M active monthly users, it's not simply divide, divide, divide to get a number per second since  user's are not uniformly distributed on the earth or access the service perfectly randomly. For example, most probably everyone in the same timezone tries to access Facebook when they go home form work. Therefore, there are peaks and troughs in the usage. So asking about the geographical distribution of the users help to figure out the peak usage. It's probably fair to assume that a typical server can handle 1000 requests concurrently. 
* Keep driving the design forward. Do not stop. You are in the driver's seat. 