Here's a visual representation of what a Camera represents:

<img src="https://user-images.githubusercontent.com/40186412/90037108-37300b00-dcdd-11ea-8ece-d225aa92870d.png" height="300px">

The Camera is an Object that can be attached to another Object (i.e. Player). This will cause the object to be followed by the camera such that the object always appears to be stationary and the environment appears to be moving.

If we set it to follow at an offset of (0, 0) i.e. `e.cameraFollow(this, 0 , 0)` the box will appear at top left corner. We want the object to be at the center of the screen, so we take the help of `cameraWidth()` and `cameraHeight()`, these methods give information about how much the camera can see (If `cameraDistance` isn't set, this size is the same is the size of the window)

A negative offset of half of window width (`-(e.cameraWidth() / 2)`) means that the camera is placed at half window behind the object. We also need to account for the size of our Object. Adding half of the object size to the offset will put it exactly at the center of the window.
```Java
@Override public void start() { 
	e.cameraFollow(this, -(e.cameraWidth() / 2) + 16, -(e.cameraHeight() / 2) + 16);
}
```

Now as we move the Object, we see that the Object appears stationary but the surroundings appear to be moving
```Java
@Override public void update() {
	double movement = 15 * e.deltaTime;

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
```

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
	e.cameraFollow(this, -(e.cameraWidth() / 2) + 16, -(e.cameraHeight() / 2) + 16);
    }
    @Override public void update() {
	double movement = 15 * e.deltaTime;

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
    @Override public void collision(JGameEngine.Object with) { }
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

<img src="https://user-images.githubusercontent.com/40186412/90033757-41e8a100-dcd9-11ea-8df3-a47900ae6c29.gif" width="500px">