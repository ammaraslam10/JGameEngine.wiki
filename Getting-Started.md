## Testing it out
Here a class `dummyClock` is made that extends from JGameEngine.Object. All objects that want to use the [Game Loop](#) must extend to this object.


The abstract methods `start()` and `update()` need to be implemented afterwards. The `start()` method is called when the object is added to the game. `update()` is called at a regular interval automatically when the object is present in the game. This `update()` method is perfect for code that needs to be run at a regular interval. You can imagine a `while(true)` loop running inside which the `update()` of each object is called.
The code afterwards sets the font size and draws the current time in milliseconds at the center of the window.

```java
class dummyClock extends JGameEngine.Object {
    JGameEngine e;
    public dummyClock(JGameEngine e) { 
        this.e = e; 
    }

    @Override public void update() {
        String time = String.valueOf(System.currentTimeMillis());
        e.textSize(64);
        e.drawText(time, 
              e.cameraWidth() / 2 - e.textWidth(time) / 2, 
              e.cameraHeight() / 2);
    }

    @Override public void start() {} // We will use this in the future
}
```
Now we define the main class ClockTest that extends to JGameEngine. This object will control the Game essentially. Here, the class creates a new window with the title "JGameEngine test" and adds an object of the class `dummyClock` that was discussed above. The `start()` and `update()` only run when the Object is added using `objectAdd()` method!

```java
class ClockTest extends JGameEngine {
    public ClockTest() {
        this.setWindow("JGameEngine test");
        this.objectAdd(new dummyClock(this)); 
    }
    public static void main(String[] args) {
        ClockTest c = new ClockTest();
    }
}
```

Running this, you can see that the "clock" automatically updates because the Game Engine is constantly calling the `update()` method of dummy clock

<img src="https://user-images.githubusercontent.com/40186412/89790859-fea4fb80-db3b-11ea-8349-1353b93850e7.png" width="500px">
