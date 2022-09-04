# Introduction    
Jasmine spies are used for tracking or stub functions or methods. Spies are an easy way to check if a function was called or to provide a custom return value. We can use spies to test components that depend on service and avoid actually calling the service’s methods to get a value. This helps keep our unit tests focused on testing the internals of the component itself instead of its dependencies.
# Summary
* Testing with real dependencies resulting in tight coupling and brittle code.
* The goal is to test pieces of code in isolation.
* We do this by creating Mocks or by using real instances of classes but taking control of them with Spys.