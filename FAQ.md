
### No issues are displayed

> I added `@Smell`annotations to my code then analysed my project, however no new issues (or only some issues) are displayed in SonarQube. Why ?

In order to have Code Smells issues created each time a `@Smell` annotation is detected, you have to add all checks part of the `Smells` repository to the quality profile used to analyse your project's code. 

### Other language support

> Do you plan to add support for languages other than Java (for instance JavaScript, C#, COBOL, etc.) ?

I would like to. However this means that the architecture of the plugin will have to be modified. Indeed, the plugin is currently tightly bound to the `sonar-java` plugin, it should be split in order to have a generic language agnostic part and extensions for different languages. 

Needless to say that I will work on this only if there is enough interest in such a feature. So if you're interested, or if you want to help and contribute in any way. Please contact me!