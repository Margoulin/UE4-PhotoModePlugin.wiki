# Main Classes

All depends on if you want to spawn a photo character. In this case it will be a little bit longer.

## Without Photo Character
When you got your main character ready, you just have to add a PhotoMode action that trigger the photo session.
From that point, you can choose to pause the world, in that case, don't forget to make your interactable component tickable when paused (the camera and spring arm for example). The easiest way to setup the whole thing is to replace the camera by a photo camera in your blueprint and you are ready to go.
You can also spawn the PhotoSpectatorPawn that will not change your current camera settings.

Now, if you decide to use the pose system, you'll need more setup. In the non-spawning photo character case, you can, create a state in your current animation blueprint to have easy transitions, and then make the PhotoPosePlayerComponent play Anim montage over it.

In the case of using a photo character, you have first to hide the main character, the most efficient way is disable the render of your mesh. Finally just spawn your created character and use the CopyMeshPose from it's PhotoPosePlayerComponent.

## With Photo Character


# Photo Character
## Character Blueprint

After creating a blueprint derived from ACharacter, it’s necessary to edit some basic settings, because this character won’t behave as a usual character. First, the pawn orientation, because you don’t want the character to rotate with your controller rotation. Then, you have to make sure that the character cannot physically interact with the world, so disable the capsule and mesh collision, and also disable the gravity of the capsule. Then just setup the mesh and it’s new animation blueprint (details below).
If you are pausing the game, and you are using a spring arm, don't forget to make your character and spring arm tickable [R].

## Animation Blueprint

To use the provided pose system, it’s pretty easy to setup an animation blueprint.
In the event graph, all you need is to get the baseSnapshotPose from the PhotoPosePlayerComponent. It’s only necessary if you don’t want to alter the main animation blueprint of your character during a pause mode (time scale == 0). [See R0 for the examples]

For the anim graph everything depends on which features you’re using. If you are using the base snapshot, then the beginning of your graph will be the snapshot pose variable you get in the event graph.  Then you can use it with Pose snapshot node. [R1.1]
The most important thing is to use a slot node. [R1.2]
if you use both body and face poses, before linking to the output pose, you have to blend them togethers. [R1.3]

# References
[R0] : PluginsFolder/Samples/AnimStarterPack/SamplePhotoCharacterAnimationBP.uasset

The event graph of this file is showing how the sample animation blueprint is getting the snapshot pose.

[R1] : PluginsFolder/Samples/AnimStarterPack/SamplePhotoCharacterAnimationBP.uasset

1. In the anim graph of this file, you can see how the Base Pose variable is linked to two nodes, one for the face, and one for the body

2. At the same place, the upper slot node is using the "DefaultGroup" to play the body montage, and the lower one is using the "FaceGroup" to play the face montage

3. Same graph, you can find the layered blend per bone node which is blending the face and body montage at the neck_01 bone of the character