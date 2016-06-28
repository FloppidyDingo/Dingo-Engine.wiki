The Dingo Engine has an Engine class that you extend to make a Game class. This is where the game loop and other things will be handled. Every Dingo game has two classes at the very least. One is the main class to initialize the Engine object, and call the `init()` method. It looks like this:

```JAVA
package test;

import javafx.application.Application;
import javafx.stage.Stage;

public class Test extends Application{
    
    @Override
    public void start(Stage primaryStage) {
        new Main().init();
    }

    public static void main(String[] args) {
        launch(args);
    }
    
}
```

The Main class contains the methods needed by the Engine and runs the game code. Then Game class looks like this:

```JAVA
package test;

import management.Engine;
import objects.Entity;
import objects.Spawn;

public class Main extends Engine{
    
    @Override
    public void frame() { //called whenever a frame is drawn, but before the physics engine begins processing
        
    }
    
    @Override
    public void onSpawning(Spawn spawn, Entity e) { //called when a spawner spawns something, more on that later
        
    }
    
    @Override
    public void postPhysicsTick() { //called when a frame is drawn, but after the physics engine finishes processing
        
    }
    
    @Override
    public void onCollision(Entity e1, Entity e2) { //called when the physics engine detects a collision, more on that later
        
    }
    
    @Override
    public void init() { //called when the game starts up
        
    }
    
}
```

To start the Dingo Engine's magic, there is one method you need to call before anything else. In your init code should be `this.start();`. Calling that starts the Dingo Engine and initializes all of the main objects. To start the routine calling of the `frame()` method, you need to call `this.setRunning(true);`.

In the next tutorial, I'll discuss the pre-declared objects and show how to configure the Engine's inner workings through settings!