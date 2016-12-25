# taskTracker
Simple way to output task start and end times using gulp's formatting.  Useful since I jump
out of tasks and into functions pretty quickly in this project because parameters are nice (DRY, you know?)

Using it is easy: Include the following before a task

```
    var taskTracker = new TaskTracker("precopyRequiredFiles");
```

and this after it:

```
taskTracker.end()
```

I typically call taskTracker.end() in a gulp call using the 'end' stream event, like this:

```
var taskTracker = new TaskTracker("doing the compile thing");
return gulp.src(filesToCompile)
           .pipe(ts())
           .pipe(gulp.dest(".")
           .on("end", () => taskTracker.end());

```

which gives me output like this:

```
[07:48:47] Starting doing the compile thing
[07:48:48] Finished doing the compile thing after 0.15 s
```
