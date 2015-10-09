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

To get started working with the ThemeEngine API you have to initialize the library in your application's main method. In this example the startup method is the `onCreate(Bundle savedInstanceState)` method in the `MainActivity`, which is defined in the `AndroidManifest.xml` as launcher category via 
`<category android:name="android.intent.category.LAUNCHER" />`

####Code:
```java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        //load the application
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //initialize the ThemeEngine
        ThemeEngine.initThemeEngine(this);
    }
```

After initializing the ThemeEngine instance we have to provide a fallback color scheme which will be used in case something went wrong, to prevent your application from force closing. These color values have either to be hardcoded into your class where you initialize the ThemeEngine or defined as color values in your `color.xml`. In case you have hardcoded color values, consider to annotate them with `@ColorInt`.

####Code:
```java
    @ColorInt private int fallbackPrimary = Color.parseColor("#0D63A5");
    @ColorInt private int fallbackPrimaryDark = Color.parseColor("#083358");
    @ColorInt private int fallbackAccent = Color.parseColor("#FFD717");
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        //load the application
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //initialize the ThemeEngine
        ThemeEngine.initThemeEngine(this);
        ThemeEngine.setFallbackColors(fallbackPrimary, 
                                      fallbackPrimaryDark,
                                      fallbackAccent,
                                      ApplicationTheme.THEME_LIGHT,
                                      ThemeFontColor.LIGHT_FONT_COLOR);
    }
```

Please note that `ApplicationTheme.THEME_LIGHT` and `ThemeFontColor.LIGHT_FONT_COLOR` actually don't have any functionality but are required by the ThemeEngine to work properly - these features will be added in a later version.