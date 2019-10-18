How to add metadata for mod:  
1. Inside the same folder where you .tp2 file is located, create a file called: TheNameOfYouTp2File.ini, use "UTF8 without BOM" encoding.
1. Copy and paste everything below then edit accordingly.

```ini
# Filename must be the same as tp2 basename, placed at the same folder where
# .tp2 file is located, use "UTF8 without BOM" encoding, everything is optional

# ini section header is required to avoid false detection
[Metadata]

# Full name of the mod, without version number
Name = Mod Example - Optional Features

# Author name or nick, don't use email address
Author = AL|EN

# Short description of the mod, main goals, features etc
Description = This mod is a guide how to use optional 'Project Infinity' features.

# Web address of mod readme file (filename is case-sensitive!)
Readme = https://example.com/ModName-Readme.html, https://example.com/ModName-Readme-%LANGUAGE%.html

#  Web address of mod dedicated forum or forum thread 
Forum = https://www.example.com/forums/categories/forum thread

# Web address of mod personal Homepage, no need to duplicate with mod dedicated forum
# Homepage = https://www.example.com

# if you use Github.com, simply use https://github.com/AccountOrOrgName/RepositoryName
# read more about Delta Updates https://github.com/ALIENQuake/ProjectInfinity/wiki/Delta-Updates-for-mods-hosted-at-Github
Download = https://github.com/AccountOrOrgName/ModExample-OptionalFeatures

```
Example presentation for Tweaks Anthology:
![](https://i.imgur.com/59s11Fa.png)

Real mod examples:  
https://github.com/InfinityMods/LongerRoadEE/blob/master/LongerRoadEE/LongerRoadEE.ini