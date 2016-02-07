# Guide
## The point
WrapperPlugin is a gradle plugin designed to make gradle plugin development times faster. When your developing a plugin you'd have to do this:

    gradle build install

then

    gradle <some command>

Doing this takes more time. Really, there could just be a plugin that loads the plugin being developed via a classloader and just load it. This is basically what WrapperPlugin does. It takes another plugin, loads it and then calls it so the first command doesn't need to be used.

## How to use it

First this guide assumes that there are two projects, one for you plugin and one for the thing using the plugin. The directory for the plugin project will be referred to 'plugin' and the one using the plugin 'user.' The filesystem will probably look something like this.

    plugin
    |-build.gradle
    |-settings.properties
    |-src
    |-...
    user
    |-build.gradle
    |-src
    |-...

Now open up the user/buildscript. Add the maven repository with the url of 'https://aucguy.github.io/maven/' to it.
Also add the dependency 'com.github.aucguy:PluginWrapper:0.0-SNAPSHOT' to it. Note that the version might change. Check the build.gradle file of this repository for the current version. Then apply the plugin.

    buildscript {
        repositories {
            maven {
                url = "https://aucguy.github.io/maven/"
            }
            ...
        }
        dependencies {
            classpath "com.github.aucguy.pluginWrapper:PluginWrapper:0.0-SNAPSHOT"
        }
    }
    apply plugin: 'PluginWrapper'

Now with the plugin added, the fun stuff can happen. First add the following block right after the buildscript block.

    wrapper {
        plugin = "<pluginId>"
        pom = "<pluginDependency>"
        classpath = "<pluginContents>"
        extraDep = "<otherDependenciesIncludedInTheJar>"
    }
    loadWrappedPlugin.execute()

Obviously there are some things to fill in. The plugin is what one would write for x in 'apply plugin: x' if PluginWrapper wasn't being used. 'Pom' would what the dependency would be in the buildscript, a maven coordinate. Classpath is the path to built contents of the plugin, or in other words what goes into the actual built plugin. Most IDES automatically output this. 'extraDep' is where one would put any extra dependencies not defined in the pom. They're separated by semicolons.

To run all this just skip the gradle build command in the 'user' directory.

