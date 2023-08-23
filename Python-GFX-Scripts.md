# Python GFX Scripts

Our mod uses several python scripts to automate certain image-editing tasks, as well as the creation of ´.gfx´ files.

Currently, these are the scripts available:

- For leader portraits (for advisors, unit-leaders, country leaders and operatives): `gfx/leaders/_small_portrait_gen`
- For decision images: `gfx/interface/decisions/_decision_icon_masker`
- For national spirits aka ideas: `gfx/interface/ideas/national_spirits`
- For focus icons aka goals: `gfx/interface/goals/_goals_gfx_maker`
- For event pictures: `gfx/event_pictures/_eventpictures_gen`

All of these scripts work in a very similar fashion. Below is some basic documentation for each of them individually, but first here's some information that applies to all of them:

## Dependencies

### Python

As may be obvious, running any of these python scripts requires python to be installed on your PC. The easiest way to install it may be to simply click 'Get' and 'Install' in the [Windows Store](https://www.microsoft.com/store/productid/9NRWMJP3717K?ocid=pdpshare). Alternatively, you can manually download and install it from [here](https://www.python.org/downloads/).

### Python-Wand / Imagemagick

The scripts used for leader portraits, decisions and event-pictures do some image-editing which requires an additional python module, called python-wand.

To install it, do the following: 
- Download and install ImageMagick from [here](https://imagemagick.org/script/download.php#windows). This is required by python-wand to run on Windows.
- Install python-wand by typing `pip install wand` into a commandline.

## Using the scripts

Each script comes with a `readme.txt` file, which often just contains a single example command on how to run it.

All scripts output the contents of a respective `.gfx` file to the console. You can copy-paste this manually into the correct file. Or, alternatively, you can simply use a pipe-operator to pipe the outputs into the correct file

Example:
```
python.exe .\report_icons.py
```

Will simply output the contents of a gfx file that contains all the correct event icons. But

```
python.exe .\report_icons.py | Out-File ../../../interface/report_event_pictures.gfx -Encoding ASCII
```

Will write that output into `interfcae/report_event_pictures.gfx` instead. The `|` is the pipe-operator.