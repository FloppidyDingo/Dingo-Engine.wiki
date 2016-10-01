This tutorial has lots of parts to it, so I'll take it piece by piece and explain everything that is going on. We are going to make a few changes to the code from last tutorial. First, we have to add a few global fields.

```JAVA
    private Entity player;
    private boolean left;
    private boolean right;
```

The player field is our e1 from earlier. We'll need it to be a field later on. The two booleans will be used for moving our player around.

The next thing we need to change is our setup code:

```JAVA
    @Override
    public void init() {
        try {
            world = new StackPane();
            this.scene = new Scene(world, 500, 500);
            
            Skin skin = new Skin();
            skin.setBaseImage(new ImageView(new Image(new File("data/skins/human1.png").toURI().toURL().toString())));
            skin.bufferSkinDef("data/skins/human1_def.png");
            skin.setFrame(0);
            
            //create a skin for the floor
            Skin floor_skin = new Skin();
            floor_skin.setBaseImage(new ImageView(new Image(new File("data/skins/floor.png").toURI().toURL().toString())));
            floor_skin.bufferSkinDef("data/skins/floor_def.png");
            floor_skin.setFrame(0);
            
            player = new Entity(skin);
            player.setMass(1);
            player.setID("player"); //set the ID of the player entity, required for physics to work
            player.addToParent(world);
            
            Entity floor = new Entity(floor_skin);
            floor.setMass(0); //set the mass to 0 to remain static
            floor.setY(50);
            floor.setID("foor"); //set ID of floor entity
            floor.addToParent(world);
            
            //add our two entities to the physics engine
            phy.getEntityList().add(player);
            phy.getEntityList().add(floor);
            this.phy.setMode(Physics.PLATFORMER); //activate gravity mode physics
            this.phy.setGravity(1); //set the gravity force
            this.phy.setTerminalVelocity(1000); //set the highest gravity velocity pretty high
            
            //set up keys for basic movement
            this.addKey(KeyCode.W, "jump");
            this.addKey(KeyCode.A, "left");
            this.addKey(KeyCode.D, "right");
            //register the scene's key listener to the kay mapper
            this.registerKeyMap(scene);
            
            this.stage.setScene(scene);
            this.setRunning(true);
        } catch (IOException ex) {
            Logger.getLogger(Main.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
```

In order to demonstrate the physics engine, we create a second floor entity. This is covered in the previous tutorial. We set the floor's mass to 0 so that gravity has no effect on it. We set our player's mass to 1. Mass in the Dingo Engine has no specific units. We also give the entities their own IDs so the physics engine can tell them apart. An exception will occur if an entity does not have an ID and is registered to the physics engine.

The floor entity will need these two images in your data/skins/ folder, saved as floor.png and floor_skin.png:

![](https://floppidydingo.github.io/images/DingoEngineWiki/floor.png)
![](https://floppidydingo.github.io/images/DingoEngineWiki/floor_def.png)

Next up we add our two entities to the physics engine, and we set up the physics settings. We set it to platformer mode to enable gravity, set the gravity to 1 (again, gravity uses arbitrary units), and set the terminal velocity very high. Terminal velocity is a setting that stops the gravity effect on an entity if that entity is moving faster than the terminal velocity. This is pretty low by default, so we set it insanely high to show the gravity at work.

Third, we map some keys to the Engine's internal key mapper. When a key is pressed/released, the mapper calls the corresponding `KeyPressed(String key)` or `KeyReleased(String key)`, where key is the string we attached to the physical key. We have to register our Scene with the key mapper, since it uses JavaFX key listeners.

Next up, we change our keylistener methods:

```JAVA
    //set up the key handlers
    @Override
    public void KeyPressed(String key) {
        switch(key){
            case "jump":{
                player.getDir().setY(-15);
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
```

When a key is pressed / released, a boolean is changed to indicate which direction our player should be moving. If jump is pressed, a force is applied to the player to push him up. For directional movement, we also have to change our main loop:

```JAVA
    @Override
    public void frame() {
        if(left){
            player.getDir().setX(-5);
        }else if(right){
            player.getDir().setX(5);
        }else{
            player.getDir().setX(0);
        }
    }
```

When left is true, a force is applied to the player pushing him left. When right is true, a force is applied pushing the player right. The player is halted if neither of them are true.

Putting all of this code together, we get this:

```JAVA
package test;

import java.io.File;
import java.io.IOException;
import java.util.logging.Level;
import java.util.logging.Logger;
import javafx.scene.Scene;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
import javafx.scene.input.KeyCode;
import javafx.scene.layout.StackPane;
import management.Engine;
import motion.Physics;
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
    private boolean left;
    private boolean right;
    
    @Override
    public void init() {
        try {
            world = new StackPane();
            this.scene = new Scene(world, 500, 500);
            
            Skin skin = new Skin();
            skin.setBaseImage(new ImageView(new Image(new File("data/skins/human1.png").toURI().toURL().toString())));
            skin.bufferSkinDef("data/skins/human1_def.png");
            skin.setFrame(0);
            
            //create a skin for the floor
            Skin floor_skin = new Skin();
            floor_skin.setBaseImage(new ImageView(new Image(new File("data/skins/floor.png").toURI().toURL().toString())));
            floor_skin.bufferSkinDef("data/skins/floor_def.png");
            floor_skin.setFrame(0);
            
            player = new Entity(skin);
            player.setMass(1);
            player.setID("player"); //set the ID of the player entity, required for physics to work
            player.addToParent(world);
            
            Entity floor = new Entity(floor_skin);
            floor.setMass(0); //set the mass to 0 to remain static
            floor.setY(50);
            floor.setID("foor"); //set ID of floor entity
            floor.addToParent(world);
            
            //add our two entities to the physics engine
            phy.getEntityList().add(player);
            phy.getEntityList().add(floor);
            this.phy.setMode(Physics.PLATFORMER); //activate gravity mode physics
            this.phy.setGravity(1); //set the gravity force
            this.phy.setTerminalVelocity(1000); //set the highest gravity velocity pretty high
            
            //set up keys for basic movement
            this.addKey(KeyCode.W, "jump");
            this.addKey(KeyCode.A, "left");
            this.addKey(KeyCode.D, "right");
            //register the scene's key listener to the kay mapper
            this.registerKeyMap(scene);
            
            this.stage.setScene(scene);
            this.setRunning(true);
        } catch (IOException ex) {
            Logger.getLogger(Main.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
    
    @Override
    public void frame() {
        if(left){
            player.getDir().setX(-5);
        }else if(right){
            player.getDir().setX(5);
        }else{
            player.getDir().setX(0);
        }
    }
    
    //set up the key handlers
    @Override
    public void KeyPressed(String key) {
        switch(key){
            case "jump":{
                player.getDir().setY(-15);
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

When you run this, you should see our player from before and a green floor. You can move him with A and D, and W makes him jump. Just try not to fall off the floor, it's pretty difficult to get him back. You can jump in mid air making him fly.