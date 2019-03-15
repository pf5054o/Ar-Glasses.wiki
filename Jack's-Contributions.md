# Navigation Scene
## Models
The following models were created for the navigation scene, to resemble a small area of a city. 5 Buildings were created and duplicated throughout the scene, and subsequently scaled and rotated to minimise repetitive assets.
![Navigation Scene Building Models](https://i.imgur.com/ndlPVwZ.png)
Two Road Tiles were created, one of a straight road, and one with pavement on one side to allow a bend in the road.
![Road Tiles](https://i.imgur.com/l3aKqUl.png)
An Overview of the Navigation Area, and a Ground View.
![Navigation Overview](https://i.imgur.com/qnMZAUe.png)
![Navigation Ground View](https://i.imgur.com/fIqGlGe.png)
## Scripts
To add a more polished look to the Navigation markers in the scene a material was created and added to the capsule used for the navigation marker, then the following script was added to move the UV texture along the shape continuously indicating the direction the user needs to follow.
![Navigation Marker UV Move Script](https://i.imgur.com/UsruKpD.png)
![Nav Marker Short](https://i.imgur.com/DP9QZ3Q.png)
A sphere collider was also added to the scene to trigger the activation of an ambient city noise from an audio source.
![City Sound Trigger Script](https://i.imgur.com/xgnRLH8.png)

