# Bundling

## Ways to bundle
Project output is automatically bundled into a single js file.

In addition, ProjectGroups can have all of their projects' outputs bundled into one file.

***TODO: Details***

Finally, Projects from different ProjectGroups can be bundled via Aggregate Bundles.

***TODO: Details***

## Internal Namespaces vs External modules

***TODO: The following is my unvetted assumption on how things work based on what I've seen***

When breaking your project apart into multiple files, you have two approaches to bundling and referencing functionality within other files:

1. Use Modules (nee 'external modules') and 'import'

    * I didn't do this as I want a single bundled file and single network call. I assume there's a magical way to start with this approach and have the build process do the bundle
  (an amorphous blob of phrases like 'webpack', 'browserify', and others comes to mind), but I didn't track that one down.
  Besides: coming out of .net, it's hard to say no to namespaces.  Yes, I'm weak.

2. Use Namespaces (nee 'internal modules') and '/// references'
    * This is the model I adopted here, for reasons.
    * See the section below on [Ordering files for typescript build](#ordering-files-for-typescript-build) for details.
    * I believe that this is the point where I had to add 'outFile:' to editor's tsconfig.json file.

Reference: [Names and Modules on Typescript site](https://www.typescriptlang.org/docs/handbook/namespaces-and-modules.html)
