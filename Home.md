## Welcome to the Bird_Simulator_2016 Wiki
Bird Simulator 2016 is an action/adventure platforming game designed in java 7. 
It was designed as the Rider Team's second project for CIS 422 taught by Professor 
Michal Young at the University of Oregon (spring term, 2016).

## Team Name: "The Riders"

#### Mission Statement:

The Riders are committed to creating a game that is fun to play, and portable across
systems that use java. 

### Team Overview:

#### Jacob Brown

    Duties: Artist, Graphics Development, Lead Game Designer, Engine Development*

        * Initial infrastructure, Mainloop

#### Zhibin Zhang

    Duties: Graphics Development

#### Conor Tracey

    Duties: Engine Development*, Game Designer

        * Bird abilities and movement, entity interaction

## System Overview:

    Bird_Simulator_2016 utilizes a classic Model-View-Controller style architecture.

## User Manual:

    Controls:
        W - Jump
        A - Move left
        D - Move right
        K - glide
        S - Divebomb (if gliding)

## Planning & History

### Weekly Milestones:

### Actual Process:

### Developer Logs: 

####Zhibin Zhang:
4/25-5/2: decide to make a bird game;
          initial research on architecture design;
          learning kilobolt tutorials.
5/3-5/5: researches on graphics library; initial candidate - OpenGL
5/6: quit using openGL
5/14: write BirdGamePackage.Main - loadMap().
5/15: figure out how to run java applet project through terminal instead of eclipse; 
      solve dependency problem by switching UI from eclipse to browser.
5/18-5/19: update loadMap()
           write background.java (background cannot be scrolling) and correspondingly update Main.java;
5/
     


####Jacob Brown:

5/?:
     Set up game framework so everyone can start working on it.

5/14:
     I created a walk cycle for the bird in GraphicsGale.

5/16:
     Created one of the enemies (a weak robot), and made animations for the bird gliding and transforming into his dive-bomb pose. Looks really neat.

5/18:
     Met up with team to help each other out. Conor made some neat controls for the bird, Zhibin worked on Backgrounds. I worked on illustrating the background image.

5/20:
     Currently working on background illustration. Created tile images to use.

5/24 - 5/26:
     Put early collision detection in for bird (not great, but it'll do). Put in tile system. Made it so you can scroll both ways. Adapted Conor's Enemy classes and created two enemy objects in the game so far as a test. Added all the animation frames. Finalized background (again, not great, but it'll do). So very tired.


####Conor Tracey:

4/25-5/2: 

        Decided on project: Action/Adventure game with Bird protagonist
        Discussed architecture / project proposal / project plan
        Composed project proposal

5/2-5/9:

        Completed java game making tutorial
        Made git repo

5/15:
    
    Resolved to start keeping better logs.

    Updated src/Bird.java
	    src/readme

    Created src/Entity.java
	    src/Environment.java
	    changelog.txt

    - Some of the logic of Bird.java (i.e. coordinate position information, and velocity information, as well
        as the functions used to update position) was useful for general purposes, so I moved it to a    
        superclass
        called Entity.java which can be used to create other NPCs or objects besides Bird.
    - I also created a small class to hold important Environment variables (i.e. where the bottom-top / left-
        right edges of the map are) so they can be accessed from throughout the engine, and freely updated 
        from 1 place.
    - I also created a changelog for us to use to keep track of what changes have already been made.

5/18:
    
    Removed changelog.txt

    Added developer logs to developer log section of wiki.  

    Updated updated_src/BirdGamePackage/Bird.java
        updated_src/BirdGamePackage/Entity.java
        updated_src/BirdGamePackage/Environment.java
        updated_src/BirdGamePackage/Main.java

    - Realized changelog.txt is useless because Professor Young doesn't want anything in a .txt format. Moved
        changelog.txt to Developer Log section of wiki.
    - Added a double jump feature to the Bird.jump() method
    - Added a method Bird.glide() which allows the bird to glide
    - Updated classes that affect bird to support double jump and glide functionality

5/19:

    Updated updated_src/BirdGamePackage/Bird.java
            updated_src/BirdGamePackage/Main.java

    - Noticed in latest Main.java commit, some imports were forgotten that were keeping the code from working. 
        fixed this.
    - Noticed an issue in Bird.java that caused the bird to slide when you jumped, then glided, then double  
        jumped fixed this.

5/20:

    Updated updated_src/BirdGamePackage/Bird.java
            updated_src/BirdGamePackage/Main.java
            updated_src/BirdGamePackage/Environment.java

    - Fixed an issue where rapidly tapping the A[move left] and D[move right] keys caused the bird to stop. Then
        fixed some issues that resulted from fixing this issue.
    - Fixed an issue where the gliding feature stopped movement after touching the ground. 
    - Implemented dive bomb ability for bird.
    - Did some work on the wiki.

5/24:

    Created Enemy,java
            Robot_weak.java
            Robot_helmet.java
            Robot_fire.java

    Updated Bird.java
            Entity.java
            Main.java

    - Created enemies
    - changed entity to accommodate Enemy.java
    - changed bird and main to allow them to interact with Enemy.java

5/25:

    - unified package name
    - worked on collision 
    - made an enemies list in Environment.java