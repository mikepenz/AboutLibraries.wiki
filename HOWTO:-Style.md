There are multiple ways to style the AboutLibraries activity. 

The best is to use the provided theme and just define the style you want:
```java
.withActivityStyle(Libs.ActivityStyle.LIGHT_DARK_TOOLBAR)
```

You can also define the colors in your theme if you set those attributes:
```xml
<!-- AboutLibraries specific values -->
<item name="about_libraries_window_background">
    @color/about_libraries_window_background
</item>
<item name="about_libraries_card">
    @color/about_libraries_card
</item>
<item name="about_libraries_title_description">
    @color/about_libraries_title_description
</item>
<item name="about_libraries_text_description">
    @color/about_libraries_text_description
</item>
<item name="about_libraries_title_openSource">
    @color/about_libraries_title_openSource
</item>
<item name="about_libraries_text_openSource">
    @color/about_libraries_text_openSource
</item>
<item name="about_libraries_special_button_openSource">
    @color/about_libraries_special_button_openSource
</item>
<item name="about_libraries_dividerDark_openSource">
    @color/about_libraries_dividerDark_openSource
</item>
<item name="about_libraries_dividerLight_openSource">
    @color/about_libraries_dividerLight_openSource
</item>
```

**Hint**: This list might not contain all available theme attributes. To get a full list of available attributes have a look at the [attrs.xml](https://github.com/mikepenz/AboutLibraries/blob/master/library/src/main/res/values/attrs.xml)  source file.

### Please note

To change the background color of the page use `android:windowBackground` (not `about_libraries_window_background`) like so:

    <item name="android:windowBackground">@color/custom_color</item>

Or you just overwrite the colors:

## colors.xml:
```xml
<!-- Theme DEFAULT colors -->
<color name="colorPrimary">#2196F3</color>
<color name="colorPrimaryDark">#1976D2</color>
<color name="colorAccent">#FF4081</color>

<!-- AboutLibraries DEFAULT colors -->
<color name="about_libraries_window_background">#ECECEC</color>
<color name="about_libraries_card">#FAFAFA</color>
<color name="about_libraries_title_openSource">#212121</color>
<color name="about_libraries_text_openSource">#727272</color>
<color name="about_libraries_special_button_openSource">#212121</color>
<color name="about_libraries_dividerDark_openSource">#AAA</color>
<color name="about_libraries_dividerLight_openSource">#DADADA</color>

<color name="about_libraries_title_description">@color/about_libraries_title_openSource</color>
<color name="about_libraries_text_description">@color/about_libraries_text_openSource</color>
<color name="about_libraries_divider_description">@color/about_libraries_dividerDark_openSource</color>
```
## colors.xml dark:
```xml
<!-- Theme DEFAULT colors -->
<color name="colorPrimary">#2196F3</color>
<color name="colorPrimaryDark">#1976D2</color>
<color name="colorAccent">#FF4081</color>

<!-- AboutLibraries DEFAULT colors -->
<color name="about_libraries_window_background_dark">#303030</color>
<color name="about_libraries_card_dark">#666666</color>
<color name="about_libraries_title_openSource_dark">#ffffffff</color>
<color name="about_libraries_text_openSource_dark">#DEDEDE</color>
<color name="about_libraries_special_button_openSource_dark">#ffffffff</color>
<color name="about_libraries_dividerDark_openSource_dark">#303030</color>
<color name="about_libraries_dividerLight_openSource_dark">#303030</color>

<color name="about_libraries_title_description">@color/about_libraries_title_openSource</color>
<color name="about_libraries_text_description">@color/about_libraries_text_openSource</color>
<color name="about_libraries_divider_description">@color/about_libraries_dividerDark_openSource</color>
```