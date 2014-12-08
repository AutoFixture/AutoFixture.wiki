These pages provide the key documentation for AutoFixture: 
* High level questions are covered in the [FAQ](https://github.com/AutoFixture/AutoFixture/wiki/FAQ)
* Quick samples of common tasks live in the [Cheat Sheet](https://github.com/AutoFixture/AutoFixture/wiki/Cheat-Sheet)
* AutoFixture is designed around a very general and extensible kernel, with the standard interface represented by the `Fixture` representing an opinionated Facade. The architecture and extensibility points are described in [Internal Architecture](https://github.com/AutoFixture/AutoFixture/wiki/Internal-Architecture).

## Contributing 

AutoFixture is currently being developed in C# on .NET 4 using Visual Studio 2010/2/3 with [xUnit.net](http://xunit.codeplex.com/) as the unit testing framework. So far, all development has been done with TDD so there is a pretty high degree of code coverage, and it would be preferable to keep it that way.

All binaries (such as xUnit.net) are included as binaries in the source control repository under the \Lib folder. All additional binaries not part of .NET 4 must go there as well, so that it would be possible to pull down the repository and immediately be able to compile and run all tests.

There are several different targeted solutions to be found under the \Src folder, but be aware that the final verification step before pushing to the repository is to successfully run all the unit tests in the BuildRelease.ps1 file.

As part of the verification build, Visual Studio Code Analysis is executed in a configuration that treats warnings as errors. No CA warnings should be suppressed unless the documented conditions for suppression are satisfied. Otherwise, a documented agreement between at least two active developers of the project should be reached to allow a suppression of a non-suppressable warning.

When developing for AutoFixture, please respect the coding style already present. Look around in the source code to get a feel for it. Also, please follow the [Open Source Contribution Etiquette](http://tirania.org/blog/archive/2010/Dec-31.html). AutoFixture is a fairly typical open source project: if you want to contribute, start by [creating a fork](http://help.github.com/fork-a-repo/) and [sending a pull request](http://help.github.com/send-pull-requests/) when you have something you wish to commit. When creating pull requests, please keep the Single Responsibility Principle in mind. A pull request that does a single thing very well is more likely to be accepted.

If you consistently supply code of a high standard, you will eventually be granted Developer rights.

AutoFixture is set for Continuous Integration on [http://teamcity.codebetter.com/project.html?projectId=project129&tab=projectOverview](http://teamcity.codebetter.com/project.html?projectId=project129&tab=projectOverview). The latest build (including strong names) can be downloaded from there, but Continuous Delivery is also enabled, which means that the latest build is also automatically published on CodePlex and NuGet.

## Specifics

There are extensive articles on [ploeh blog](http://blog.ploeh.dk/tags.html#AutoFixture-ref) covering varying aspects directly and indirectly related to AutoFixture's design. Other resources:

* [Nikos Baxevanis' blog](http://nikosbaxevanis.com/categories/autofixture)
* [Enrico Campidoglio's blog] (http://megakemp.com/tag/autofixture)
* [Gert Jansen van Rensburg's blog](http://gertjvr.wordpress.com/category/autofixture)
* [Questions on Stack Overflow](http://stackoverflow.com/questions/tagged/autofixture)