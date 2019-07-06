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
### Clips
-todo
### Mirrors
-todo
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
### Inserting Running Numbers
-todo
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
The `create` command is a complex command. It used for creating objects in Rattlecan. It has multiple branching paths, depending on what type of object you want to create, like a section or decal.

If you see `*` that means this information is required within the command. Otherwise, it is not required, and will often default to some value. For example, when you create a section generically (like `create section`), it will default to white with no submaterial isolation indexes.

Paths:
* `create section [r,g,b] [index1,index2...]`
* `create clip`
* `create mirror`
* `create decal`
* `create text3d [text]*`
* `create var [varname]* [data]*`

## Command List
All information in the following command list can be found in the chip itself with the `help` command.

Many commands have a shorthand, and their listed from shortest to longest in the Commands column of the table.

Commands | Takes | Description
:-:|:-:|:-
`load` | `filename:string` | Loads a scheme from the specified filename.
`save` | `nothing` or `filename:string` | Saves a scheme with the specified name. If no filename is specified, it uses the last filename loaded or saved.
`ed,edit` | `nothing` | Switches to edit mode and loads the scheme in edit mode.
`op,oper,operation` | `nothing` | Switches to operation mode, and removes editor components.
`ref,refresh` | `nothing` or `type` | Refreshes the entire scheme if no type is specified. If a type is specified, it will refresh that section of the renderer. Types:<br />`5` \| `text` \| `text2d` \| `text3d` \| `decals` \| `elements`<br />`4` \| `sections`
`reset` | `nothing` | Resets and restarts the chip.
`clear` | `nothing` | Edit only. Clears and renders an empty scheme.
`undo` | `nothing` or `stepsback:number` | Edit only. Reverts to a previous point in history of the scheme. If number of steps back isn't specified, it will revert 1 step back.
`name` | `name:string` | Edit only. Sets the formal name of the scheme within the scheme table. Shows up when you load a scheme. Otherwise the name will default based off filename.
`col,color` | `r,g,b` | Edit only. Sets the currently selected object's color. You can provide just one number and it will be a greyscale brightness.
`mat,material` | `mat:string` | Edit only. Sets the currently selected object's material.
`scale` | `x,y` | Edit only. Sets the selected object's scale. Providing only one number scales the object based off the current aspect ratio.
`font` | `font:number` or `font:string` | Edit only. Sets the selected element's font. With Text3D elements, this is 0-3. Text2D elements have many fonts in string form, and more can be manually added. See above for list of fonts.
`text` | `text:string` | Edit only. Sets the selected object's text. You can insert `|runningnumber|` in the text field to automatically replace text with the current running number (this persists in the scheme).
`scan` | `nothing` | Scans the base prop and sets the rendered scheme's submaterials and bodygroups.
`del,delete` | `nothing` | Edit only. Deletes the selected object.
`preview` | `nothing` | Edit only. Hides all editor components for a quick preview. Is a toggle, `preview` to hide, `preview `again to show.
`rn,number,runningnumber` | `number` or `number-number` | Changes the running number or running number range. Can be embedded into scheme if done in edit mode. To insert a range, go into edit and put a dash between two numbers.
`create` | `type:string` | See [above](https://github.com/MagnumMacKivler/RLCPT2/wiki/RATTLECAN#The-create-command).

## Credits:
* Coded by Monkatraz.
* Many functions and lots of help provided by Magnum.