# SimpleThemeEngine - Getting started

This page describes how you can get the SimpleThemeEngine into your Android project, how you set it up correctly and how you basically control the ThemeEngine's behavior.

## Importing SimpleThemeEngine into your project

SimpleThemeEngine is hosted at Maven Central Repository which is supported in AndroidStudio by default, so all you have to do is to add the library as dependency to your project.

####If you're using Gradle

In your application's root directory open the `build.gradle` and add the following line to your dependencies:

```
dependencies {
    compile 'com.pddstudio:simplethemeengine:VERSION'
}
```

Replace `VERSION` with the version of the library you want to use.
It's always recommended to use the latest version, which you can find in the `README` of this project.

####If you're using Maven

Add the following lines to your project's `pom.xml` file between the `<dependencies></dependencies>` part:

```
<dependency>
    <groupId>com.pddstudio</groupId>
    <artifactId>simplethemeengine</artifactId>
    <version>0.0.1</version>
</dependency>
```


***

Now you can re-fetch your dependencies. 
If everything went fine you should be able to use the ThemeEngine inside your project.

## Initialize the ThemeEngine

To get started working with the ThemeEngine API you have to initialize the library in your application's main method. In this example the startup method is the `onCreate(Bundle savedInstanceState)` method in the `MainActivity`, which is defined in the `AndroidManifest.xml` as launcher category (`<category android:name="android.intent.category.LAUNCHER" />`) 