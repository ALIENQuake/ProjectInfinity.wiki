
1. **File encoding:** preferred UTF8 no BOM, it can be ANSI
1. **File format:** INI as a first preference and HJSON/JSON5/JSON (JSON doesn't allow comments) for more advanced modders who understand benefits of such modern format.  
1. **Filename:** match tp2 name: MyMod.tp2 => 'MyMod'.ini/HJSON/JSON5/JSON.  
1. **File location:** the same folder as tp2 file location
1. **File content:** every Key=value pair is optional:    
```ini
[Mod]
# Full name of the mod, without version number
Name = Mod Example - Optional Features

# Author name or nick, don't use email address
Author = AL|EN

# Short description of the mod, main goals, features etc
Description = This mod is a guide how to use optional 'Project Infinity' features.

# Link to HomePage
HomePage = http://www.example.com

# Link to dedicated forum thread or forum itself
Forum = http://www.example.com/forums/categories/...

# Direct download link for the mod, preferred hosting site is github.com and if you use it, you can simply put a repository url
Download = https://github.com/YouAccountName/ModExample-OptionalFeatures

# Requirements for other hosting sites:
# - forum attachments won't work because the download links will be changed when you update mod package, don't use them
# - mod package should be downloaded using 'wget' commandline tool: wget.exe --no-check-certificate 'link'
# - it's possible to preform file size check using 'wget' commandline tool: wget.exe --no-check-certificate --spider 'link'
# - links do not expire after 30 or more days without download ( every popular hosting site like googledrive, speeedyshare, mediafire etc )
# - hosting site don't require user interaction or captcha ( every popular hosting site like googledrive require manual user interaction )
# - hosting site don't advertise any kind of adware/crapware etc
```
Example presentation for Tweaks Anthology:
![](https://i.imgur.com/59s11Fa.png)
