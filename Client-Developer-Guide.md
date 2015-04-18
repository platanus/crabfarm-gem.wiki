# Crabfarm client developer guide

A **crabfarm client library** should implement the following behaviour:

1. Should be able to start a new crawler session.
2. Should be able to change a started session state by invoking one or more navigators.
3. Should be able to expose to the user the last successful navigation output.
4. Should be able to expose to the user the last errored navigation error and backtrace.
5. Should always close the session when done with it.

Also, a client library should be able to implement at least two execution modes: **local** and **remote**.

The following sections gives information on how to implement the behaviour described at the beginning for each of the execution modes:

## Local execution

Locally the crawler is controlled using the server mode REST API.

##### 1. Starting a crawler session

To start a session locally the client should just span the crawler process in server mode:

```
crabfarm s -p 3000
```

The client should store the process pid so it can terminate it when necessary.


##### 2. Changing the session state

Once the server is started, the client can command the crawler to change its state by sending a **PUT** request:

    PUT /api/state
    {
      "name": "navigator_name",
      "params": { /* optional navigator params */ }
    }

The response looks like:

    {
      "name": "navigator_name",
      "params": { /* optional navigator params */ },
      "doc": { /* output document structure */ }
    }

Error codes:

* 400: Bad request, response contain invalid attributes.
* 408: Timeout, request still processing, response is empty. 
* 409: Conflict, attempted to update while crawler is busy.
* 500: Crawler error, response contains error message and stacktrace.

Special attention should be given to error codes when changing state:

* If a change state request ends in a **408 Timeout** code, repeating the request will not start a new navigation but will join the ongoing one. 
* Trying to change to another state while the navigation is in process will result in a **409 Conflict** error. 
* To wait for a navigation to finish you should repeat the request until the server responds with something different than the **408 Timeout** code.


##### 3. Getting last navigation output

When a change state request succeeds, its response contains a `doc` property that holds all the data generated during the navigation.

It is also posible to get the current crawler state by sending **GET** request:

    GET /api/state

The response looks like:

    {
      "name": "navigator_name",
      "params": { /* optional navigator params */ },
      "doc": { /* output document structure */ }
    }


##### 4. Exposing last navigation crawler error

When something inside the crawler code fails, a **500 Internal** Error code is returned by the current request. Inside the errored response body the following JSON document is written:

    {
      "exception": "error name",
      "backtrace": [ /* complete error backtrace */ }
    }

This can be used by the client library to raise an exception with meaningful information.

#### 5. Closing the crawler session

Just terminate the process (hopefully in a graceful manner) using the pid obtained in step 1.


## Remote Execution

Coming soon!
