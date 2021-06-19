This code might look a bit daunting at first. Animation is just a set of images that move really fast to give the illusion of motion. Here we have a set of slime animation (these assets can be found by a simple "rpg maker character sheet" or "rpg maker monster sheet" search on the Internet, there are free to use resources available too)

Left:

<img src="https://user-images.githubusercontent.com/40186412/89796554-3b282580-db43-11ea-8556-71e10babe9c0.png">

Right:

<img src="https://user-images.githubusercontent.com/40186412/89796629-5135e600-db43-11ea-844f-407a110b8684.png">

.

The engine can automatically split a grid of images into sub-images for animation. here it is specified that player1l.png has a grid of 1 image(s) of size 32px vertically and 4 images of size 32px horizontally. This image will now be ready for animation. `sprite_up` and `sprite_down` could also be done for more control.
```Java
sprite_left = e.sprite(this, "player_1l.png", 1, 32, 4, 32);
sprite_right = e.sprite(this, "player_1r.png", 1, 32, 4, 32);
```

Keyboard events have been discussed before already. Here, we draw `sprite_left` if the left key is being pressed or the up key is being pressed and `sprite_right` if the any other key is being pressed. Note that when a grid of images is defined as a sprite, they animate automatically according to the `image_speed`

```Java
if(e.keyPressed("left") || e.keyPressed("up"))
    e.spriteDraw(sprite_left);	
else
    e.spriteDraw(sprite_right);
```

But what if no keyboard key is being pressed? in that case we set the `image_speed` to 0, else if a key is being pressed, we want a decent animation speed. If the animation speed is 0, the image will not change! Needless to say that the animation speed can be controlled on the fly using this variable. The current animation frame may also be selected using the `image_index` variable.

```Java
if(!(e.keyPressing("left") || e.keyPressing("right") || e.keyPressing("up") || e.keyPressing("down"))) {
    sprite_left.image_speed = 0;
    sprite_right.image_speed = 0;
} else {
    sprite_left.image_speed = 0.75;
    sprite_right.image_speed = 0.75;	    
}
```

Full Code:

```Java
class DummyBox extends JGameEngine.Object {
    JGameEngine e;
    JGameEngine.Sprite sprite_left, sprite_right;
    public DummyBox(JGameEngine e) { 
	this.e = e;
	sprite_left = e.sprite(this, "player_1l.png", 1, 32, 4, 32);
	sprite_right = e.sprite(this, "player_1r.png", 1, 32, 4, 32);
    }
    @Override public void update() {
        if(e.keyPressing("left")) x -= 15 * e.deltaTime;
	if(e.keyPressing("right")) x+= 15 * e.deltaTime;
	if(e.keyPressing("up")) y-= 15 * e.deltaTime;
	if(e.keyPressing("down")) y+= 15 * e.deltaTime;
	
	if(e.keyPressed("left") || e.keyPressed("up"))
	    e.spriteDraw(sprite_left);	
	else
	    e.spriteDraw(sprite_right);
	
	if(!(e.keyPressing("left") || e.keyPressing("right") || e.keyPressing("up") || e.keyPressing("down"))) {
	    sprite_left.image_speed = 0;
	    sprite_right.image_speed = 0;
	} else {
	    sprite_left.image_speed = 0.75;
	    sprite_right.image_speed = 0.75;	    
	}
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

<img src="https://user-images.githubusercontent.com/40186412/89798045-1a60cf80-db45-11ea-8d73-f8395874b410.gif" width="500px">