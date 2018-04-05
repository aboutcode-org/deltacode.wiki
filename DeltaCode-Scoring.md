## Delta Objects

A Delta object represents the file-level comparison (i.e., the "delta") of two codebases, typically two versions of the same codebase, using ScanCode-generated `JSON` output files as input for the comparison process.  DeltaCode's naming convention treats one as the "new" codebase and the other as the "old" codebase depending on how the user constructs the command-line input, e.g.
```
deltacode -n [path to the 'new' codebase] -o [path to the 'old' codebase] [...]
```

A DeltaCode codebase comparison results in a collection of Delta objects.  Each Delta object includes the following fields and values:

1. `factors`: A string representing the factors that characterize the file-level comparison and resulting score, e.g., 
```
      "factors": [
        "added",
        "license info added",
        "copyright info added"
      ],
```
2. `score`: A number representing the magnitude/importance of the file-level change -- the higher the `score`, the greater the change.
3. `new`: The ScanCode-based file attributes for the codebase designated by the user as `new`.
4. `old`: The ScanCode-based file attributes for the codebase designated by the user as `old`.

## License Additions and Changes

xxx:

1.  aaaaa
2.  bbb

## Copyright Holder Additions and Changes

xxx:

1.  aaaaa
2.  bbb

## Moved, Removed and Unmodified

xxx:

1.  aaaaa
2.  bbb