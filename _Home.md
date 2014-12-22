#####For application developers:
* [Include in your application](https://github.com/mikepenz/AboutLibraries/wiki/HOWTO:-Include)
* [How to use as fragment](https://github.com/mikepenz/AboutLibraries/wiki/HOWTO:-Fragment)
* [How to use as activity](https://github.com/mikepenz/AboutLibraries/wiki/HOWTO:-Activity)
* [How to activate the about-this-app section](https://github.com/mikepenz/AboutLibraries/wiki/HOWTO:-Activate-the-about-this-app-section)
* [How to do some custom stuff](https://github.com/mikepenz/AboutLibraries/wiki/HOWTO:-Custom)

***

#####For library developers and contributors:
* [How to contribute](https://github.com/mikepenz/AboutLibraries/wiki/HOWTO:-Contribue)
* [How to include a definition file in a library](https://github.com/mikepenz/AboutLibraries/wiki/HOWTODEV:-Include-in-your-library)
* [How to add a definition file in the AboutLibraries library](https://github.com/mikepenz/AboutLibraries/wiki/HOWTODEV:-Include-into-AboutLibraries)
* [How to add a new license](https://github.com/mikepenz/AboutLibraries/wiki/HOWTODEV-Add-new-license)

***

#####Libs which are compatible already
* [Here's a complete list](https://github.com/mikepenz/AboutLibraries/wiki/Compatible-Libs)

***

#####Some additional info:
The library was started as simple idea to simplify the process to give proper credits to those who
do lots of the difficult and great work for us.

Many devs out their include an used libraries section in their apps, but everyone has to implement
it on their own. They copy some strings, add some names and that's all. But then there are hundreds
of devs out there who don't include this information in their apps, because its work, because they
have to search for the information, ...

So the main idea is, each library dev includes a simple file (let's call it definition file) in their
library and that's all.

Now the application developers just include the libraries as maven dependency, add the AboutLibrary
library also as maven dependency and open it via intent or include it as fragment. That's basically
all (as long as all used libraries contain the definition file).
Libraries which don't contain the file need to be referenced, because the AboutLibraries library doesn't
know about them. This is done by a simple String[] in the bundle var. You pass the id's of the libraries
and that's it again (this will only work if the specific libs are included in the AboutLibraries library)

If a library is missing, each dev can create a pull-request at the library repository (first at the library
repository which misses the definition file) if it is refused or the dev doesn't update the library anymore
you can do this pull-request at the AboutLibraries repository. I will then include it and make a new version
as soon as possible. You can also create an issue so someone else contributes the missing definition file or
i will create one. You can also contact me via one of the social canals out there.


***

#####Screenshots of the auto-generated activiy
* [Screenshots](https://github.com/mikepenz/AboutLibraries/wiki/Screenshots)