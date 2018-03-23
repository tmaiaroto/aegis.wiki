The `Tasker` is a scheduled task handler. It works in a similar fashion as the `Router` only it doesn't have middleware nor does it return responses to a client.

Scheduled tasks are created by convention. Each CloudWatch event is created with a static JSON payload and runs on a defined schedule. To create the events upon `aegis deploy`, simply create a `tasks` directory within your Aegis project (alongside your source code, alongside where you call `aegis deploy`). It will read all JSON files in that directory to create the CloudWatch events.

CloudWatch event rule names will be named with the following convention: `<function name>_<file name>` (without extension). So for example: `aegis_app_somefile`, where `aegis_app` was the name of the Lambda function (set in `aegis.yaml` config) and `somefile` was an actual file `tasks/somefile.json` (a `.` is an invalid character for CloudWatch rule name).

### Handling Tasks

So for example, add a `tasks/example.json` and in that file let's say you had:

```
{
    "schedule": "rate(1 hour)",
    "input": {
        "_taskName": "test",
        "foo": "bar"
    }
}
```

This would add a CloudWatch event that was called every hour. It would invoke your Lambda and give it the input JSON. So your Go handler would be given:

```
map[string]interface{}{
 "_taskName": "test",
 "foo": "bar",
} 
```

The `_taskName` is another convention here. You can register Task handlers using `Tasker`. For example:

```
func main() {
    tasker := aegis.NewTasker()
    tasker.Handle("test", handleTask)
    // This is a blocking call, that ultimately calls lambda.Start()
    // Using tasker.Listen() essentially makes this Go Lambda only good for handling the above task.
    // It would not respond to any HTTP requests via API Gateway, although an API URL would technically exist.
    tasker.Listen()
}

func handleTask(ctx context.Context, evt *map[string]interface{}) error {
    log.Println("Handling task!", evt)
    return nil
}
```

Note: All handlers must return nil or error. While there is no response to the user, this isn't an HTTP request through API Gateway or anything...There is error logging within XRay and Aegis wraps all handlers with XRay subsegments and annotations. So when an error is returned, it's logged in XRay.

### Fall Through/Catch All Handler
You can also provide a catch all handler function (by default it's just an empty function that does nothing - essentially unhandled tasks still invoke your Lambda function, but are disregarded).

```
tasker := aegis.NewTasker(taskerFallThrough)
```

The fall through handler will be called if no matching task name handler was found for the event's `_taskName` value. If the `_taskName` value even exists on the static JSON coming in. Remember that it is a convention, not a requirement.

So it is entirely possible for you to handle *all* CloudWatch events through one handler function. At that point, it's up to your application code to determine what to do and how to distinguish multiple events.

### Updating Tasks
To update the schedule of a task, simply adjust the "schedule" value in the JSON file for the given task. The next `aegis deploy` call will update the schedule. 

The same goes for the static JSON payload. Simply update it and deploy anytime you need.

### XRay Tracing
Task handling is integrated with AWS XRay. A new subsegment called `TaskHandler` is added along with annotations for `TaskName` (the `_taskName` value, or "*" if you didn't define one) and `FallthroughHandler` (true or false).

This allows you to easily see if a handler has failed and ran into an error using XRay. It also allows you to easily see how long your handler took to execute.

Also note that the CloudWatch event static JSON input is stored in the metadata of the XRay trace as well.

This is why you must return nil or error with your handler. In fact, all Aegis handlers follow this convention.