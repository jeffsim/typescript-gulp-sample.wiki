# Debugging the gulpfile

Here's how to debug the build environment itself; add the following to launch.json's configurations group, and then select
the 'node gulp.js' option from VS Code's debug dropdown, drop a breakpoint into gulpfile.js, and build.
```
{
    "name":"node gulp.js ...",
    "request": "launch",
    "type":"node",
    "program":"${workspaceRoot}/node_modules/gulp/bin/gulp.js",
    "stopOnEntry":false,
    "args":["build-all"],
    "cwd":"${workspaceRoot}",
    "runtimeExecutable": null,
    "env":{}
}
```
Note that you'll can specify the build task to run via the 'args' field
