# **A List of Requirements necessary to the production of the Digital Artefact**

1.	The user will be able to easily identify each UI component and understand their basic function. M	
***
2.	The user will be able to interact with the glasses and trigger an equipping animation	M
***
3.	The user will be able to hover over different parts of the glasses and see simple animations of its features	C
***
4.	The user will be able to interact with at least one 3D model other than the glasses	M
***
5.	The user will be able to navigate a simple 3D environment following UI indicators	M
***
6.	The user will be able to play an audio file in a “music player” UI element	S
***
7.	The UI elements should have a clear indication that they are interactable (e.g. hover)	M
***
8.	The UI elements must have a clear layout and not overlap one another	M
***
9.	The glasses and at least one more 3D model must be modelled	M
***
10.	The UI elements could have animations to demonstrate a more polished product	C
***
11.	The UI elements will have a uniform text	S
***
12.	The 3D models will have textures and normal maps	M
***
13.	The product needs to be VR headset compatible (Oculus, HTC-Vive)	M

# **Specifications for each Requirement**

1. The UI boxes will have Icons based off known symbols. Music will be symbolised by a musical note, Navigation will be a map icon, Image capture will be a camera, the 3D model will be a 3D cube with 3D clearly labelled on it.
***
2. The user will have UI text appear when the Glasses become interactable (I.e. click to put on glasses). This “onMouseClick” will trigger the animation of the glasses being put on to the user’s virtual face. The glasses will approach the camera as if being put on.
***
3. Ray-casting will be used to trigger and “on hover” feature where if the user looks at a specific area of the glasses a short, animated clip will highlight that sections features i.e. demonstrating the microSD being put into the SD slot, or the projection bar on the top of the frame connecting via magnets.
***
4. On selecting the 3D model UI element a 3D model will appear, this will then be interactive with methods such as rotate and scale. It should either be movable within the viewport or simulate it being projected onto a surface.
***
5.
***
6. A UI element at the top of the screen, much like an app banner on a mobile device will provide media options, such as play, pause and skip. It will also indicate the file or track being played.
***
7. The interactable UI buttons will have a hover affect where a slight change in colour when the user is hovering over the icon (Indicating hover without mouse, within VR environment?) (Potential Solution, to activate UI panel, double click then it will raycast and project the elements onto a surface that tracks with the user, then interact with individual icons via reticule and hover feature.)
***
8. The initial UI icons will be laid out on a grid system/column/tray, with clear colour coded buttons and icons to easily distinguish between buttons. Once a feature is open the column/grid/tray will be minimised.
***
9.
***
10. The UI elements may slide, fade, etc. as it will help ease in the user to each element, so they are not just instantaneously forced into the users viewport.
***
13. The SteamVR plugin will be used in unity to ensure an open platform for VR development insuring as many VR devices as possible are compatible
	
