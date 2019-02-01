Sorting Order feature:  
First of all, it's not 'install order' in the sense of 'weidu.log'. This feature will only sort all mods and components which was already selected by user. It doesn't add any mods/components to installation sequence. I suggest to use Excel-like application in order to create sorting order file.

Example user case:  
Suppose that you selected two mods: Sir Ajantis NPC for BGII and Ascension, "Project Infinity" will generate a list of 'ModID:ComponentNumber:Description' for you:
```
ajantisbg2:0:Sir Ajantis NPC for BGII
ajantisbg2:1:Install the unique BG(II):EE BAM for Ajantis' Family Shield
Ascension:0:Ascension
Ascension:1:Tougher Abazigal
Ascension:2:Tougher Demogorgon ( Original Bioware Design )
Ascension:3:Tougher Gromnir
Ascension:4:Tougher Illasera
Ascension:5:Tougher Yaga-Shura
Ascension:101:Ascension Portraits - Bodhi
Ascension:102:Ascension Portraits - Balthazar by Cuv ( Alternate Design 
```
previously, you would have to manually copy/paste/move all Ascension components before Ajantis NPC line because of the common knowledge that Ascension needs to be installed before Sir Ajantis NPC for BGII mod.  

In order to avoid such manual work, you can create an "SortingOrder.ini" file which contain tp2 names of the mods:
```
Ascension *
ajantisbg2 *
```
and if you apply such install order file using "Apply-SortingOrder" button after you selected all mods (or simply paste previously generated list), then the lines will be sorted and outcome will be like:
```
Ascension:0:Ascension
Ascension:1:Tougher Abazigal
Ascension:2:Tougher Demogorgon ( Original Bioware Design )
Ascension:3:Tougher Gromnir
Ascension:4:Tougher Illasera
Ascension:5:Tougher Yaga-Shura
Ascension:101:Ascension Portraits - Bodhi
Ascension:102:Ascension Portraits - Balthazar by Cuv ( Alternate Design )
ajantisbg2:0:Sir Ajantis NPC for BGII
ajantisbg2:1:Install the unique BG(II):EE BAM for Ajantis' Family Shield
```
The * character means "all selected component of the mod" but this feature will never add or remove mods which you didn't selected previously. Additionally, all component from mods which aren't defined inside "sorting order file" will be placed at the end of the "install sequence" for manual adjust.  
  
You can even exclude single components and put them into other rows.  

Example:
```
Ascension *
ajantisbg2 *
Ascension 101 102
```
After sorting outcome will be like:
```
Ascension:0:Ascension
Ascension:1:Tougher Abazigal
Ascension:2:Tougher Demogorgon ( Original Bioware Design )
Ascension:3:Tougher Gromnir
Ascension:4:Tougher Illasera
Ascension:5:Tougher Yaga-Shura
ajantisbg2:0:Sir Ajantis NPC for BGII
ajantisbg2:1:Install the unique BG(II):EE BAM for Ajantis' Family Shield
Ascension:101:Ascension Portraits - Bodhi
Ascension:102:Ascension Portraits - Balthazar by Cuv ( Alternate Design )
```
so you can quickly uninstall components with portraits, without need to reinstall every other mod.