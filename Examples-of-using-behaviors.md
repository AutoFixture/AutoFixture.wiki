
# Examples of using behaviors.
## OmitOnRecursionBehavior
By default the Fixture is equipped with a ThrowingRecursionBehavior. This ensures that you are being made aware of circular references in your code. Your first reaction should be to redesign your API in order to get rid of all circular references. However, if this is not possible (most likely because parts or all of the API is delivered by a third party), you can replace this default behavior with a different behavior: on the Fixture instance, remove the ThrowingRecursionBehavior from Fixture.Behaviors, and instead add an instance of OmitOnRecursionBehavior

        /// <summary>
        /// Creates OmitOnRecursionBehavior as opposite to ThrowingRecursionBehavior.
        /// </summary>
        /// <returns></returns>
        public static Fixture CreateOmitOnRecursionFixture()
        { //from https://github.com/AutoFixture/AutoFixture/issues/337
            var fixture = new Fixture();
            fixture.Behaviors.OfType<ThrowingRecursionBehavior>().ToList()
                             .ForEach(b => fixture.Behaviors.Remove(b));
            fixture.Behaviors.Add(new OmitOnRecursionBehavior());//recursionDepth
     
            return fixture;
        }

