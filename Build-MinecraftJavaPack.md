# `Build-MinecraftJavaPack`

This cmdlet lets you to build a Minecraft: Java Edition resource pack or data pack.
It uses the command line utility of 7-Zip for creating the pack.

## Arguments
- `-SourcePath`: This argument takes a source path as a parameter. This argument is optional. If not present,
  it takes the present directory as an argument.
- `-FileName`: This argument takes the filename of the pack to be created as a parameter. This argument is mandatory.

## Usage example
```
PS > Build-MinecraftJavaPack -SourcePath "path\to\source\dir" -FileName packname.zip
```

## Recommendation
If you try to build a package in the same directory from which you pull files to build it, you may run into problems
when you try to update the package later on. That being the packer could include the original ZIP file in the new
archive, which generally isn't wanted. You may be tempted to just include the name of the ZIP file in the `.packignore`
file (description below), but more simple and recommended solution is to separate the source and the target directories.

## `.packignore`
This file is heavily inspired by the GitHub's `.gitignore` file. It's a simplified version, you just specify
which files should not be included in the final package. Think of graphics editor files, temporary files,
and some comment files that are not necessary for the pack itself to function or are not supposed to be shipped.

### Example contents
```
# This is a comment. This will be ignored.
*.psd
*.txt
.vscode/
.datapack/
```
