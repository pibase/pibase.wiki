# Creating your first piBase plugin
This tutorial will show you the basics on how to make your very own piBase plugin.
## Plugins vs Scripts
There are two types of ways you can interact with the Raspberry Pi using piBase. Plugins are made with Java and can be enhanced with HTML. Scripts are made with a simple piBase language and should only be used for basic operations.

The difference between scripts and plugins is that plugins are loaded and ran as native Java code. Scripts are interpreted by the piBase Core. That being said, they both have different uses.
## Setting up your environment
**(Already know the basics of IDEs and Java? Skip to "Setting up the Build Path")**
For this tutorial, we will be using Eclipse to create our plugin. Other IDEs (integrated development environments) can be used as well.

Visit the [Eclipse website](www.eclipse.org) to download Eclipse. We recommend the [Eclipse IDE for Java EE Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/marsr) for developing piBase applications.

Once you've opened the application, select a location where you would like to save your projects. 
![](http://puu.sh/j4gLI/651f89feb2.png)

Wait for the application to re-launch, and click the "workbench" button if you see a welcome screen.

You should now see a screen like this:
![](http://puu.sh/j4gQP/3b4cd895f6.png)

Select **File** > **New** > **Project** and you should see a "New Project" window. Select _Java Project_ from the menu.

Give your project a name. We'll be using "piTutorial" as an example. If you have the option, set the execution environment JRE to JavaSE-1.7. If you don't have that option, **make sure the Raspberry Pi you are programming for has the same version of Java you have (or later).**

*These are the project settings we will be using:*

![](http://puu.sh/j4hKk/438a52d883.png)

Click *Finish*. If you are prompted to switch perspectives, simply click *No*.
Opening up the triangles next to your project name will allow you to see all of your project's files.

![](http://puu.sh/j4hTd/d786f976c6.png)

You're ready to move on!

## Setting up the Build Path
You will need [a copy of piBase](https://github.com/pibase/pibase/releases/tag/latest) and [the **core** .jar from piBase-jspf](https://github.com/pibase/jspf/releases/tag/latest). Save these somewhere you'll never move.

Next, right-click on your project in Eclipse and choose *Configure Build Path* from the *Build Path* menu.

![](http://puu.sh/j4iaA/6e134fc552.png)

Select the *Libraries* tab and click *Add External JARs...*.
Add the two .jar files you downloaded.
Click *OK*.

You are now ready to start developing plugins!

## The Main Class
The Main Class for our plugin is what piBase Core will look at to load our plugin. Let's create it now!

Right click on *src* under your project, and choose **New** > **Class** (If you don't see it, click on the triangle next to your project)

In the *package* field, we need to set up our package.

I will be using `com.justinoboyle.pibase.example.main` as my package. Keep in mind, **your package name must be unique to you and your plugin!**

In the *class name* field, we will be typing the name of our class. I will be using `TutorialCore` as my class name.

Click *Finish*!

Your code will start out looking something like this:

```java
package com.justinoboyle.pibase.example.main;

public class TutorialCore {

}
```

We're going to need to tell piBase that this is our main class.
First, we have to add `@PluginImplementation` above our class declaration. We're also going to have to change our class declaration from `public class TutorialCore` to `public class TutorialCore implements PiPlugin`.

Import what you need with the keyboard shortcut `CMD/CTRL/SUPER + Shift + O`. Our class file should now look like this:

```java
package com.justinoboyle.pibase.example.main;

import com.justinoboyle.pibase.core.java.plugin.PiPlugin;

import net.xeoh.plugins.base.annotations.PluginImplementation;

@PluginImplementation
public class TutorialCore implements PiPlugin {
	
}
```

You'll probably notice that `TutorialCore` has an error. If you mouse over it, you'll notice that it's telling us that we haven't implemented everything we need to. Click on *Add unimplemented methods*. (If you don't see it, simply type the methods shown in examples.

Our class file should now look like this:
```java
package com.justinoboyle.pibase.example.main;

import com.justinoboyle.pibase.core.java.plugin.PiPlugin;

import net.xeoh.plugins.base.annotations.PluginImplementation;

@PluginImplementation
public class TutorialCore implements PiPlugin {
    
    @Override
    public void onEnable() {
    }

    @Override
    public void onDisable() {
    }
    
    @Override
    public boolean onCommand(String name, String[] args) {
        return false;
    }
	
}
```
**If you see a bunch of comments signaled by `/*` and `*/`, that's OK, just delete them.**

***

Let's take a look at what some of the methods do. You can find documentation on the wiki, however listed below will be concise versions:

### void onEnable()
The onEnable method is triggered when the plugin is loaded, most commonly when the core application starts. This is useful for setting up things for your plugin.

### void onDisable()
The onDisable method is triggered when the plugin is un-loaded, most commonly when the core application shuts down. This is useful for shutting down elements in your plugin.

### boolean onCommand(String name, String[] args)
The onCommand method is triggered when a command is entered into the console or via a script.

***

Okay, let's add a couple print messages when our plugin loads and unloads, using `System.out.println(string);`:

```java
package com.justinoboyle.pibase.example.main;

import com.justinoboyle.pibase.core.java.plugin.PiPlugin;

import net.xeoh.plugins.base.annotations.PluginImplementation;

@PluginImplementation
public class TutorialCore implements PiPlugin {
    
    @Override
    public void onEnable() {
        System.out.println("[TutorialPlugin] Tutorial Plugin has been enabled!");
    }

    @Override
    public void onDisable() {
        System.out.println("[TutorialPlugin] Tutorial Plugin has been disabled!");
    }
    
    @Override
    public boolean onCommand(String name, String[] args) {
        return false;
    }
	
}
```
Great! Let's move onto making a command.

## Commands
Commands are a vital part in making your plugin easy to administrate and interact with scripts.
Let's take a closer look at the `onCommand` method. It is passed a `name` string and `args` array. The `name` string contains the name of the command, and `args` contains the arguments given. (You can rename these variables as you like, just do not change the order.)

**example:** `name args[0] args[1] args[2]`

The `return` statement is very simple. Return `true` if your program interacted with the command, otherwise return `false`. Returning `true` stops the command and does not pass it to other plugins. **Always returning `true` without checking conditions will stop all commands from running, from the core and other plugins!**

Let's create a command called *example* and make it also compare arguments.

Our onCommand method should look like the following:

```java
@Override
public boolean onCommand(String name, String[] args) {
    if(name.equalsIgnoreCase("example")) {
        return true;
    }
    return false;
}
```

Great! We've registered our command to our plugin, however it won't do anything yet.

The following code:
```java
@Override
public boolean onCommand(String name, String[] args) {
    if(name.equalsIgnoreCase("example")) {
        System.out.println("You ran the example command!");
        return true;
    }
    return false;
}
```
will give us the following output when `example` is ran:
```
You ran the example command!
```
Great, our command works!

## Commands with Arguments
Let's try some arguments! We can use `args.length` to see the amount of arguments that were typed in. So, if I typed in `example sushi fish soup`, `args.length` would return `3`. However, if I wanted to return `sushi`, I would use `args[0]` because arrays index at `0`.

Let's make a simple example command to tell us what the user had for breakfast, lunch, and dinner by inputting the values.

### Our goal:

Input: `example eggs sandwich steak`

Output: `You had eggs for breakfast, a sandwich for lunch, and a steak for dinner.`
___
Input: `example`

Output: `You must specify what you had for your meals! Usage: example [breakfast] [lunch] [dinner]`

### The Code

Okay, so let's think about what we need to do:

1. Check the argument count; if it isn't 3 then throw up a message and cancel
2. Print out the message

**Checking the argument count**
We can check the argument count with `args.length`, so let's combine that with a simple if statement.

Code example:
```java
@Override
public boolean onCommand(String name, String[] args) {
    if(name.equalsIgnoreCase("example")) {
        if(args.length != 3) {
            System.out.println("You must specify what you had for your meals! Usage: example [breakfast] [lunch] [dinner]");
            return true;
        }
        return true;
    }
    return false;
}
```

Now, we have to use our argument array to print out our string. We can join strings with `+` and we can access the array with `args[id]`.

Code example:
```java
@Override
public boolean onCommand(String name, String[] args) {
    if(name.equalsIgnoreCase("example")) {
        if(args.length != 3) {
            System.out.println("You must specify what you had for your meals! Usage: example [breakfast] [lunch] [dinner]");
            return true;
        }
        System.out.println("You had " + args[0] + " for breakfast, a " + args[1] + " for lunch, and a " + args[2] + " for dinner.");
        return true;
    }
    return false;
}
```

Our command is complete! Let's move on to exporting it for piBase to use!

## Exporting your plugin
It's time to test out your plugin! Let's export it, so we can open it with piBase!

Right click on your project, and choose export. 


![](http://puu.sh/j4sLQ/81ce67ae04.png)

In the *Java* folder, choose *JAR file*. (**Not** *Runnable JAR file* because piBase will be running it for us.)

Make sure your project is selected on the left, and click Browse to select a location to save your plugin. Give it a name and append `.jar` to the end. I'll be using `TutorialPlugin.jar`.

### Testing the plugin
Let's test our plugin now! Place the plugin in the "plugins" folder in the same folder as your pibase.jar (If you don't have the folder, just create it.) Launching piBase gives us the following output:

```
Attempting to start...
[TutorialPlugin] Tutorial Plugin has been enabled!
Starting servers...
Starting up...
Starting command interpreter...
```

Great! Our plugin has loaded! Let's try out our commands.

```
example
You must specify what you had for your meals! Usage: example [breakfast] [lunch] [dinner]
example eggs sandwich steak
You had eggs for breakfast, a sandwich for lunch, and a steak for dinner.
```

It works, fantastic! Congratulations, you have just made your first piBase plugin! Check out the rest of the wiki for more advanced tutorials.