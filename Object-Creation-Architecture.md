AutoFixture's kernel creates objects through a set of interfaces and an engine that mainly uses the [Chain of Responsibility](http://en.wikipedia.org/wiki/Chain-of-responsibility_pattern) pattern. From a high-level perspective, we request a specimen from the kernel, and it returns an instance if any participant from the Chain of Responsibility can satisfy that request.

## Requests

To request a specimen we invoke the `Create` method from the `ISpecimenBuilder` interface:

    public interface ISpecimenBuilder
    {
        object Create(object request, ISpecimenContext context);
    }

So what is a *request?* Technically, it can be *any* object, but in the *typical scenario* it's a `Type` instance. When we invoke the `Create<T>` or `CreateMany<T>` extension methods, they eventually end up invoking the `Create` method with `typeof(T)` as the request. However, it should be pointed out that although this is the typical scenario, it may result in lots of subsidiary requests for other instances, such as `PropertyInfo`, `ParameterInfo` or completely custom types. As long as at least one `ISpecimenBuilder` can handle the request, the request is considered valid.

## Handling Requests

The AutoFixture kernel is built around a chain of `ISpecimenBuilder` instances, typically encapsulated in a `CompositeSpecimenBuilder`. When we invoke the `Create` method, a `CompositeSpecimenBuilder` will invoke the `Create` method of all its contained Builders until one of them provides a specimen. At this point, the request is considered to be satisfied and the rest of the builders are ignored. The created specimen is returned to the caller.

It is important to note that *null* is considered a valid specimen, so to signal that it cannot satisfy a request, a Specimen Builder must return an instance of the NoSpecimen signal type:

    return new NoSpecimen(request);
    
Any other returned value (including *null*) is considered a valid specimen, which terminates the Chain of Responsibility and returns the specimen.

## The Specimen Context

When requesting a specimen we must also provide an `ISpecimenContext` instance. This is the context in which the request is handled:

    public interface ISpecimenContext
    {
        object Resolve(object request);
    }
    
The `Resolve` method simply provides a mechanism whereby a Specimen Builder can create subsidiary specimens to satisfy a request. As an example, the `ConstructorInvoker` Specimen Builder satisfies requests for types by using Reflection to invoke a public constructor on a Type. If that constructor requires parameters, `ConstructorInvoker` obtains the specimens involved via requests against the context based on the corresponding `ParameterInfo` instances.

For each `context.Resolve` invocation, the SpecimenBuilder Chain of Responsibility is recursively invoked with the new request.

One of the concepts that most extenders seem to have a hard time grasping is the concept of a *Relay*. This is an `ISpecimenBuilder` that handles a request by issuing a new (different) request to the context and then wrapping the result of that operation as a new specimen. One example is the `ArrayRelay`, which handles requests for arrays by issuing a new request for multiple specimens of the array type and returning the sequence as an array. If you ever feel the desire to use `Activator.CreateInstance` to create specimens you should create a Relay instead.

## Extending the Kernel

To extend the kernel, `ISpecimenBuilder` is the main interface to implement. Since the first specimen yielded by a Specimen Builder is the specimen returned, the kernel can be customized by inserting specialized `ISpecimenBuilder` implementations early in the Chain of Responsibility.