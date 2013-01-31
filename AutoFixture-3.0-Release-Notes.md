Using [Semantic Versioning](http://semver.org) the shift from the 2.x version line to AutoFixture 3.0 marks not only [new features](#new-features), but also [breaking changes](#breaking-changes).

# What's new in AutoFixture 3.0?<a id="new-features"></a>
The following is an overview of the new features in AutoFixture 3.0. After the initial list, each new feature is described in more detail under its own headline.
* [Fixture can now resolve itself](#fixture-resolve)

## Fixture can now resolve itself<a id="fixture-resolve"></a>
AutoFixture 2.x couldn't resolve itself. While a `Fixture` instance was able to create an instance of the `Fixture` class (but returning a *new* instance of `Fixture`), it couldn't handle requests for `IFixture` or ISpecimenBuilderComposer. This was particularly a problem when requesting an instance of the [Generator](https://github.com/AutoFixture/AutoFixture/blob/master/Src/AutoFixture/Generator.cs) class, or when working with the *AutoFixture.Idioms* library.

This often required a customization like this:

```csharp
public class SpecimenBuilderComposerCustomization : ICustomization
{
    public void Customize(IFixture fixture)
    {
        fixture.Inject<ISpecimenBuilderComposer>(fixture);
    }
}
```

AutoFixture 3.0 will automatically return itself when a `Fixture`, `IFixture` or `ISpecimenBuilder` is requested, making customizations such as the above example redundant.

# Breaking Changes <a id="breaking-changes"></a>
The following is an overview of the breaking changes in AutoFixture 3.0. After the initial list, each breaking change is described in more detail under its own headline.
* [CreateAnonymous is now Create](#create-anonymous)
* [SemanticComparison now only ships in its own NuGet package](#semantic-comparison)

## CreateAnonymous is now Create <a id="create-anonymous"></a>
The original naming of the `CreateAnonymous` method was inspired by the pattern language presented in [xUnit Test Patterns](http://amzn.to/Up3Oss), where an *Anonymous Value* is an object (or primitive) where you don't care about the exact value of the object - exactly what AutoFixture creates.

Unfortunately, feedback indicated that many newcomers to AutoFixture found the `CreateAnonymous` name intimidating. In order to make the API more friendly, the `CreateAnonymous` method has been renamed to `Create`.

## SemanticComparison now only ships in its own NuGet package<a id="semantic-comparison"></a>
While the `Ploeh.SemanticComparison` library sprang out of the work done with AutoFixture, it doesn't share any code with AutoFixture. It's the oldest companion library for AutoFixture, and originally it was bundled with AutoFixture simply because in the beginning, it *was* implemented directly in the AutoFixture code base. When it was spun out to a separate library, it remained bundled with AutoFixture.

Through all of 2.x, SemanticComparison has been included in the [AutoFixture](http://nuget.org/packages/AutoFixture/) NuGet package, for no other reason that these two libraries were historically bundled.

Starting with AutoFixture 3.0, the *AutoFixture* NuGet package only contains AutoFixture itself. SemanticComparison is available via the [SemanticComparison](http://nuget.org/packages/SemanticComparison/) NuGet package.