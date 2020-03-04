# Character Blueprint

To you the animation pose system, first you have to create a character blueprint class.
It's necessary to edit some basic settings, because this character won't behave as a usual character.
First, the pawn orientation, because you don't want the character to rotate with your controller rotation.
Then, you have to make sure that the character cannot physically interact with the world, so disable the capsule and mesh collision, and also disable the gravity of the capsule.
Then just setup the mesh and it's new animation blueprint (I'll detail the creation below).

# Animation Blueprint

# Poses

To create a pose, you have a easy flow that you can follow.
If you want to take a pose from an existing animation, you can ...
If you already got a pose animation, just follows those steps.
1-Create an animation montage from the animation asset
2-Set the associated slot (body if it's a body pose, or face if it's a face pose)
3-Set the montage as looping

Then, you can create Pose asset and link all of those montage. The animation pose player component can read this file and switch between the poses.