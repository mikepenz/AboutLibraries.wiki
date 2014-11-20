Right now the easiest method to include the AboutLibraries library in your application, is to add it
as maven dependency in AndroidStudio.

###Using Maven
The AboutLibraries Library is pushed to [Maven Central](http://search.maven.org/#search|ga|1|g%3A%22com.mikepenz.aboutlibraries%22), so you just need to add the following dependency to your `build.gradle`.

```javascript
dependencies {
    compile 'com.mikepenz.aboutlibraries:library:X.Y.Z@aar'
    compile 'com.android.support:support-v4:21.0.0'
    compile 'com.android.support:appcompat-v7:21.0.0'
    compile 'com.android.support:cardview-v7:21.0.0'
    compile 'com.android.support:recyclerview-v7:21.0.0'
}
```

The project is now deployed to the main central maven. So for all main versions no extra step is required.

For the hackers here. If there are snapshot releases (i think they are equal to beta software) you have to add the following to your `build.gradle`. It is also required to use the specific SNAPSHOT version. (Right now the newest release is the above mentioned version 4.3.0)

```javascript
maven { 
    url 'https://oss.sonatype.org/content/repositories/snapshots/' 
}
```

###Local copy
If you can't include it as maven dependency, you can also download this GitHub repo and copy the library folder
to your project.