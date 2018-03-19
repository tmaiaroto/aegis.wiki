The `deploy` command does the most. It's the one that ultimately builds and deploys your serverless API.

It will run `go build` for you, but more importantly it does so with compiler flags that will target AWS Lambda's Linux servers. Unless you're running that architecture, you likely won't be able to run your built Go binary on your machine.

This is why the binary gets built with a set name. It will avoid conflicts with your app if you ran `go build` yourself.

After building the Go binary for the appropriate architecture, the `deploy` command will zip and upload it to AWS for the Lambda function. The command will automatically remove the built binary to be tidy.