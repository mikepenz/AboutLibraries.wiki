Right now the easiest method to include the AboutLibraries library in your application, is to add it
as maven dependency in AndroidStudio.

###Using Maven
The AboutLibraries Library is pushed to [Maven Central], so you just need to add the following dependency to your `build.gradle`.

```javascript
dependencies {
	compile 'com.tundem.aboutlibraries:library:2.0.0@aar'
}
```

The project is deployed to the snapshot repository so you need to add the following maven repo if you haven't already:

```javascript
maven { 
    url 'https://oss.sonatype.org/content/repositories/snapshots/' 
}
```

###Local copy
If you can't include it as maven dependency, you can also download this GitHub repo and copy the library folder
to your project.