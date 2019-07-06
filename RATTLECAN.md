# RATTLECAN
Rattlecan is a paint scheme editor made in Expression 2 designed for locomotives included in Magspack 2.
### Table of Contents:
* [Basics](https://github.com/MagnumMacKivler/RLCPT2/wiki/RATTLECAN#Basics)
* [Editor Controls](https://github.com/MagnumMacKivler/RLCPT2/wiki/RATTLECAN#Editor-Controls)
* [Objects](https://github.com/MagnumMacKivler/RLCPT2/wiki/RATTLECAN#Objects)
* [Commands](https://github.com/MagnumMacKivler/RLCPT2/wiki/RATTLECAN#Commands)
* [Command List](https://github.com/MagnumMacKivler/RLCPT2/wiki/RATTLECAN#Command-List)
* [Credits](https://github.com/MagnumMacKivler/RLCPT2/wiki/RATTLECAN#Credits)

## Basics:
Rattlecan loads "schemes" from saved text files in your E2 folder. These schemes contain the entirety of the information required to render them, and do not require any manual editing within configurations or within the Expression 2 chip itself. These schemes can be created with Rattlecan, and is its primary "selling point" so to say.

To elaborate, Rattlecan has two modes. The first is Operation. In Operation, Rattlecan will render the loaded scheme onto the locomotive, and then pause. The second mode is Edit. In Edit, Rattlecan will load the scheme with editor props that are used to modify the scheme. This will also open up many chat commands used to spawn editor components (props), or edit specific bits of information within the scheme itself (such as its running number).

You would then save this scheme you have created/modified, and be able to load it on any locomotive equipped with Rattlecan. This isn't to say that it would automatically adjust your schemes for various locomotives, it just supports saving and loading of any scheme.

As you might eventually find out, Rattlecan has _a lot_ of commands and features. They are all listed below. Rattlecan is mostly intuitive once you know these commands.

## Editor Controls
-todo write up controls, which is just editor weapon, E, and up and down arrows

## Objects
### Sections
Sections are colored bits on the base prop. They are only separated with clip props, and these act like normal holoclip planes, but moved around and defined with a prop.

-todo add info on submaterial isolation, coloring, and submaterial overrides

-todo list of commands affecting sections
### Decals
Decals are a flat 2D plane with a texture on it. They can be scaled on the X and Y axis', colored, and have their material changed. They can also be mirrored, and be affected by clips.

-todo list of commands affecting decals
### Text3D
Text3D elements represent text composed of 3D props, from SProps. They have 4 fonts, can be scaled on X and Y axis', can be colored, and can have their material changed. They can also be mirrored.

-todo list of commands affecting text3d elements
### Text2D
Text2D elements represent text comprised of 2D planes with textures on them. There is many fonts, can be scaled on X and Y axis', and can be colored. They can also be mirrored.

-todo list of commands affecting Text2D elements
### Holo
Holo (short for Hologram) elements are simple generic holograms. They can have their model changed, can be scaled on any axis, can be colored, and can have their material changed. They can also be mirrored, and affected by clips.

-todo list of commands affecting Holo elements
## Commands
### A few clarifications for this page
* Whenever something is in brackets, like `[command]` it means you can put something in that spot, without the brackets.

### Prefix
All commands are started with a command prefix, which can be changed in the chip configuration. By default, it is simply the period character. It does not matter if you follow the prefix with a space or not. Whenever this page states "use `x` command" it is expecting this prefix before it.

Examples of a full command with a prefix: 
* `.create section`
* `.rc create section`
* `.rccreate section` | This is technically valid, but messy.
* `;create section`

### Automatic Lowercasing
Whenever you type something in for a command, it is automatically lowercased. You can avoid this by putting that in quotes.

Example: `text "This text won't be lowercased!"`
### Variables
Variables are a method of storing information to be used later. A frequent example would be a specific color that you don't want to repeatedly type or don't want to push to memory. They are used with `$` as a prefix, like `$green`. To create a variable, you do the following:

`create var [varname] [data]`

These created variables are saved into the scheme, so you don't have to remake them again. You can also overwrite variables just by defining them again. Note: Variables are a one-time operation when used in a command, and won't automatically change anything they were used in.

Examples:
* `create var green 0,255,0`
* `create var $acrylic models/proppertextures/acrylic` | You don't have to put a `$`, it will filter it out.

Usage examples:
* `create section $green`
* `material $acrylic` | But now, you have to put a `$` prefix.

### The `create` Command
The `create` command is the most complex command. It has multiple branching paths, depending on what type of object you want to create, like a section or decal.

## Command List
All information in the following command list can be found in the chip itself with the `help` command.

Commands | Description
-|-
`create` | Test

## Credits:
* Coded by Monkatraz.
* Many functions and lots of help provided by Magnum.