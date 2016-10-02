The Entity is the base of all visual objects in the Dingo Engine. So it's very important to know how to use them. But first, we need to go over Skins, which give objects a visual look to them.

# Skins

To make a skin object, you first need two images, a skin and a definitions image. We'll go over how to make these later on. For now, we'll use the test data images, saved as human1.png and human1_def.png:

![](https://floppidydingo.github.io/images/DingoEngineWiki/human1.png)
![](https://floppidydingo.github.io/images/DingoEngineWiki/human1_def.png)

To create a Skin, we initialize a Skin object:

```JAVA
Skin skin = new Skin();
```

This object is blank, with no images set to it. We assign the two required images like this:

```JAVA
skin.setBaseImage(new ImageView(new Image(new File("data/skins/human1.png").toURI().toURL().toString()))); //set the base image to create our skin from.
skin.bufferSkinDef("data/skins/human1_def.png"); //register a frame definition image to the skin, splitting the base image into its individual frames.
//Don't worry, even though the Javadoc says not to use this yet, it's fully functional so go ahead and use it.
skin.setFrame(0); //Set the frame to 0. The base image is not updated to its proper frames until you tell it what frame to display.
```

# Entities

Now we have our skin! But a skin is useless without an entity to attach to, so let's make one:

```JAVA
Entity e1 = new Entity(skin);
```

As you can see, the skin object we created earlier is passed as an argument to the Entity constructor. There are three constructors, the remaining two will be discussed later. But all of them require a Skin object as an input. THIS CANNOT BE NULL. You can't have an Entity without a skin, or else you will get a big fat error.

Now that we have covered Skins and Entities, let's combine the two (along with some other bits and pieces) and make our test class.

```JAVA
package test;

import java.io.File;
import java.io.IOException;
import java.util.logging.Level;
import java.util.logging.Logger;
import javafx.scene.Scene;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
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
    //it is recommended to have these two fields in your game, it makes life easier
    
    @Override
    public void init() {
        try {
            world = new StackPane();
            this.scene = new Scene(world, 500, 500);//create a "game" Scene with size of 500 by 500.
            
            Skin skin = new Skin();
            skin.setBaseImage(new ImageView(new Image(new File("data/skins/human1.png").toURI().toURL().toString())));
            skin.bufferSkinDef("data/skins/human1_def.png");
            skin.setFrame(0);
            
            Entity e1 = new Entity(skin);
            e1.addToParent(world); //add the entity to the world
            
            this.phy.setMode(Physics.TOP_DOWN); //disable gravity on the physics engine by taking it out of platformer mode
            
            this.stage.setScene(scene); //set the Engine scene to the scene we created
            this.setRunning(true); //initialize the Engine
        } catch (IOException ex) {
            Logger.getLogger(Main.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
    
    @Override
    public void frame() {
        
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
    
    @Override
    public void KeyPressed(String key) {
        
    }

    @Override
    public void KeyReleased(String key) {
        
    }
}
```

If all is well, you should see a person in a blank world.