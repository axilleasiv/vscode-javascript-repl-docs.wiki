At this moment some of the source code is not open-sourced
but at the near future, all the code will be available in GitHub for review

But some of the code is already available in public.

- For asset bundling the extensions uses under the hood a modified version of [Parcel](https://parceljs.org/) bundler. Someone can find the modified version at the following [branch](https://github.com/axilleasiv/parcel).
- For code coverage, it uses a modified version of the istanbuljs library. Someone can find the modified version at the following [branch](https://github.com/axilleasiv/istanbuljs)
- For transforming console.logs and comment logs in users' code, the extension uses the following [babel-plugin](https://github.com/axilleasiv/babel-plugin-transform-custom-console)

If someone worries about analytics data or something else about the code that is not open-sourced yet, they could if they want to check the minified version of the extension. They would not find any post request to be happening or any plugin that sends the user's data. The extension collects logs data in the initialization of a repl session only and when errors occurred. If an error is an uncaught exception that is terminating the node process, an info window appears to the user and inform them, if they want to report an issue with or without the log data. If they select to report an issue and attach the log data, this can happen only manually by them, by copying all or some of the data and attach it to the reported issue in Github.
