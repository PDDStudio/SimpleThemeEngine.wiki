##Adding Theming support to your Application

After you've successfully added the SimpleThemeEngine to your project and initialized it correctly we can now head over to the most interesting part - *Theming your Application*

####What am I able to theme?
Basically you can theme any kind of `View` or `ViewGroup` which has a method for setting a color value.
Some examples:

* TextView
* Button
* Drawable
* EditText
* (All Layout's) background color
* (CardView) background color
* Items in an Adapter view
* ...

####How do I add theming functionality?
All you have to do is add an `OnThemeChangedListener` into your class where your want to add theming support for views.
For example, if you want to theme multiple views in your Activity, you add the `OnThemeChangedListener` into your activitie's class.

#####Code
```java
public class MainActivity extends AppCompatActivity {

    //Define the OnThemeChangedListener you want to use in your Application
    private final OnThemeChangedListener onThemeChangedListener = new OnThemeChangedListener() {
        @Override
        public void onPrimaryColorChanged() {
            //define events for primary color value changes
        }

        @Override
        public void onPrimaryColorDarkChanged() {
            //define events for primary dark color value changes
        }

        @Override
        public void onAccentColorChanged() {
            //define events for accent color value changes
        }

        @Override
        public void onFontColorChanged(ThemeFontColor themeFontColor) {
            //still without functionality - you can just leave this one empty
        }

        @Override
        public void onApplicationStyleChanged(ApplicationTheme applicationTheme) {
            //still without functionality - you can just leave this one empty
        }
    };

    //.... your activity code
}
```

Now you have to register your `OnThemeChangedListener` interface at your ThemeEngine instance.
To do so, all you have to do is to add a single line on the bottom of your `onCreate()` method:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    //...
    //after the other stuff you do in your onCreate() method
    ThemeEngine.registerThemeListener(this, onThemeChangedListener);
}
```

That's it. Now you can define in your `OnThemeChangedListener`'s methods what you want to do if a color value has changed.