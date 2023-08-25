# Python GFX Scripts

Our mod uses several python scripts to automate certain image-editing tasks, as well as the creation of ´.gfx´ files.

Currently, the following functions are supported:
- Automatically creating decision-icons with the correct transparency and GFX entries
- Automatically create GFX entries for focus icons and their shines
- Automatically crop and resize leader portraits to their advisor version and create GFX entries for both
- Automatically crop report-event-pictures and create GFX entries
- Automatically create GFX entries for national spirit icons

## Dependencies

### Python

As may be obvious, running any of these python scripts requires python to be installed on your PC. The easiest way to install it may be to simply click 'Get' and 'Install' in the [Windows Store](https://www.microsoft.com/store/productid/9NRWMJP3717K?ocid=pdpshare). Alternatively, you can manually download and install it from [here](https://www.python.org/downloads/).

### Python-Wand / Imagemagick

The scripts used for leader portraits, decisions and event-pictures do some image-editing which requires an additional python module, called python-wand.

To install it, do the following: 
- Download and install ImageMagick from [here](https://imagemagick.org/script/download.php#windows). This is required by python-wand to run on Windows.
- Install python-wand by typing `pip install wand` into a commandline.

# Using the scripts

Open a commandline (Powershell, for example) in the `tools/` folder and run

```
python.exe .\make_gfx.py
```

The program will automatically prompt you for what script/function you want to run and where to write the output to.

You can also run these functions directly by supplying "-s [subscript] -o [outputfile]" arguments.

## Functions and Commands

Here are what functions (subscripts) you can use, what exactly they do and what command you should run to use them:

### Decisions

Command: `python.exe .\make_gfx.py -s decisions -o decisions`

Effect: Will take every .dds file in `gfx\interface\decisions\unmasked`, give them the correct transparency, save the result into `gfx\interface\decisions` and then add a GFX entry for that file with the name `GFX_[file_name_without_dds]` into the `interface/decisions.gfx` file.

### Focus icons

Command: `python.exe .\make_gfx.py -s goals -o goals`

Effect: Will take every .dds file in `gfx\interface\goals` and add a GFX entry for that file with the name `GFX_[file_name_without_dds]`, as well as the correct entry for the shine into `goals.gfx`.

### National Spirits

Command: `python.exe .\make_gfx.py -s spirits -o spirits`

Effect: Will take every .dds file in `gfx\interface\ideas\national_spirits` and add a GFX entry for that file with the name `GFX_[file_name_without_dds]` into `spirits.gfx`.

### Event pictures

Command: `python.exe .\make_gfx.py -s report_eventpictures -o reporteventpictures`

Effect: Will take every .dds file in `gfx\event_pictures\unmasked`, crop them correctly and add a GFX entry for that file with the name `GFX_[file_name_without_dds]` into `reporteventpictures.gfx`.

### Leader portraits

Command: `python.exe .\make_gfx.py -s leaders -o leaders/lotr_leaders_dwarves 0_generic_Dwarves`

Effect: Will take every .dds file in `gfx/leaders/0_generic_Dwarves`, create small versions with the grey frame and put them into `gfx/leaders/0_generic_Dwarves/small`.
It will create a GFX entry for the large one called `GFX_[filename_without_dds]` and two entries for the small one: `GFX_[filename_without_dds]_small` and `GFX_idea_[filename_without_dds]`.
All the GFX entries will be saved into the given output file.

Naturally, you can call this command for any folder inside the gfx/leaders directory. Simply replace the last two arguments given in the command.
Example:
`python.exe .\make_gfx.py -s leaders -o leaders/lotr_leaders_men 0_generic_Men`
