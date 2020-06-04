# The problem
The big problem when creating - and especially testing - an application is the external world. Unfortunately, it isn't something that is controllable, but we should still try to test the behavior of our app when it interacts with the external world.
One related problem is that we should be able to create a mock version of the external world and inject it as transparently as possible into the application. That way, we don't have to care if the external world is real or fake when programming the logic of the app, while being able to write tests easily.

# Our approach
## Creating interfaces
The first problem is solved by creating interfaces at the boundaries between the application logic and the external world. Those boundaries should be pushed as far out as possible (if that sentence makes sense), so that we have some good freedom when creating the application logic. This is another way of saying that those interfaces should be kept as small as possible, so that they don't constrain the programmer to implement things in a certain way.

In our application, we currently have four such interfaces:
1. `DatabaseService`: this interface hides the implementation details of the database. We currently have three classes implementing that interface: A real one (using Firestore), a cache (using the decorator pattern), and a mock (that we use to write tests).
2. `AuthenticationService`: this one hides the process of logging in/out or signing in the app. We have a real implementation (using FirebaseAuth) and a mock one for the tests.
3. `LocationService`: this one hides the way the application can retrieve the phone's position. Again, we have two implementations, a real and a mock.
4. `PermissionManager`: this one hides the way the application asks permissions to the user (for the camera, the GPS, ...). We also have a real and a mock implementation.

## Injecting mock implementations for testing
The tricky part here is to do this step as transparently as possible. The application logic should not know care at all whether the services are mocks or real ones. Thus, we must find a way to inject real/mock dependencies without the app knowing.

To do so, we have created for each service a corresponding factory class (actually, factory might not be the perfect name). This class in fact uses the singleton pattern and allows to return the required service. It returns a default implementation of the service when called normally, but the tests can override that behavior by setting the singleton instance manually.

This way, the tests can override the implementation of a particular service without the app noticing and making a difference.