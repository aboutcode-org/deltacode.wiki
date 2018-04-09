## Output Formats

DeltaCode provides two output formats for the results of running a DeltaCode codebase comparison: `JSON` and `CSV`.  

### JSON

The default output format is `JSON`.  If the user does not include an output flag (`-j` or `--json-file`) followed by the path to the output file in the command-line input, the results of the DeltaCode comparison are displayed in the console.  The results are saved in a `.json` file if the user includes the `-j` or `--json-file` flag and the output file's path, e.g.
```
deltacode -n [path to the 'new' codebase] -o [path to the 'old' codebase] -j [path to the JSON output file]
```

### CSV

Once a user has generated a `JSON` output file with DeltaCode, he or she can also convert that `JSON` output to `CSV` format by running a command with this structure:
```
 python etc/scripts/json2csv.py [path to the JSON input file] [path to the CSV output file]
```
See also [JSON to CSV Conversion](https://github.com/nexB/deltacode/wiki/JSON-to-CSV-Conversion).

## Overall Structure

### JSON

[to come]

### CSV

[to come]
