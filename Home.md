Welcome to the Dingo-Engine wiki!

Here you will find tutorials as to how to use the Engine, how to make a sample game, and some tips and tricks to make the most out of the Engine. These tutorials aren't finished, and are slowly being added over time.

For all sample code, there must be this code in a Test class, and that must be the main class that Java runs.

```JAVA
package test;

import javafx.application.Application;
import javafx.stage.Stage;

/**
 *
 * @author James
 */
public class Test extends Application{
    
    @Override
    public void start(Stage primaryStage) {
        new Main().start();
    }

    public static void main(String[] args) {
        launch(args);
    }
    
}
```

In order to use the Dingo Engine or run any of the test classes in this wiki, you must have Java 8.0 or later installed. The engine has been tested on Windows only, but it most likely will work on other systems too. If any test class doesn't work the way it's described in the wiki, first make sure you copied the code EXACTLY. Also check that if the test case uses any resources, you have those resources in the correct directory RELATIVE TO THE RUNNING PROGRAM. All test resources can be downloaded from the github repo undo "Resource". Then make sure you have the latest copy of the engine binaries and any tool kits used.

If you have any questions or if there is anything unclear/borken about any tutorial, then feel free to open an issue request and I'll get to it as soon as I can.