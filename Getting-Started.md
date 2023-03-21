
## Getting Started

I believe the easiest way to get started using this project is to learn and play with [MRTK](https://learn.microsoft.com/en-us/windows/mixed-reality/mrtk-unity/mrtk2/?view=mrtkunity-2022-05)

If you are able to get Unity to build an aplication for MRTK and then use Visual Studio to sucessfully deploy the application to your Augmented Reality glasses then most of the work is done. 

In order to create the experience detailed in this repo we used the following tutorial: https://www.youtube.com/watch?v=wSPXTRYxq9A

As you can see, the tutorial is focused on 3 different steps:

 - Creating a MRTK Unity Project with the correct settings
 - Building the application for an Augmented Reality Platform using Unity
 - Deploying the built game to the desired Platform using Visual Studio

Hopefully, if you import the code present in this repository you will only need to be concerned with the final step. 



## FAtiMA Integration 

FAtiMA Applications have access to .json files that contain information regarding the scenario, its character and their interaction rules, as seen in the figure below. 

![image](https://user-images.githubusercontent.com/10944316/226632999-5951c3ab-311c-48f6-82c3-3945e635a093.png)

Thus, a Unity game that uses FAtiMA has specific .json files in its "Streaming Assets" folder that are acessed on runtime. 
Unfortunately, Microsoft's Hololens 2 does not provide an easy way to export those files and send them to the lenses so that they can be used on runtime. At least I did not find an easy way to do this. 

As a result I had to find another way of sending "FAtiMA information" to the Hololens 2 application. In order to achieve this I used the toolkit's ability to "become a server " and accept requests from outside sources.

Thus, the main diference of this FAtiMA-Unity project compared to the other ones is the existence of a WebRequester that bridges FAtiMA-specific requests with the server and with the game. This can be seen in the main class of this project: "FAtiMAWebServerScenarioManager"
 



