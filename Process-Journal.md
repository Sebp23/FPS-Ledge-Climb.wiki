# February 1st, 2022 Pt. 1
Today I focused on making the basic movement for the player, so that they would be able to move along the X and Z axis, and look around with their mouse. I realized, when I was thinking of a project to work on, that this would be the first time I ever programmed a first-person controller for the player, as I have only worked with top-down third-person and 2D when it came to previous projects that I scripted. Because of this, I realized that this project would not only be helpful to hone my skills as a gameplay programmer but would also create a good template for future first-person projects. I used a [video tutorial](https://youtube.com/playlist?list=PLfhbBaEcybmgidDH3RX_qzFM0mIxWJa21) from YouTube to guide me, and while the video does make use of the default Character Controller component in Unity, it still does most of the coding for handling player and mouse movement. I learned some interesting ways to handle the movement, as well as some more basic functions that I hadn't needed in the past, such as locking and hiding the mouse, as well as translating and clamping mouse input to allow the player to look around.

The next task is implementing sprinting, crouching, and jumping actions for the player.

# February 1st, 2022 Pt. 2
I have now implemented the sprinting mechanic. Using the same tutorial playlist, I was able to very easily implement sprinting mechanics by adding a "playerCanSprint" boolean and by using a property (PlayerIsSprint) to access it when necessary. The code I needed to determine when the player was sprinting was minimal, as it only required a simple check of the property. I was able to do it all in one line in the HandleMovementInput() function, by using a conditional operator, which I had not used before now.

### Sprint Code:
![Sprint Code pt. 1](https://github.com/Sebp23/FPS-Ledge-Climb/blob/main/images/SprintCode1.png)
![Sprint Code pt. 2](https://github.com/Sebp23/FPS-Ledge-Climb/blob/main/images/SprintCode2.png)

# February 1st, 2022 Pt. 3
The controller now has the ability to allow the player to jump. This was a very quick implementation, as it only required a check to see whether the player was allowed to jump, using a property that checks a boolean (similar to the sprinting), and then if the player is allowed, it will equal the y form of the movement to the jump force, and apply the movement by the end of the frame.

### Jump Code:
![Jump Code](https://github.com/Sebp23/FPS-Ledge-Climb/blob/main/images/JumpCode.png)