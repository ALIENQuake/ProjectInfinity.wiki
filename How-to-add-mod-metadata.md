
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

# # Web address of HomePage
HomePage = http://www.example.com

#  Web address of dedicated forum or forum thread 
Forum = http://www.example.com/forums/categories/...

# if you use Github.com (preferred hosting site), please use simple github.com/AccountOrOrgName/RepositoryName.   
If you use other hosting sites, please check requirements and put direct download link.
Download = https://github.com/AccountOrOrgName/ModExample-OptionalFeatures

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
