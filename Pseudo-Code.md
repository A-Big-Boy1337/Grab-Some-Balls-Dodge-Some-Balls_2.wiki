**Set up (initialization)**
//Declare the variables
Graphics Object: G Needed to draw on
Image: Red_Circle, White_Circle, Blue_Circle
Rectangle Objects: Areas to contain Red_Circle, Areas to contain Blue_Circle, Area to contain White_Circle
Integers: Score, Lives
Integers: x,y (position of rectangles containing Red_Circle image) x2,y2 (position of rectangles containing Blue_Circle image)

//Set up Image and Rectangle objects
Red Circle
Blue Circle
White Circle

**On Startup (When Form Loads)**
Display the instructions for the game (Press up to go up, press down to go down. Grab the blue balls, Dodge the red balls...Grab some balls, dodge some balls.)
//Get PlayerName, only allow them to enter letters
repeat
Player enters their name 
Loop until PlayerName is valid
display name on the form
display lives

**Start (MnuStart)**
Set score to 0
Enable the timers to start the game

Paint (PnlGame_Paint)
Draw the red and blue balls in PnlGame
Draw the white circle

**Timer (TmrBalls_Tick)** // Code in here is repeated for every tick of the timer (every 100 seconds)
                      // Move planets across screen
Redraw PnlGame
If a ball hits the left of the screen
Place planet back at right of PnlGame

**Timer (TmrWhiteBall_Tick)**
If up arrow is pressed then
if white ball is too close to top of PnlGame
bounce white ball backwards to keep it in game area
else
move spaceship 10 up
If down arrow is pressed then 
if whiteball is too close to bottom of PnlGame 
the bounce white ball backwards to keep it in game area.

If a red ball collides with white ball
Take a life 
If blue ball collides with white ball
add a point to score

If lives = 0 then stop the game (by stopping the timers)
Display "You lose"