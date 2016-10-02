In this tutorial, I will show you how to create animations. To do this we create an Animation object, assign it to a Skin, and then give it a sequence of frames to display.

We'll make a new test game for this. First we need to set up our fields:

```JAVA
private StackPane world;
private Scene scene;
private Entity player;
//our directional booleans
private boolean left;
private boolean right;
private boolean down;
private boolean up;
//our animation objects
private Animation walk_left;
private Animation walk_right;
private Animation walk_up;
private Animation walk_down;
```

Then in our setup code, we have our usual Entity setup, along with setup code for the animations:

```JAVA
//create the object
walk_left = new Animation();
//register a skin
walk_left.setSkin(skin);
//add the key frames
walk_left.addFrame(4);
walk_left.addFrame(5);
walk_left.addFrame(4);
walk_left.addFrame(3);
walk_left.setFrame(0);
//tell the animation how many game frames to wait before updating
walk_left.setFrameSkipping(10);
            
//do the same for the other 3 animations
walk_right = new Animation();
walk_right.setSkin(skin);
walk_right.addFrame(7);
walk_right.addFrame(8);
walk_right.addFrame(7);
walk_right.addFrame(6);
walk_right.setFrame(0);
walk_right.setFrameSkipping(10);

walk_up = new Animation();
walk_up.setSkin(skin);
walk_up.addFrame(10);
walk_up.addFrame(11);
walk_up.addFrame(10);
walk_up.addFrame(9);
walk_up.setFrame(0);
walk_up.setFrameSkipping(10);

walk_down = new Animation();
walk_down.setSkin(skin);
walk_down.addFrame(1);
walk_down.addFrame(2);
walk_down.addFrame(1);
walk_down.addFrame(0);
walk_down.setFrame(0);
walk_down.setFrameSkipping(10);
```

And that's it, your animations are ready! To play them, call `setRunning(true);` and to stop them, call `setRunning(false)`. In this particular tutorial, we'll be using the WASD keys to tell what animations will be playing. Our entire sample game looks like this:

```JAVA
package test;

import java.io.IOException;
import java.util.logging.Level;
import java.util.logging.Logger;
import javafx.scene.Scene;
import javafx.scene.input.KeyCode;
import javafx.scene.layout.StackPane;
import management.Engine;
import management.Utils;
import motion.Animation;
import objects.Entity;
import objects.Skin;
import objects.Spawn;

/**
 *
 * @author James
 */
public class Main extends Engine{
    private StackPane world;
    private Scene scene;
    private Entity player;
    //our directional booleans
    private boolean left;
    private boolean right;
    private boolean down;
    private boolean up;
    //our animation objects
    private Animation walk_left;
    private Animation walk_right;
    private Animation walk_up;
    private Animation walk_down;
    
    @Override
    public void init() {
        try {
            world = new StackPane();
            this.scene = new Scene(world, 500, 500);
            
            Skin skin = new Skin();
            skin.setBaseImage(Utils.generateImage("data/skins/human1.png")); //a convenience method using the Utils class, will go over this later
            skin.bufferSkinDef("data/skins/human1_def.png");
            skin.setFrame(0);
            
            player = new Entity(skin);
            player.addToParent(world);
            
            //create the object
            walk_left = new Animation();
            walk_left.setSkin(skin);
            //add the key frames
            walk_left.addFrame(4);
            walk_left.addFrame(5);
            walk_left.addFrame(4);
            walk_left.addFrame(3);
            walk_left.setFrame(0);
            //tell the animation how many game frames to wait before updating
            walk_left.setFrameSkipping(10);
            
            //do the same for the other 3 animations
            walk_right = new Animation();
            walk_right.setSkin(skin);
            walk_right.addFrame(7);
            walk_right.addFrame(8);
            walk_right.addFrame(7);
            walk_right.addFrame(6);
            walk_right.setFrame(0);
            walk_right.setFrameSkipping(10);
            
            walk_up = new Animation();
            walk_up.setSkin(skin);
            walk_up.addFrame(10);
            walk_up.addFrame(11);
            walk_up.addFrame(10);
            walk_up.addFrame(9);
            walk_up.setFrame(0);
            walk_up.setFrameSkipping(10);
            
            walk_down = new Animation();
            walk_down.setSkin(skin);
            walk_down.addFrame(1);
            walk_down.addFrame(2);
            walk_down.addFrame(1);
            walk_down.addFrame(0);
            walk_down.setFrame(0);
            walk_down.setFrameSkipping(10);
            
            this.addKey(KeyCode.W, "up");
            this.addKey(KeyCode.S, "down");
            this.addKey(KeyCode.A, "left");
            this.addKey(KeyCode.D, "right");
            this.registerKeyMap(scene);
            
            this.stage.setScene(scene);
            this.setRunning(true);
        } catch (IOException ex) {
            Logger.getLogger(Main.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
    
    @Override
    public void frame() {
        if(!(left | right | up | down)){
            player.getSkin().setFrame(0);
        }
        walk_left.setRunning(left);
        walk_right.setRunning(right);
        walk_up.setRunning(up);
        walk_down.setRunning(down);
    }
    
    @Override
    public void KeyPressed(String key) {
        switch(key){
            case "up":{
                up = true;
                break;
            }
            case "down":{
                down = true;
                break;
            }
            case "left":{
                left = true;
                break;
            }
            case "right":{
                right = true;
                break;
            }
        }
    }

    @Override
    public void KeyReleased(String key) {
        switch(key){
            case "up":{
                up = false;
                break;
            }
            case "down":{
                down = false;
                break;
            }
            case "left":{
                left = false;
                break;
            }
            case "right":{
                right = false;
                break;
            }
        }
    }
    
    @Override
    public void onSpawning(Spawn spawn, Entity e) {
        
    }
    
    @Override
    public void postPhysicsTick() {
        
    }
    
    @Override
    public void onCollision(Entity e1, Entity e2) {
        
    }
    
}
```

When you run this, you should see our character do a walking animation in the direction of the key you press.

**NOTE:** Animations work at the Skin level, so every entity sharing the same Skin object will also have that animation, and if the animation is playing, it will apply to every Entity with that Skin object. If you want to have Entities with the same skin but have different animations/animation times, you need to create separate Skin and Animation objects for each Entity.