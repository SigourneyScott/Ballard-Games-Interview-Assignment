This project was created on a Windows machine. I do not know how it will run on a Mac.

Running The HTTP Service:
Open a command prompt in the folder labeled Server. Run the command "go run ."

Unity Communication:
Unity communicates with the server through localhost on port 80 using a UnityWebRequest.

Changing The Cube's Color:
While in Play mode in Unity, press the button to fetch the color from the server. The exact rgb values received are logged in the console for your convenience.

Testing the Cube's Color:
You can change the color the cube will turn by editing the values in line 11 of the file ballard-games-interview-assignment.go in the folder Server. The server must be stopped and restarted after changes are made.

Aspects of the Service I'd Implement For a Production Service:
At the moment, the cube's color is hard coded. To expand on this service, I would implement a feature that allowed the color to be edited in a separate file or implement a handler to accept new color values.