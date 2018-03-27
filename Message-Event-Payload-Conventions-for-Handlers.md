There are a few instances where JSON messages are used to communicate between services. For instance, static JSON string is used in CloudWatch Event Rules that trigger Lambdas. Another example would be the JSON bytes passed to the Lambda invoke method in the AWS SDK.

Aegis prefers convention over configuration. There is no strict requirement that you format your messages a certain way. Just know what it means if you don't, so you know how to handle things.

The general convention is that fields in messages prefixed by an `_` are designed to minimize the chances of key name collision. In other words, there should be no good reason `_taskName` or `_rpcName` would conflict with any message you could possibly need to pass in the course of normal events. The key names mean something very specific and are unique enough.

The question is why though? Why are these conventional keys needed in the messages? It basically comes down to handlers and the options you have when architecting how their application will work. 

### Tasks
Multiple Tasks can be handled by one Lambda. Who said you must only do one operation per Lambda? Hogwash. Now, no offense if you like hogwash, go right ahead and do that if you like. The framework won't stop you. However, it also won't stop you if you want to have multiple CloudWatch rules trigger the very same Lambda with slightly different JSON messages.

So to support the different handling of these JSON messages (and without requiring the user to go through the trouble of writing if/else/case), Aegis has the idea of registering multiple handlers. These handlers are called when they encounter a matching event. Sometimes the only way to differentiate these events is from the payload itself.

So, we need to pass some sort of Task name in the message. Where should it go? Should it require you to put all your data under some "data" key? Well, maybe...But if we are trying to force as little convention upon you as possible, then no.

The hogwash drinkers don't want to wrap their payload in some unnecessary object either. Nor should they have to. Remember that all handler interfaces utilize a "fall through" or default handler. Whether you make use of it or not (and if you don't, it's just an empty function call).

So task handlers look for `_taskName` key in the JSON message. Interestingly enough, this does mean that those handlers can be triggered by sources other than CloudWatch Event Rules. That's not necessarily a bad thing (cough, cough, integration tests).

### RPCs
"RPCs" or remote procedure calls, is really just to say the Lambda invoking another Lambda. LRPC? Inter-Lambda? Nah, RPC. So here too we can handle multiple calls in the same Lambda.

In this case, `_rpcName` is the key used to determine which handler gets used. Not the Lambda function name (that's a separate argument in the call), but the actual RPCHandler being used once the Lambda gets the JSON message. Again, a fall through handler can be used so this key isn't even required at all.

### API Gateway
So one type of handler that doesn't follow this convention is the router that handles requests from API Gateway. The reason here is that not all requests need a payload and the incoming event is typed. We know that it's coming from API Gateway. We also get a request struct that looks strikingly familiar.

So instead of some sort of _pathName key, we have the request path. Though, yet again, even the router has a fall through you could use as well.

### Fall Through Handlers
"Fall through", "root", "catch all", whatever you want to call them, these handlers are there to help handle the unknown as best as possible. The router call it a "root" handler. Tasker and RPCHandler have them registered as `*` so they don't conflict with any other named handler. The Handlers struct (that allows multiple types of handlers to work at the same time in any given Lambda) calls it a DefaultHandler. The only one that's different is this DefaultHandler, which is only used if you're using `handlers.Listen()`. This one is the last ditch effort to handle the event really. Even defining it is optional. It will, by default, not do anything but return an error about the event being unhandled. At that point, it is an unhandled invocation.

So if you haven't guessed it by now, you can say hogwash to all this nonsense and use the fall through handlers to handle everything.

You could use the router for API Gateway requests and then the `handlers.DefaultHander` for everything else. You could completely skip the use of tasks, RPCs, etc.

Just note that the specific handlers from Tasker, RPCRouter, and so on, will not be called unless these keys exist in the event message. Not even the fall through handlers. It doesn't matter what their value is if you use the fall through handlers alone...But they must be present in the message for the handlers to even be used. That is what makes the invocation a "task" or "RPC" or whatever else. That's the convention and that's how they are identified.

Of course you can still handle event messages on your own without the use of these interfaces. Aegis is both a deploy tool and a framework/helper.