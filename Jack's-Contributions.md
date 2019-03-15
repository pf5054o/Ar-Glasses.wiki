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
The overall lighting of the scene had to be lowered to allow the showroom to appear dark, before the spotlights are triggered, therefore additional lighting was added to all scenes to allow for better clarity.

***

# Showroom
## Models
The following model was created for a "Showroom" Space leading the user to the glasses and highlighting particular features.
![Showroom Model](https://i.imgur.com/0z4kBkB.png)
a Monitor was modelled to provide a space to house a plane showing an animation of the glasses feature.
![Anim Monitor Model](https://i.imgur.com/zRs1Gnl.png)
## Scripting
To trigger the monitor a script was made to set the monitor active when the glasses were hit by a raycast from the users camera.
![Monitor Trigger Script](https://i.imgur.com/YyjS1KF.png)
A script was created triggering a series of lights, first highlighting the title "b-AR The Future of Productivity" then guiding the user directly to the glasses.
![Lighting Script](https://i.imgur.com/aRldvfD.png)
![InitialLighting](https://i.imgur.com/yW3MdE7.png)
![Secondary Lighting](https://i.imgur.com/BLqJmyR.png)
A small script was necessary for triggering an animation of the glasses being equipped once the player was in their proximity and pressed the appropriate button.
![GlassesAnimTrigger](https://i.imgur.com/evuaBDv.jpg)
A Script was also created to allow the UI Icons to be interacted with when looked upon, then with a subsequent button press, triggering animations of the correlating door opening, giving the user access to the next demonstration area.
![UI Button Interact Script](https://i.imgur.com/ytHGtSU.png)
![UI Buttons](https://i.imgur.com/tMdG5JY.png)
It was also necessary to make modifications to the current music player sprint to allow VR compatibility. As the OnClick.AddListener function would not work with VR inputs, the buttons were replaced with 3D objects with additional scripts applied.
![AddingVRFunctionalityToAudioManagerScript](https://i.imgur.com/ukv9xZu.jpg)

***

# Office Scene
## Modelling
The exterior walls of the office were modelled, with two monitors added for animations as well as aditional lighting, to ensure all assets could be clearly scene
![OfficeWithLighting](https://i.imgur.com/eLeOWhL.png)
## Scripting
A small script was added to trigger the playing of an animation on the two monitors within the office scene once the player entered the trigger area within the office.
![Office Animation Trigger Script](https://i.imgur.com/EmkNK96.jpg)
# Testing
The conducted White box testing can be found under the white box testing page
