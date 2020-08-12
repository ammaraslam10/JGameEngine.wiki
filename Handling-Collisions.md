`Collision Masks` can be added to Objects. A `Collision Mask` is an area around an Object that will trigger a collision. Objects need to implement `JGameEngine.Collision` class and implement the abstract method `void collision(JGameEngine.Object with)`. 
Whenever two collision masks overlap,  this function is called with the reference of the object that collided. 

_Note: A `Collision Mask` can be drawn by the `debug()` method of `JGameEngine.CollisionMask` class.
All collisions can be drawn by the method `collisionMaskDebug()` of JGameEngine_

Let us make a simple dummy box 
```Java
class DummyBox extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    JGameEngine.CollisionMask mask;
    public DummyBox(JGameEngine e) { 
	this.e = e;
    }
}
```
After this, we will implement all of the abstract methods.. In the start method, we create and add a `CollisionMask` to the game space, the position of the mask will be relative to the position of the object. Adding a mask at 0, 0 in this context means to add a mask at a distance of 0, 0 from the object's x, y position.
```Java
@Override public void start() { 
	mask = e.collisionMaskAdd(this, 0, 0, 32, 32);
}
```
Finally, we handle movements and draw a rectangle [https://github.com/ammaraslam10/JGameEngine/wiki/Moving-an-Object-(Keyboard)]((Look here)) but we need to do another thing, we need to define an action that will happen as long as the collision is occuring
```Java
@Override public void collision(JGameEngine.Object with) {
	e.drawText("I am touching " + with.name, 10, 30);
}
```
Similarly, we can create another box that is static but also has a `Collision Mask`
```Java 
class HappyBox extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine.CollisionMask mask;
    @Override public void start() { 
	mask = e.collisionMaskAdd(this, 0, 0, 64, 64);
    }
    @Override public void update() {
	e.drawRect(x, y, 64, 64);
    }
```

Full Code:
```Java
class DummyBox extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    JGameEngine.CollisionMask mask;
    public DummyBox(JGameEngine e) { 
	this.e = e;
    }
    @Override public void start() { 
	mask = e.collisionMaskAdd(this, 0, 0, 32, 32);
    }
    @Override public void update() {
        if(e.keyPressing("left")) x -= 15 * e.deltaTime;
	if(e.keyPressing("right")) x+= 15 * e.deltaTime;
	if(e.keyPressing("up")) y-= 15 * e.deltaTime;
	if(e.keyPressing("down")) y+= 15 * e.deltaTime;
	
	e.drawRect(x, y, 32, 32);
    }
    @Override public void collision(JGameEngine.Object with) {
	e.drawText("I am touching " + with.name, 10, 30);
    }
}
class HappyBox extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    JGameEngine.CollisionMask mask;
    public HappyBox(JGameEngine e) { 
	this.e = e;
    }
    @Override public void start() { 
	mask = e.collisionMaskAdd(this, 0, 0, 64, 64);
	x = 200;
	y = 200;
    }
    @Override public void update() {
	e.drawColor(e.color(255, 100, 100));
	e.drawRect(x, y, 64, 64);
    }
    @Override public void collision(JGameEngine.Object with) {}
}
class TutorialGame extends JGameEngine {
    public TutorialGame() {
        this.setWindow("Tutorial Game");
        this.objectAdd(new DummyBox(this)); 
        this.objectAdd(new HappyBox(this)); 
    }
    public static void main(String[] args) {
        TutorialGame t = new TutorialGame();
    }
}
```
Code Output:

<img src="https://user-images.githubusercontent.com/40186412/90020341-2ecdd500-dcc9-11ea-9a4e-0b2f649ca61a.gif" width="500px">