## Overview
Writing good android tests is not an easy task, given the complexity of the Android SDK. The ultimate goal when writing tests is to test components as individually as possible, so that fewer features can be tested at a time, but in a more thorough way.

## Testing intents vs end-to-end testing
Testing that an application flow is correct can be done by creating end-to-end tests. Basically, it consists of testing the paths along which a user can navigate in the application.
However, there is one flaw in doing so. If one wants to change an activity or a fragment of the application, then all the end-to-end tests that go through that activity or fragment will fail. This makes tests unmaintainable as every change to the codebase makes them invalid.
As a countermeasure, it is better to test fragments or activities individually.

## Testing intents
The way to test an individual fragment or activity of an application without testing other activities is to test for intents. Testing for intents is a way to check that the application behaves correctly at the activity boundaries. To do so, espresso comes with some useful methods (see [here](https://developer.android.com/training/testing/espresso/intents) for more info). The most useful methods are:
* `intended(...)`: checks that an intent is launched, along with some conditions
* `hasComponent(ToActivity.class.getName())`: checks that the intent is going to the activity `ToActivity`
* `hasExtra(key, value)`: checks that the intent's bundle contains the given key-value pair (warning: the value should have a `.equals(...)` method for it to work as expected.
As an example, this checks that an intent is launched to the activity `MyActivity`, with the key-value pair `"key" -> 42`:
```java
intended(allOf(hasComponent(MyActivity.class.getName()), hasExtra("key", 42)));
```

## Launching a fragment-under-test with special arguments
To make tests modular, as discussed above, it is sometimes necessary to pass arguments to fragments. This is often the case when fragments must be tested that are not at the entry point of the application.
To do so, a few things must be done. First, the test rule must be changed a little bit:
```java
// The second 'false' tells espresso not to launch the activity-under-test
@Rule
public final IntentsTestRule<ViewRoleActivity> testRule =
        new IntentsTestRule<>(ViewRoleActivity.class, false, false);
```

Then, we must create and call a function before each test to launch the activity with custom arguments:
```java
// Launches the activity with custom arguments
public void launchActivity(...) {
    Intent intent = new Intent();
    Bundle bundle = new Bundle();
    bundle.putSerializable(..., ...);
    intent.putExtras(bundle);
    testRule.launchActivity(intent);
}
```

And we must of course not forget to destroy the activity after each test:
```java
// Finishes the activity
public void finishActivity() {
    testRule.finishActivity();
}
```

## Asynchronous intents using `IdlingResource`
In some cases, intents are sent asynchronously, such as when a login request is sent to an authentication server. In these cases, using `intended(...)` doesn't work because espresso only looks ahead a small period of time in the future (~15ms).
To circumvent that issue, espresso provides the `IdlingResource` class that allows espresso to wait before checking for intents. Basically, as long as a registered `IdlingResource` is not idle, espresso will not check for intents.
This requires little configuration though. Specifically, it requires to register the idling resources before running the tests. To do this, use the following methods:
```java
// Register the idling resources before the tests (for example, in a @Before function)
IdlingRegistry.getInstance().register(idlingResource);

// Unregister the idling resources after the tests (for example, in a @After function)
IdlingRegistry.getInstance().unregister(idlingResource);
```
