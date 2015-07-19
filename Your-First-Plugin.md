# Creating your first piBase plugin
This tutorial will show you the basics on how to make your very own piBase plugin.
## Plugins vs Scripts
There are two types of ways you can interact with the Raspberry Pi using piBase. Plugins are made with Java and can be enhanced with HTML. Scripts are made with a simple piBase language and should only be used for basic operations.

The difference between scripts and plugins is that plugins are loaded and ran as native Java code. Scripts are interpreted by the piBase Core. That being said, they both have different operations.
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