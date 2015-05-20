It's really easy to create a new fragment and pass the configuration via a bundle.

Please note that you don't have to pass libraries via the Libs.BUNDLE_LIBS which contain
the definition file already. Those are detected automatically. For all libraries which
don't contain the information already, you have to pass their identifier.
(if more devs include the information file this should become obsolete, but just in case)

You can see how it's done in the following sample:
```java
LibsFragment fragment = new LibsBuilder()
    //Pass the fields of your application to the lib so it can find all external lib information
        .withFields(R.string.class.getFields())
        //get the fragment
        .fragment();
```