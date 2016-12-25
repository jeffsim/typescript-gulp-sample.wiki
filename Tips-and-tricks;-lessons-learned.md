Things that I discovered or worked out as I was creating this project.

Note: all are as of time of writing.  Thx to internet reality, likely out of date by the time you read this.  Hello future reader!

## Chrome's massively annoying "Restore pages?" dialog
Does Chrome complain every time you stop and restart debugging with a dialog about not shutting down correctly?
<br/>
<div style="text-align:center"><img src="http://getduality.com/websiteImages/hateThisDialog.png" alt="God I hate this dialog"/></a><br/>
<i>God I hate this dialog</i></center></div>

To fix this, Add this to your build configuration in launch.json:
```
"runtimeArgs": [
    "--disable-session-crashed-bubble",
    "--disable-infobars"
]
```

## How do I call a function when gulp is done?
Want to call a function when gulp finishes it's thing?  Listen for 'end' and call your function; e.g. add this to the end of the list of pipes:

```
  .on("end", () => taskTracker.end());
```

## Want to compile faster?

Add skipLibCheck:true to tsconfig.json (all of them).  This skips type-checking of d.ts files.

Reference: [Typescript 2.1 what's new](https://github.com/Microsoft/TypeScript/wiki/What's-new-in-TypeScript#new---skiplibcheck)

## Why not just use "declaration:true" in tsconfig.json to get d.ts files?

Two reasons:

1. It doesn't work with allowJS: true, which is needed if you want to include pre-existing .js files in your bundle

2. Because I couldn't get it to work yet w/ everything else.  Still trying!

## Want to access a global variable from another file?

Use 'global'.  e.g.:

```
// file1.js
global.test = 1;

// file2.js
require("./file1")
console.log(test);    // <-- "1"
```

Reference: [https://github.com/aseemk/requireDir/issues/3](https://github.com/aseemk/requireDir/issues/3)

## Want to filter to just changed files?
See the section above on incremental builds for why you don't.  But if you *do*, then:

Option 1: Use [gulp-changed-in-place](https://github.com/alexgorbatchev/gulp-changed-in-place)
* Pro: Does what it says it does
* Con: Uses expensive hashes instead of checking modification time.  On the plus side, that's probably a safer way to go in some edge cases.
* Con: Doesn't work with Typescript.

Option 2: Check out the commented-out filterToChangedFiles function in this project's gulpfile.js.
* Pro: Uses faster timestamp comparison.
* Con: Not tested against scenarios like deleted files.
* Con: Also doesn't work with Typescript.

## problemMatchers don't work with output window
* Q: Why isn't tsc problem matcher working?
* A: Because pattern matchers don't (yet) apply to output window, which only works with absolute paths
* SEE: [https://github.com/Microsoft/vscode/issues/6217](https://github.com/Microsoft/vscode/issues/6217)

## Want to see what files are in the current stream?
See the outputFilesInStream function in this project's buildUtils.js.  It can be used like this:

```
return gulp.src(filesToCompile)
           .pipe(ts())
           .pipe(outputFilesInStream())
           .pipe(gulp.dest(".");
```

## Want to require your own file in gulpfile.js but require() can't find it?
If the file is in your project root folder, then use something like this:

```
var buildSettings = require("./buildSettings");
```

The './' is necessary because require looks in ./node_modules by default, and you need it to look in the current (.) folder (root) instead.

## Is glob not finding your file?
Try using glob.sync instead

```
glob.sync("**\*.ts");
```

## Still getting 'duplicate identifier' warnings and you'd swear you don't have a duplicate?

Try disabling allowJs in the project's tsconfig.json file.  If that's set, then ambient typings are apparently also grabbed from built .js files in the folder.  Doesn't quite sound right when I say it, but that change made the difference for me, so give it a try.  If that fixes it but you need to use allowJs (e.g. to include pre-existing js files in a bundle), then consider pushing compiled files to /dist instead of your source folder.