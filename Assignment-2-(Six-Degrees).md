## Description
The starter file contains 2 chunks of data: the actorFile and movieFile. They are of type void *. The data is added sequentially as void pointers, to concatenate each actor (along with their data) with the previous one. This is more efficient than having the data stored in a class data structure; as some actors have played in a number of movies greater than other actors.
## My Solution:
 I query the user for the name of the actor, then I perform a binary search on the actorFile to find this actor. I am able to do a binary search; because all the actor names are stored chronologically. The way the data is stored in the actorFile (void pointer) is:

1. The number of actors as an int.
2. followed by a sequence of offset in bytes from the beginning of the actorFile to the name of the actor. 

Then, for each actor the data is stored such that:

1. The name of the actor is present first (terminated by null character '\0').
2. The number of movies they played in.
3. A sequence of offsets in bytes from the beginning of the movie file.

