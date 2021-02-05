# PR 642 (WIP, script still update from first tests feedback)
To update from old radium version to post #642

[update-642.sh](https://gist.github.com/dlyr/48d42b926ef8a8dc370e0c2be5ef0b20)

Run this script, it will edit files from the current directory, please remove any by product directory before (as build, bundle, install...)

__To actually edit the file, change dododo=0 to dododo=1 in the script__


You can also change the paths in every find commands ( form `.` to `src` for instance ).

Some manual tweaks are needed after for forward declaration.

You can also "source" the file (this will run the script and also define the function in current bash), or copy/paste the functions in bash, to manually update _one_ namespace or include with 

```sh
update_include_from_filenames src/Radium/Include/Path/Before/file.hpp src/Radium/Dir/After/
update_namespace My::NameSpace::Prefix::Before My::NameSpace::After::Replace::Prefix
``` 

