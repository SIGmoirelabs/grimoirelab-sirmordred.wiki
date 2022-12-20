# On the Custom-Script feature

## Introduction & Intention

The intention of the custom-script feature is to make it easier for the user to create, adapt and combine new data enrichment schemes. In order to make this feature as intuitive as possible, we have made it as simple as possible. In the configuration of your mordred instance you may now specify one python file to be executed between the data enrichment and visualization steps. In addition, in order to promote a more plugin-like architecture you can also provide a collection of arguments (such as access data for the es server) to this script.

## Usage

In order to enable backwards-compatibility of this version of Mordred with the original, all of the following settings are optional. Presumed to be disabled if absent.

### Configuring the custom script task

Add the following section to your config.cfg:

```
[custom_script]
scriptsource = test.py
scriptargs = [suc,cess]
```

`scriptsource` denotes which script is to be run. Runnable scripts must be placed in the dedicated volume in order for the container to be able to find them (WIP). When running mordred non-containerized, this has to be the relative path from the current working directory.

`scriptargs` denotes the arguments to be given to the script. These will be transmitted as instantiated variables arg1, arg2, arg3, etc. with values corresponding to their position in the list.

For example, the script `test.py`:

```
print("I have been run " + arg1 + arg2)
```

will print `I have been run success`, in the console when following the examples here ver-batim.

### Enabling the custom script phase

To enable the custom script phase add `custom = true` to the `[phases]` section of your config, example:

```
[phases]
collection = true
identities = true
enrichment = true
panels = true
custom = true
```

When running Grimoirelab through microMordred, you additionally have to provide the `--custom-script` flag.