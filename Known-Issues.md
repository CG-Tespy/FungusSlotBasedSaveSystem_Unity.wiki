1. When the first command in a block is an Invoke Method command that invokes the SaveManager's AddSave command, the save it creates causes an error when loaded. 
2. When using the Invoke Method command to add a save through the SaveManager's AddSave command, only the first save attempt works. Later attempts fail to overwrite the previous ones, and so only the first save made can be loaded.


Workarounds
1. Have the command not be the first. Also have it under a Set Menu Dialog command.