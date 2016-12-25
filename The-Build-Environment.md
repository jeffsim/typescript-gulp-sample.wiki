# The build environment

## Folders

These are the folders that exist or are created by this build environment.

The following folders apply to all build environments

| Folder | Contents |
| --- |--- |
| /bld | Default location for built files.  Can be changed in buildSettings.
| /dist | Default location for final, distributable files.  Can be changed in buildSettings.
| /gulpBuild | Contains build files included by gulpfile.js

The following folders are specific to the 'duality' project, and demonstrate a variety of build scenarios

| Folder | Contents |
| --- |--- |
| /editor | This is the main project
| /plugins | Contains a collection of 'built-in' and 'non-built-in' projects
| /samples | Contains a collection of sample applications which include and use Duality.
| /tests | Contains a collection of tests that demonstrate how to use wallaby to verify functionality of Duality and the plugins.

And finally, the moreExampleBuildEnvs folder includes other examples of how to set up the build environment

## Build-related files

***TODO: buildUtils.js etc***

### buildConfig.js

This file sits in the root of your build environment, alongside gulpfile.js.  It's loaded at the start of the build process,
and defines everything about building your project.  **This should be the only file that you have to change**.

## The Project System

The project system in this build environment supports a variety of self-contained projects as well as dependencies between them.

## ProjectGroups and Projects
ProjectGroups and Projects are the core top-level containers for the build system.
They are custom concepts created in this gulpfile; gulp has no built-in concept of projects.
One gulpfile compiles all of the Projects in all of the ProjectGroups.

### ProjectGroups
A ProjectGroup is a collection of Projects. A ProjectGroup contains information that pertains to all Projects in the group;
e.g. whether or not they are libraries, common files used by all of them, etc.  editor, plugins, tests, and samples are all examples of ProjectGroups.

Here's the structure of ProjectGroup:

***NOTE: This is currently out of date***

| Field | Type | Description |
| --- | --- | --- |
| *name* | string | Name of the project group; output in the task header during build process |
| *tsConfigFile* | string (optional) | The projects in a ProjectGroup can either (a) use a common tsconfig.json file, or (b) use a tsconfig file per project.  If (a), then set this to the location of that file |
| *filesToPrecopyToAllProjects* | fileCopy[] \(optional) | List of files that should be precopied to all projects within the ProjectGroup fileCopy structure = {src:string, dest: string}.  src is relative to root; dest is relative to each project's path |
| *filesToPrecopyOnce* | fileCopy[] \(optional) | List of files that should be precopied once before projects are compiled. Example usage: all tests reference the same duality*.d.ts, so copy it once into the tests/typings folder.  NOTE: paths are relative to root |
| *commonFiles* | string[] \(optional) | List of files that should be including in compilation of all projects in the ProjectGroup.  e.g. All Tests include tests/typings/*.d.ts |
| *projects* | Project[] | List of Projects within the ProjectGroup |

### Projects
Projects are the 'meat' of the system.  They come in two varieties; application projects and library projects.  Each project
is self-contained (but can contain dependencies on other previously-built projects).

Structure of Project object:

***NOTE: This is currently out of date***

| Field | Type | Description |
| --- | --- | --- |
| *name* | string | Name of the Project
| *path* | string | Path of the Project relative to root
| *files* | string[] | List of files to compile; relative to project path.  If unspecified, defaults to '["**/*.ts"]', which == all TS files in the project folder.


## Programmatic API for Project and ProjectGroup creation
A build configuration can be defined using a JS object, as shown in the simpleLibraryAndApp sample:

```
var buildConfig = {
    projectGroups: {
        // Define the build config for the example library which will be referenced by the example app below.
        testLibrary: {
            projects: {
                testLibrary: {
                    path: "moreExampleBuildEnvs/simpleLibraryAndApp/testLibrary",
                    generateTyping: true
                }
            }
        }
    }
};

// Add the example app, which uses the above library
buildConfig.projectGroups.testApp = {
    projects: {
        testApp: {
            path: "moreExampleBuildEnvs/simpleLibraryAndApp/testApp",
            // Declare testLibrary as a dependent project so that testLibrary's d.ts and .js files will be copied
            dependsOn: [buildConfig.projectGroups.testLibrary.projects.testLibrary],
        }
    }
}
```

You can also create a build configuration using the BuildConfiguration APIs, as shown in the programmaticBuildConfig sample:

```
var buildConfig = new BuildConfiguration();

// Add test library project to the build config
var testLibrary = buildConfig.addProject({
    name: "testLibrary",
    path: "moreExampleBuildEnvs/programmaticBuildConfig/testLibrary",
    generateTyping: true
});

// Add test app project to the build config.  set dependency on test library.  This drives build order & also
// copies and includes library's js and d.ts files in compilation and for ambient typing.
// Note that we are not aggregating the bundles (lib and app) together.  For an example of that, see simpleAggregateBundle sample
buildConfig.addProject({
    name: "testApp",
    path: "moreExampleBuildEnvs/programmaticBuildConfig/testApp",
    dependsOn: [testLibrary],
});
```
