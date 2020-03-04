# Character Blueprint

To you the animation pose system, first you have to create a character blueprint class.
It's necessary to edit some basic settings, because this character won't behave as a usual character.
First, the pawn orientation, because you don't want the character to rotate with your controller rotation.
Then, you have to make sure that the character cannot physically interact with the world, so disable the capsule and mesh collision, and also disable the gravity of the capsule.
Then just setup the mesh and it's new animation blueprint (I'll detail the creation below).

# Animation Blueprint

# Poses