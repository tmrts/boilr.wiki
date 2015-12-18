# Install Script
Download [install](https://github.com/tmrts/tmplt/install) 
script and run it to install the `tmplt` binary.

The `tmplt` binary will be installed to `~/bin/tmplt`.

# Building from the Source Code
Download the source code repository and make sure you have 
a valid Go development environment. 

Then use the following commands in the source code repository:
```bash
godep restore
go install tmplt.go
```