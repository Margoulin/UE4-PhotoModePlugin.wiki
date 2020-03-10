PLACEHOLDER

To you the animation pose system, first you have to create a character blueprint class. It’s necessary to edit some basic settings, because this character won’t behave as a usual character. First, the pawn orientation, because you don’t want the character to rotate with your controller rotation. Then, you have to make sure that the character cannot physically interact with the world, so disable the capsule and mesh collision, and also disable the gravity of the capsule. Then just setup the mesh and it’s new animation blueprint (I’ll detail the creation below).

## Animation Blueprint

To use the provided pose system, it’s pretty easy to setup an animation blueprint.
In the event graph, all you need is to get the baseSnapshotPose from the PhotoPosePlayerComponent. It’s only necessary if you don’t want to alter the main animation blueprint of your character during a pause mode (time scale == 0). [See R0 for the examples]

For the anim graph everything depends on which features you’re using. If you are using the base snapshot, then the beginning of your graph will be the snapshot pose variable you get in the event graph.  Then you can use it with Pose snapshot node. [R1]
The most important thing is to use a slot node. [R2]
if you use both body and face poses, before linking to the output pose, you have to blend them togethers. [R3]
