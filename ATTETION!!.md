Hey guys,

I think we got into the wrong direction. I was discussing this project with my friends tonight and reread the entire project with instructions multiple times. Here is what I think this should be looked like.

According to the instruction:
1. using open the html, send a GET request to back end
2. back-end create a new game model, which should be the newModel,it should be the game state we see in the instruction.
3. newModel send this game state to battleshipmodel, which convert this java object into JSON to the from-end using GSON.
4. player decide to place a ship, send a JSON to battleshipmodel to convert into java objects, and send the (x,y, vertical/horizontal) with GAME STATE to placeship controller.
5. placeship update the GAME STATE based on the (x,y, vertical/horizontal).
6. placeship send the updated object GAME STATE to battleshipmodel
7. battleshipmodel convert this java object into json and send it back to front-end.
...
8. after all the ships are placed.
9. similar processing as fireAt, except only (x,y) and the GAME STATE

mentions:
1. newmodel should only be used at the beginning of the game to create the clean game state.
2. battleshipmodel determine which controller should call and do the converting job
3. GAME STATE should be passing back and force to let controller update 

Any further questions let me know. So far this is my understanding how this should work. 
So we may have to modify the user stories, if you agree with my understanding.