If you don't like the default design you can also create your own activity or fragment.

First you have to get an instance of the Libs object. It is recommend to pass your string-fields,
because without this information the lib won't be able to find external information files, just
those included in the lib itself.

```java
Libs libs = Libs(context, Libs.toStringArray(R.string.class.getFields()));
```

After you've got your instance, you can query the libs object and get the libs you need.
You can get them by their identifier:
```java
libs.getLibrary("ActionBarSherlock")
```
You can search for them with a searchterm:
```java
libs.findLibrary("Action", 5)
```
Or you can just get all, all external or internal libraries
```java
//get all combined (autoDetected, intern, extern) + eliminate duplicates
//look at the sourceCode for more information
libs.prepareLibraries(null, null, true, true)
//get all
libs.getLibraries();
//get internal (These are those included in the aboutLibraries library)
libs.getInternLibraries();
//get external (These are those who include the definition file within the library)
libs.getExternLibraries();
```