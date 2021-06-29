> General Description: 
Maze type game where the player has to solve a puzzle by moving boxes into a specific place, there will be two difficulties, there will also be five levels with increasing difficulty. and by completing the last level the player will win the game. 
  
- Easy which will just be the player working out how to get all box into their spots.
- Hard which will be the latter but with the added challenge of avoiding explosive squares which will kill the player.   

if the player realizes they've messed up they will be able to restart the level by pressing a reset button. 

#   Vars:
 ## player
*   var pXpos = 0;
*   var pYpos = 0;
*   var pXspeed = 2;
*    var pYspeed = 2;
*    const P_SIZE = 20;

*    var player = new Player(pXpos, pYpos, P_SIZE, P_SIZE, 'red', pXspeed, pYspeed);



# Classes:
- Player
- Maps
- Boxes
- Explosives (for hard level)


# Functions:
-main loop

- ` window.onload = function () { `> 
    canvas = document.getElementById('gameCanvas');`> 
    canvasContext = canvas.getContext('2d');`> 

    setInterval(mainloop, 1000 / 50);`> 
  } // load canvas func`> 

-`  function mainloop() {`> 
 `>    colorRect(0, 0, canvas.width, canvas.height, 'black'); // bg`> 
 `   player.drawRect(); // player`> 
  `} // end mainloop func`> 

- ` function colorRect(x, y, w, h, c) {`> 
   ` canvasContext.fillStyle = c;`> 
  `  canvasContext.fillRect(x, y, w, h);`> 
 ` }// draw canvasa func `> 


