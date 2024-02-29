# Python GFX Scripts

Our mod uses several python scripts to automate certain image-editing tasks, as well as the creation of ´.gfx´ files.

## Dependencies

To use these scripts you may have to install some dependencies. Look below for instructions:

### Python

As may be obvious, running any of these python scripts requires python to be installed on your PC. The easiest way to install it may be to simply click 'Get' and 'Install' in the [Windows Store](https://www.microsoft.com/store/productid/9NRWMJP3717K?ocid=pdpshare). Alternatively, you can manually download and install it from [here](https://www.python.org/downloads/).

### Python-Wand / Imagemagick

The scripts used for leader portraits, decisions and event-pictures do some image-editing which requires an additional python module, called python-wand.

To install it, do the following: 
- Download and install ImageMagick from [here](https://imagemagick.org/script/download.php#windows). This is required by python-wand to run on Windows.
- Install python-wand by typing `pip install wand` into a commandline.

# Using the scripts

There are two primary ways of using the scripts: By running the bat-files, or by using the master-script.
I recommend using the bat-files, as they further reduce the possibility of human error and keep things consistent.

## Bat-Files

To run a script using its bat-file is very simple:

Inside the `tools/` folder, double-click on the `.bat` file of the script you want to run. That's it!

## Master-script

Open a commandline (Powershell, for example) in the `tools/` folder and run

```
python.exe .\make_gfx.py
```

The master-script will automatically prompt you for what script/function you want to run and where to write the output to.

You can also run these functions directly by supplying "-s [subscript] -o [outputfile]" arguments.

# Scripts

Below is a list of what each bat-file script does and how it can be used:

- *decisions:* Put your raw, unedited decision images into `gfx\interface\decisions\unmasked`, then run the script. Afterwards use `icon = GFX_[file_name]` in your decisions.

- *eventpictures:* Put your raw, unedited pictures into `gfx\event_pictures\report_events\unmasked`, then run the script. Afterwards use `picture = GFX_[file_name]` in your events.

- *goals:* Put your focus-icons into any folder inside `gfx\interface\goals`, then run the script. Afterwards use `icon = GFX_goal_[file_name]` in your focuses.

- *leaders:* Put your large leader-portraits into any folder in `lotr\gfx\leaders`. When you run the script, enter the folder name. Afterwards use `GFX_[file_name_in_lowercase]` for the large portraits, and `GFX_idea_[file_name_in_lowercase]` for the smaller, framed portraits.

- *mios:* Put your MIO traits, policies and emblems into the respective folder inside `gfx\interface\military_industrial_organization`, then run the script. Afterwards use `icon = GFX_[file_name]` in your MIOs.

- *newseventpictures:* Put your raw, unedited pictures into `gfx\event_pictures\news_events\unmasked`, then run the script. Afterwards use `picture = GFX_[file_name]` in your news-events.

- *spirits:* Put your national spirit icons into `gfx\interface\ideas\national_spirits`, then run the script. Afterwards use `picture = [file_name]` in your ideas.

- *statemodifiers:* Put your state-modifier icons into `gfx\interface\state_modifiers` and run the script. Afterwards use `icon = GFX_[file_name]` in your dynamic modifiers.

- *traits:* Put your unit-leader trait icons into `gfx\interface\traits` and run the script. Make sure to name your trait exactly the same as the file.

### Flags script

There's a script that automatically resizes flags to the medium and small sizes (as well as the large one if you provide a PNG).
However, this particular script requires `pillow` as an additional dependency to run. (don't ask why)

Simply run `pip install pillow` in a commandline, then the script should work fine.