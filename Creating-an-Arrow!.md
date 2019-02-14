# 🔌 What can these fandangled Arrows even do?
Well, fellow human, let me tell you all about it. Arrows can do literally anything a Discord bot can do! Every single Arrow gets access to the _super secret Quiver Arrow library_ as well as all of [Discord JDA](https://github.com/DV8FromTheWorld/JDA) (Quiver's Discord wrapper)! That means Arrows can be very powerful and add totally new features to Quiver with ease!

# 🏹 Gee, that's amazing! How do I make one?
Making an Arrow is very simple! However, you should know Java quite well before making one since the process involves writing Java code. So, fire up an IDE of your choice (or heck, even use a text editor), and make a new class for your Arrow. 

1. Import the latest [Quiver JAR](https://nestedvariables.tk/quiver) as a dependency.
2. Go back to the class you created and make it implement `Arrow`.
3. Create a new `ArrowObject` and name it something like `arrow`.
4. Let's make two new methods. Make one called `load()` and the other called `unload()`. These run whenever you... well, it's self explanatory really.
5. Alright, let's make an `ArrowBuilder`. Create one by typing `ArrowBuilder builder = new ArrowBuilder("name", "description", "author", "version");` inside of `load()`. Fill in `name`, `description`, `author`, and `version` with information about your Arrow.
6. Let's add a listener in a new class! Learn how to do that [here](https://youtu.be/jGrD8AZfTig) (it's a standard [Discord JDA](https://github.com/dv8fromtheworld/JDA) thing... also _shameless plug_).
7. Now, register that new listener class by typing `builder.addListener(new nameOfListenerClass())` right under your `ArrowBuilder`. This will register the listener with Quiver.
8. It's time to build the `ArrowBuilder`! Under the listener register line, type `arrow = builder.build()`. This will register everything and allow the Arrow to work on startup!
9. Home stretch. Export the JAR file (no need to pack dependencies into it) and put it in Quiver's `arrows` folder. Start up Quiver and.... BAM 💥.

### 📋 Or, if you like copy-pasting...
```java
package com.example.StarterArrow;

import nestedvar.Quiver.arrow.Arrow;
import nestedvar.Quiver.arrow.ArrowBuilder;
import nestedvar.Quiver.arrow.ArrowObject;

public class StarterArrow implements Arrow {

	public static ArrowObject arrow;
	
        // Ran when the Arrow is started
	public void load() {
		ArrowBuilder builder = new ArrowBuilder(
			"Sample Arrow", 
			"A template for Arrows!", 
			"Mykyta", 
			"1.0"
		);
		builder.addListener(new StarterListener());
		arrow = builder.build();
	}

        // Ran when the Arrow is shutting down
	public void unload() {
		System.out.println("Unloaded!");
	}
}
```

# 🎯 Now what?
Now that you've made your _glorious_ Arrow, you can share it with the world! Visit the [Arrow repository](https://nestedvariables.tk "Coming Soon!") that we have set up for Quiver and you'll be able to upload it there. If you'd like to use your custom Arrow with a non-self-hosted version of Quiver, you can get [Quiver Bullseye](https://nestedvariables.tk "Coming Soon!") and get the ability to upload custom arrows for any one of your servers!
