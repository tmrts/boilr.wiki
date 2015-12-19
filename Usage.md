# Usage
Use `boilr help` to get the list of available commands.

## Download Template
In order to download a template from a github repository, use the following command:

```bash 
boilr download <github-repo-path> <template-name>
boilr download tmrts/boilr-example example
``` 

The downloaded template will be saved to local `boilr` registry.

## Save Local Template
In order to save a template from filesystem to the template registry use the following command:

```bash 
boilr save <template-path> <template-name>
boilr save ~/boilr-example example
``` 

The saved template will be saved to local `boilr` registry.

## Use Template
In order to use a template from template registry use the following command:

```bash 
boilr use <template-name> <target-dir>
boilr use example ~/Workspace/example-project/
``` 

You will be prompted for values when using a template.

## Reporting Issues
You can report issues **directly from the command-line**. 

Use the command, `boilr report`.

A markdown file will be opened where the first line is the issue title and the rest 
is the issue body. 

After creating the issue, save & exit the editor and you will be prompted for github credentials needed to create the issue.