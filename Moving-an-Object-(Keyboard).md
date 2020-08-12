Imagine that there's a simple box that needs to be moved around by the keyboard directional keys. We want to check if a keyboard key is being held down and if that is the case, change the position of the object accordingly.
We create a box and save the reference to the `JGameEngine` Object by the constructor, this will be used a lot.

There's also an `update()` method that's overridden. This is called every frame. It is essentially a `loop`. Here, we keep drawing a rectangle.
```Java
class DummyBox extends JGameEngine.Object {
    JGameEngine e;
    public DummyBox(JGameEngine e) { 
        this.e = e; 
    }
    @Override public void update() {
	e.drawRect(x, y, 32, 32);
    }
}
```
We can check if a keyboard button is being held through the `keyPressing(String)` method of the engine. The parameter takes in the name of the key that needs to be checked. We check all of the directional keys (left, right, up, down) and add or subtract some amount to the position of the box.

```Java 
if(e.keyPressing("left")) {
    x -= 30 * e.deltaTime; 
}
```
The amount `30 * e.deltaTime` has a reason. The 30 is an arbitrary number; deltaTime is the amount of time that took the previous iteration of the [Game Loop](#) to run. This is important because all iterations of the game loop will take different amount of time to run, but we want our movement to appear smooth regardless of the delay.


Full Code:
```Java
class DummyBox extends JGameEngine.Object {
    JGameEngine e;
    public DummyBox(JGameEngine e) { this.e = e; }

    @Override public void update() {
        if(e.keyPressing("left")) x -= 30 * e.deltaTime;
	if(e.keyPressing("right")) x+= 30 * e.deltaTime;
	if(e.keyPressing("up")) y-= 30 * e.deltaTime;
	if(e.keyPressing("down")) y+= 30 * e.deltaTime;
	
	e.drawRect(x, y, 32, 32);
    }
    @Override public void start() { }
}
class TutorialGame extends JGameEngine {
    public TutorialGame() {
        this.setWindow("Tutorial Game");
        this.objectAdd(new DummyBox(this)); 
    }
    public static void main(String[] args) {
        TutorialGame t = new TutorialGame();
    }
}
```
Code Output:

<img src="https://user-images.githubusercontent.com/40186412/89794096-05357200-db40-11ea-80c7-a6f609490f16.gif" width="500px">