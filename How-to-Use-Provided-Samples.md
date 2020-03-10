# Basics

All of the provided samples relies on the Third Person Sample Blueprint.
So you'll have to setup things first to be able to use that blueprint.
In the project settings, in the Input page you have to add at least:

- A Turn axis
- A Lookup axis
- A Move Forward axis
- A Move Backward axis
- A Crouch action
- A Jump action

Then, to use the photo mode inputs:
- A PhotoMode action
- A Gallery Action

Then in the collision page, you have to add a new Trace Channel (named PhotoCamera in my project but feel free to choose another name). It has to be the gameChannel1, or you'll have to edit the sample blueprint if this slot is already taken by another custom channel.

Then, in the world settings, just you use the SamplePhotoGameMode and you are ready to go.
It's possible to switch between 4 PlayerController, each one got a different sample.
To switch between one and another, just change the controller reference in the game mode.

# SamplePhotoController_AnimTransition

When entering photo mode, this controller won't spawn a photo character. It will transition to a photo state (animation wise) and also use the pawn camera.

# SamplePhotoController_AnimTransition_Spectate

When entering photo mode, this controller too won't spawn a photo character, but instead of using the character camera, it will spawn the PhotoSpectatorPawn, who can move freely in the space.

# SamplePhotoController_SpawnPossess

When entering photo mode, this controller will spawn a photo character. That's mean this character will use the snapshot pose of the main one. Because the world is paused, it won't alter the gameplay in any way.
The photo character itslef has a PhotoCamera to take photos with.

# SamplePhotoController_SpawnSpecPossess

When entering photo mode, this controller will spawn a photo character. That's mean this character will use the snapshot pose of the main one. Because the world is paused, it won't alter the gameplay in any way.
But this time, the photo character won't use the attached photo camera. Instead the controller will spawn the PhotoSpectatorPawn.