**DEPRECATED**

Starting with v8 library information is generated via the gradle plugin from the pom files. It's still possible to use library definition files as described below, but we will no longer take PRs to add additional definition files. 

If specific libraries are missing critical information like license it can be added to the custom mapping files though. 
See for example: https://github.com/mikepenz/AboutLibraries/blob/develop/library-definitions/src/main/res/raw/custom_license_year_mappings.prop

----------

Just create a new resources file in your values folder and define the required information.

You can find a sample in one of my other open source projects here: [LINK](https://github.com/mikepenz/AnimatedGridView/blob/master/library/src/main/res/values/info_strings.xml)

For the lazy ones here i've created a tiny tool to build the definition files: [Definition-File-Builder](http://def-builder.mikepenz.com/)

#### Library version extraction using Gradle
You should consider using Grade to [extract version name to String resource](https://medium.com/@manas/manage-your-android-app-s-versioncode-versionname-with-gradle-7f9c5dcf09bf) instead of hard-coding the value into XML. 
```Gradle
// lib/build.gradle
buildTypes {
  debug {
    versionNameSuffix ".debug"
    resValue "string", "app_version",
             "${defaultConfig.versionName}${versionNameSuffix}"
  }
  release {
    resValue “string”, “app_version”,
             “${defaultConfig.versionName}”
  }
}
```

For those familiar with pull requests. Just try and create a pull request for your favorite library,
with some luck (and perhaps a small description in your pull request :D) the dev will include it.
If not you can create the pull request at the AboutLibraries repo. See the note over here: [LINK](https://github.com/mikepenz/AboutLibraries/wiki/HOWTODEV:-Include-definition-file-into-AboutLibraries)

### Sample *_strings.xml (ActionBarSherlock)
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- If you include it in your own library use this pattern: define_* -->
    <!-- If it should be included in the AboutLibraries lib use this pattern: define_int_* -->
    <string name="define_ActionBarSherlock"></string>
    <string name="library_ActionBarSherlock_author">Jake Wharton</string>
    <string name="library_ActionBarSherlock_authorWebsite">http://jakewharton.com/</string>
    <string name="library_ActionBarSherlock_libraryName">ActionBarSherlock</string>
    <string name="library_ActionBarSherlock_libraryDescription">ActionBarSherlock is an standalone library 
designed to facilitate the use of the action bar design pattern across all versions of Android through a single
 API.</string>
    <string name="library_ActionBarSherlock_libraryVersion">4.3.1</string>
    <string name="library_ActionBarSherlock_libraryWebsite">http://actionbarsherlock.com/</string>
    <!-- Possible values right now: apache_2_0, mit, bsd_2, bsd_3 -->
    <string name="library_ActionBarSherlock_licenseId">apache_2_0</string>
    <!-- you still can define the license within your library definition, but it is recommend to use the id -->
    <!-- possible fields for a custom license: *_licenseVersion, *_licenseLink, *_licenseContent -->
    <string name="library_ActionBarSherlock_isOpenSource">true</string>
    <string name="library_ActionBarSherlock_repositoryLink">https://github.com/JakeWharton/ActionBarSherlock</string>
</resources>
```