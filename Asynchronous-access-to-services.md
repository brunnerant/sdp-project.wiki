## Overview
Our application depends on several online services, for the authentication and the retrieval of data. This inherently means that there is some delay in the processing of data.

Because of that, we must design robust asynchronous interfaces, so that our application UI doesn't block when requests to such services are sent.

## The previous infrastructure
Previously, there were two main classes to handle asynchronous operations in our app:
* `Callback<T>`: A callback is a function (represented by a class) that can be passed to an asynchronous service and that will be called once the task has completed. This allows to delay the processing of data.
* `Response<T>`: This class models a response from a service. Since services can sometimes (and will) fail, this class can have two states. The first, is when the data of type `T` was successfully received. The other case is when the service failed, with a customizable error code.

## The current infrastructure
After using `Callback` and `Response` for a while, we quickly realized that this pattern was not really allowing for clean code. Instead, we would end up nesting asynchronous callbacks to chain operations together (not even talking about parallel processing -_-). This is known as callback hell, and since there is "hell" in the name, it doesn't feel like a good pattern to use, right ? ;).

We therefore made the move to futures. Java has several interfaces (it seems like they have several interfaces for everything) for futures. The most mature one, `CompletableFuture<T>` represents a computation that can succeed with a result of type `T`, or fail with an exception. The nice thing about this class is that it comes with a good variety of helper functions that allow futures to be chained together, or run in parallel, in a rather concise manner.

## Asynchronous data processing in the UI
Asynchronous data processing in the view can be tricky, because it is easy to create data races. In android, all actions on the UI must be performed from the UI thread. But asynchronous responses often come from another thread, so the UI cannot be directly updated.

The solution is to use a `Handler` in activities where this problem occurs. A `Handler` is a thread-safe message/action queue that allows to pass information or post actions from different threads. When data arrives asynchronously, it can be handled by using `Handler.postAction(...)` to run the action on the UI thread.