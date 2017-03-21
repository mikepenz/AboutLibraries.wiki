This step is very similar to the "Include into your library" step.

Please just do this step after you've tried to include the definition file in the library
the file is for. [SEE HERE](https://github.com/mikepenz/AboutLibraries/wiki/HOWTODEV:-Include-in-your-library)

For the lazy ones here i've created a tiny tool to build the definition files: [Definition-File-Builder](http://def-builder.mikepenz.com/)

If you tried it via a pull request but the author doesn't update the project anymore or
if the author rejected the pull request follow following steps.
They are equal, just with a tiny difference: change *define_* to *define_int_*

And create a pull request here.

### Sample *_strings.xml (ActionBarSherlock)
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- If you include it in your own library use this pattern: define_* -->
    <!-- If it should be included in the AboutLibraries lib use this pattern: define_int_* -->
    <string name="define_int_ActionBarSherlock"></string>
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