With the version 2.0.0 of the AboutLibraries library i've added a "license" file.
Now it's possible to define licenses once, give them an identifier and reference
them over and over in the definition files of the libraries.

Right now i've included just a few licenses like Apache 2.0, MIT, BSD but if there
you need more licenses it's always possible to add them. 

If you need a new license you can also add it yourself via a pull request. You can
find a sample in the [library itself](https://github.com/mikepenz/AboutLibraries/blob/master/library/src/main/res/values/license_apache_2_0_strings.xml), or because it's easier to read here's a sample:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>

    <string name="define_license_Apache_2_0"></string>
    <string name="license_Apache_2_0_licenseName">Apache Version 2.0</string>
    <string name="license_Apache_2_0_licenseWebsite">http://www.apache.org/licenses/LICENSE-2.0.html</string>
    <string name="license_Apache_2_0_licenseShortDescription">
        Licensed under the Apache License, Version 2.0 (the "License");
        you may not use this file except in compliance with the License.
        You may obtain a copy of the License at

        http://www.apache.org/licenses/LICENSE-2.0

        Unless required by applicable law or agreed to in writing, software
        distributed under the License is distributed on an "AS IS" BASIS,
        WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
        See the License for the specific language governing permissions and
        limitations under the License.
    </string>
    <string name="license_Apache_2_0_licenseDescription">
        <!-- Some license text :D -->
    </string>
</resources>
```
