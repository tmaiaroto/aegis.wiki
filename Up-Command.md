The `up` command does the most. It's the one that ultimately builds and deploys your serverless API.

It will run `go build` for you, but more importantly it does so with compiler flags that will target AWS Lambda's Linux servers. Unless you're running that architecture, you likely won't be able to run your built Go binary on your machine.

This is why the binary gets built with a set name. It will avoid conflicts with your app if you ran `go build` yourself.

After building the Go binary for the appropriate architecture, the `up` command will copy the Node.js shim over (since AWS Lambda does not inherently support Go) and will zip those files together. In your `aegis.yaml` configuration file, you can choose to keep this built Lambda zip around if you like. That way you can unzip and inspect it later or share it or upload it yourself even. You most likely won't need it, but it's an option.

Once the `up` command uploads the zip file to AWS, it will remove it for you automatically and clean up everything.