### BG1EE
1. Open this regex page: https://regexr.com/480d2
1. Paste content of this [file](https://raw.githubusercontent.com/BigWorldSetup/BigWorldSetup/master/App/Config/BG1EE/InstallOrder.ini) into "Text" field
1. Copy and save results from "Tools" window to BG1EE-temp1.txt
1. Next, open this regex page: https://regexr.com/480el
1. Paste previously generated content from BG1EE-temp1.txt into "Text" field
1. Copy and save results from "Tools" window to BG1EE-temp2.txt
1. Open ["Creating sorting order file from converted data using Excel"](https://github.com/ALIENQuake/ProjectInfinity/wiki/Creating-sorting-order-file-from-converted-data-using-Excel) page and follow instruction using data from BG1EE-temp2.txt file

### BG2EE
1. Open this [file](https://raw.githubusercontent.com/BigWorldSetup/BigWorldSetup/master/App/Config/BG2EE/InstallOrder.ini), copy content and remove everything before `ANN;-- install EET itself --`, save to BG2EE-temp0.txt
1. Open this regex page: https://regexr.com/480d2
1. Paste previously generated content from temp0.txt into "Text" field
1. Copy and save results from "Tools" window to BG2EE-temp1.txt
1. Next, open this regex page: https://regexr.com/480el
1. Paste previously generated content from temp1.txt into "Text" field
1. Copy and save results from "Tools" window to BG2EE-temp2.txt
1. Open ["Creating sorting order file from converted data using Excel"](https://github.com/ALIENQuake/ProjectInfinity/wiki/Creating-sorting-order-file-from-converted-data-using-Excel) page and follow instruction using data from BG2EE-temp2.txt file