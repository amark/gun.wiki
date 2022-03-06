Well, what a journey.

If you want a tldr;: `console.log()`, or more accurately `process.stdout.write()`, in javascript will never show you the escape characters. So, don't depend upon `console.log()` output for verifying whether or not your escape characters are truly inside of your JSON object--unless you console.log the actual variable.