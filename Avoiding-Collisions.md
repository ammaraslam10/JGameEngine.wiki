See the section on [Handling Collisions](https://github.com/ammaraslam10/JGameEngine/wiki/Handling-Collisions) first.

Sometimes, during the movement of an `Object`, we want to detect collisions before they happen so that we don't let the player bump into walls. For these situations, we want to test the collision before it happens.

We start with a wall class that will dynamically generate walls of any size where ever we want
```Java
class DummyWall extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    JGameEngine.CollisionMask mask;
    int width, height;
    public DummyWall(JGameEngine e, int x, int y, int width, int height) { 
	this.e = e; 
	this.x = x; this.y = y; 
	this.width = width; this.height = height;
	name = "Wall";
    }
    @Override public void start() { 
	mask = e.collisionMaskAdd(this, 0, 0, width, height);
    }
}
```
Now we create a moving object that we will call the player. What we want to do is check that there are no object at the position that we are about to move to. if my player is at the position (50, 50) and pressing left will change the position of my player to (40, 50), I want to be sure that there are no objects in between (40,50) and (50,50). We can do this using `List<CollisionMask> collisionBoxTest(double x, double y, double w, double h)`. This will give us a list of objects that are within the rectangle. If there are no Objects (size of list is 0), we can assume that it is safe to move.
```Java
@Override public void update() {
	double movement = 15 * e.deltaTime;
	// Player is pressing left and there is no object from x-movement to movement (eg. if player is at 40 and movement is 3, it will check 37 to 40.
	if(e.keyPressing("left") && e.collisionBoxTest(x - movement, y, movement, 32).size() == 0) 
	    x -= movement;
}
```
Similarly, we can do this for all directions. To make it more clear, I draw all four check locations as well.

Full Code:
```Java
class DummyWall extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    JGameEngine.CollisionMask mask;
    int width, height;
    public DummyWall(JGameEngine e, int x, int y, int width, int height) { 
	this.e = e; 
	this.x = x; this.y = y; 
	this.width = width; this.height = height;
	name = "Wall";
    }
    @Override public void start() { 
	mask = e.collisionMaskAdd(this, 0, 0, width, height);
    }
    @Override public void update() {
	e.drawColor(e.color(255, 50, 50));
	e.drawRect(x, y, width, height);
    }
    @Override public void collision(JGameEngine.Object with) {}
}
class DummyBox extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    JGameEngine.CollisionMask mask;
    public DummyBox(JGameEngine e) { 
	this.e = e;
    }
    @Override public void start() { 
	x = 64; y = 64;
	mask = e.collisionMaskAdd(this, 0, 0, 32, 32);
    }
    @Override public void update() {
	double movement = 15 * e.deltaTime;

        /*
	// draw all collision tests
	e.drawColor(e.color(0, 255, 0));
	e.drawRect(x - movement, y, movement, 32);
	e.drawRect(x + 32, y, movement, 32);
	e.drawRect(x, y  - movement, 32, movement);
	e.drawRect(x, y + 32, 32, movement);
        */

	// Check
	if(e.keyPressing("left") && e.collisionBoxTest(x - movement, y, movement, 32).size() == 0) 
	    x -= movement;
	if(e.keyPressing("right") && e.collisionBoxTest(x + 32, y, movement, 32).size() == 0) 
	    x+= movement;
	if(e.keyPressing("up") && e.collisionBoxTest(x, y  - movement, 32, movement).size() == 0) 
	    y-= movement;
	if(e.keyPressing("down") && e.collisionBoxTest(x, y + 32, 32, movement).size() == 0) 
	    y+= movement;

	e.drawColor(e.color(0, 0, 0));
	e.drawRect(x, y, 32, 32);
    }
    @Override public void collision(JGameEngine.Object with) {
	e.drawText("I am touching " + with.name, 10, 30);    
    }
}
class TutorialGame extends JGameEngine {
    public TutorialGame() {
        this.setWindow("Tutorial Game");
        this.objectAdd(new DummyBox(this)); 
        this.objectAdd(new DummyWall(this, 10, 20, 32, 128)); 
        this.objectAdd(new DummyWall(this, 10, 20, 128, 32)); 
        this.objectAdd(new DummyWall(this, 128 + 10, 20, 32, 128)); 
        this.objectAdd(new DummyWall(this, 10, 128 + 20, 128 + 32, 32)); 
    }
    public static void main(String[] args) {
        TutorialGame t = new TutorialGame();
    }
}
```
Code Output:

<img src="https://user-images.githubusercontent.com/40186412/90026725-1feb2080-dcd1-11ea-8301-537c3d7b46c0.gif" width="500px">