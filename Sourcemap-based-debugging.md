# Sourcemap-based debugging
***TODO: This section***

  - Okay, so after all of the above, we finally get to the whole point of this thing: debugging
  - How sourcemaps work.
    - Sources, sourceRoot, and the joy of relative and absolute paths.
    - Annoyances with folders
    - The bane of the grey debugging circle
    - How to debug sourcemaps
      - edit them directly!
    - The house of cards that is getting sourcemaps set up with multiple folders.
      - Combo of: Tsconfig's outfile (&quot;willgetrenamedanways.js&quot;)
        - Sourcemaps not found without this.  Need to remember why…
      - Gulp.src's &quot;base&quot; field
      - Proper basing of files
      - And the coup de grace: removing the front slash from minified builds.
