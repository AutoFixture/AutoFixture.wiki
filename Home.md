These pages provide the key documentation for AutoFixture: 
* High level questions are covered in the [FAQ](https://github.com/AutoFixture/AutoFixture/wiki/FAQ).
* Quick samples of common tasks live in the [Cheat Sheet](https://github.com/AutoFixture/AutoFixture/wiki/Cheat-Sheet).
* AutoFixture is designed around a very general and extensible kernel, with the standard interface represented by the `Fixture` representing an opinionated Facade. The architecture and extensibility points are described in [Internal Architecture](https://github.com/AutoFixture/AutoFixture/wiki/Internal-Architecture).
* Usually each major version brings some features and breaking changes. See information below for more detail:
    * [v3 Release Notes](https://github.com/AutoFixture/AutoFixture/wiki/v3.0-Release-Notes)
    * [v4 Release Notes](https://github.com/AutoFixture/AutoFixture/wiki/v4.0-Release-Notes)

## .NET platforms compatibility table

| Product                    | .NET Framework            | .NET Standard               |
| -------------------------- | ------------------------  | ------------------------    |
| AutoFixture                | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 1.5, 2.0 |
| AutoFixture.SeedExtensions | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 1.5, 2.0 |
| AutoFixture.xUnit          | :heavy_check_mark: 4.5.2  | :heavy_minus_sign:          |
| AutoFixture.xUnit2         | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 1.5, 2.0 |
| AutoFixture.NUnit2         | :heavy_check_mark: 4.5.2  | :heavy_minus_sign:          |
| AutoFixture.NUnit3         | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 1.5, 2.0 |
| AutoFakeItEasy             | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 1.6, 2.0 |
| AutoFoq                    | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 2.0      |
| AutoMoq                    | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 1.5, 2.0 |
| AutoNSubstitute            | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 1.5, 2.0 |
| AutoRhinoMock              | :heavy_check_mark: 4.5.2  | :heavy_minus_sign:          |
| Idioms                     | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 2.0      |
| Idioms.FsCheck             | :heavy_check_mark: 4.5.2  | :heavy_check_mark: 2.0      |

## Contributing 

AutoFixture has a consistent track record of welcoming new contributors and changes that fit within its mission; if you consistently supply code of a high standard, you will eventually be granted Developer rights. See [CONTRIBUTING](https://github.com/AutoFixture/AutoFixture/blob/master/CONTRIBUTING.md).

## Delivery

AutoFixture is set for Continuous Integration on [AppVeyor](https://ci.appveyor.com/project/AutoFixture/AutoFixture). The latest build can be downloaded from there, but Continuous Delivery is also enabled, which means that any tagged commit is also automatically published on NuGet.

## Getting help

The primary way to find answers is [via the AutoFixture tag on Stack Overflow](http://stackoverflow.com/tags/autofixture) - you'll find an active community of users (and contributors) there with excellent response times.
* [Questions on Stack Overflow](http://stackoverflow.com/questions/tagged/autofixture)

## Detailed articles

There are extensive articles on [ploeh blog](http://blog.ploeh.dk/tags/#AutoFixture-ref) covering varying aspects directly and indirectly related to AutoFixture's design. 

Other resources:

* [Nikos Baxevanis' blog](http://nikosbaxevanis.com)
* [Enrico Campidoglio's blog](http://megakemp.com/tag/autofixture)
* [Gert Jansen van Rensburg's blog](http://gertjvr.wordpress.com/category/autofixture)

## Who uses AutoFixture

AutoFixture is used around the world, as the following quotes testify:

> "I’ve introduced AutoFixture to my developers (at www.gab.de ) some time ago. We’ve been using it successfully with xUnit in multiple projects all across the .NET technology stack. We also use it for feeding dummy data to the UI when developing prototypes. That saved us quite some time.
>
> -[Florian Hötzinger](https://twitter.com/hoetz), [GAB Enterprise IT Solutions GmbH](http://www.gab.de)

> "I have used AutoFixture for 3 years, it's a vital tool in my TDD toolbox, a real time-saver. Setting up maintainable and robust unit tests with AutoFixture is easy and straightforward - highly recommendable"
>
> -[Mads Tjørnelund Toustrup](http://madstt.dk), Senior .Net Developer, [d60 a/s](http://d60.dk)

> "Autofixture is more than just another test data generator. It helps me to write tests faster, which are robust against changes in my production code. Moreover, with Autofixture I can focus the tests on the behavior I want to check which why they are easier to read and understand."
>
> -[Hendrik Lösch](http://www.just-about.net), [Saxonia Systems AG](http://www.saxsys.de)

If you want to add your own testimonial to this list, we (the AutoFixture maintainers) would be very grateful. Send us a pull request to this README.md file.