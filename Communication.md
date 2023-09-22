This article explains how to add state to your application and communicate between the GUI and your hardware or some other piece of software. 

![image](https://github.com/Blargian/Embedded-Sorting-Algorithms/assets/41984034/f87e751d-fd4e-46fe-9d29-96c42a644048)

Each screen consists of a presenter and a view, and the model is shared amongst the various screens that you have. Something important to note is that when you change between screens, TouchGFX destroys the view object for the screen you were on. In our program you can see this by the fact that without storing any state the static histogram graph gets reset each time you move between the main screen and the algorithm selector screen. 

 