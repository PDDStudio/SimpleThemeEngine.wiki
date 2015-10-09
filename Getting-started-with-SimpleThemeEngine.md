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
#### Adding a Fallback Color Scheme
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

####Assigning the `IBackendNotificationInterface`
This interface is required by the ThemeEngine. It serves the possibility for the backend communcation with your application. Basically this interface has two functionalities:
* On the ThemeEngine's initialization it points to the Theme the ThemeEngine should load
* In case the theme is changed it serves your application the new values, so you can store them or just throw 'em away.

Weather you take use of this functionality or not - you have to define the interface and register it on the ThemeEngine.

#####Code:
```java
public class BackendSample {

    public static final IBackendNotificationInterface BACKEND_NOTIFICATION_INTERFACE = new IBackendNotificationInterface() {
        @Override
        public void onThemeObjectChanged(ThemeObject themeObject) {
            //save the ThemeObject or just throw it away
        }

        @Override
        public void onApplicationThemeObjectChanged(ApplicationTheme applicationTheme) {
            //save the ApplicationTheme or just throw it away
            //NOTE: as already mentioned above - this does yet not have any functionality
        }

        @Override
        public void onThemeFontColorObjectChanged(ThemeFontColor themeFontColor) {
            //save the ApplicationTheme or just throw it away
            //NOTE: as already mentioned above - this does yet not have any functionality
        }

        @Override
        public ThemeObject loadSavedThemeObject() {
            //serve your ThemeObject for the ThemeEngine from your backend
        }

        @Override
        public ApplicationTheme loadSavedApplicationTheme() {
            //serve the ApplicationTheme. A valid value is required, even without functionality
            return ApplicationTheme.THEME_LIGHT;
        }

        @Override
        public ThemeFontColor loadSavedThemeFontColor() {
            //serve the ThemeFontColor. A valid value is required, even without functionality
            return ThemeFontColor.DARK_FONT_COLOR;
        }
    };

}
```

Once you have the `IBackendNotificationInterface` created, register it on the ThemeEngine and call `ThemeEngine.loadSettingsThemeObject();`

This is how your `onCreate` method now might actually look like

#####Code

```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        //load the application
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //initialize the ThemeEngine
        ThemeEngine.initThemeEngine(this);
        //set the fallback color scheme
        ThemeEngine.setFallbackColors(fallbackPrimary, 
                                      fallbackPrimaryDark,
                                      fallbackAccent,
                                      ApplicationTheme.THEME_LIGHT,
                                      ThemeFontColor.LIGHT_FONT_COLOR);
        //register the backend notification interface
        ThemeEngine.setBackendNotificationInterface(BackendSample.BACKEND_NOTIFICATION_INTERFACE);
        ThemeEngine.loadSettingsThemeObject();
    }
```

That's it. Happy theming! ;)