Welcome to the SpleeterGUI wiki!

***

## Installation
1. Download the compiled binary folder from GitHub releases and place it wherever you want.
2. Download and install [SpleeterCore](https://github.com/thooore/SpleeterCore)
3. Start SpleeterGUI
4. In SpleeterGUI select ***Advanced > Set SpleeterGUI path*** and select the path to where you unzipped SpleeterCore (The `root_folder.txt` of SpleeterCore should be in that folder)
5. Restart SpleeterGUI

You should do this even if you ran the original branch of [SpleeterGUI](https://github.com/boy1dr/SpleeterGui/), since you won't have the binaries needed for generating stems. It also makes sure you have an up-to-date version of Spleeter, since Deezer changed how the inputs are sent in version 2.1.0.

***

## Help & FAQ

Check out [this project's help page](https://github.com/thooore/SpleeterGUI/wiki/Spleeter-GUI---Help) or the [original developer's help page](https://makenweb.com/spleeter_help.php) for more info. 

***

### Changes from the original SpleeterGUI project

* **Write input name to output files** - Adds the original file's name to the output files to help organize things.

* **Output codec** - Allows you to export different types of files from the program. `wav`-files are usually good if you want to use them in other software.


### NI Stem builder

* **Generate NI Stem** - Creates a normal 4-stem file that can be used in Native Instruments Traktor.

* **Generate NI Container from two stems** - Ignores two stems and creates a 2-stem file that can be used in Native Instruments Traktor. Should be a little bit faster than creating a 4-stem file.

* **Remove Working Files** - Removes the intermediary `m4a` files that are created in the while making a stem file. The intermediary files are regular audio files that can be loaded into other software, but removing them should help keep your Traktor Collection a bit more clean.