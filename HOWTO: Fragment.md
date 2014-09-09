It's really easy to create a new fragment and pass the configuration via a bundle.

Please note that you don't have to pass libraries via the Libs.BUNDLE_LIBS which contain
the definition file already. Those are detected automatically. For all libraries which
don't contain the information already, you have to pass their identifier.
(if more devs include the information file this should become obsolete, but just in case)

You can see how it's done in the following sample:
```java
Bundle bundle = new Bundle();
//Pass the fields of your application to the lib so it can find all external lib information
bundle.putStringArray(Libs.BUNDLE_FIELDS, Libs.toStringArray(R.string.class.getFields()));
//Define the libs you want (only those who don't include the information, and are managed by the 
AboutLibraries library) (OPTIONAL if all used libraries offer the information or are AutoDetected)
bundle.putStringArray(Libs.BUNDLE_LIBS, new String[]{"AndroidIconify", "ActiveAndroid", "FButton", "Crouton", 
"HoloGraphLibrary", "ShowcaseView", "NineOldAndroids", "AndroidViewpagerIndicator"});

//Display the library version (OPTIONAL)
bundle.putBoolean(Libs.BUNDLE_VERSION, true);
//Display the library license (OPTIONAL
bundle.putBoolean(Libs.BUNDLE_LICENSE, true);

//Create a new Fragment (you can do this where ever you want
Fragment fragment = new LibsFragment();
//Set the arguments
fragment.setArguments(bundle);
```