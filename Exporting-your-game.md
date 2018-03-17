# Exporting your game into one file
If you want to export your game in one file so you can put it on pastebin for others to download, you can use the export feature the engine comes with:
Run `engine <pathToGameFile> [pathToOutput]`
If you don't specify the pathToOutput, it will export it to pathToGameFile.pin.
### Warning: this only works if your game is only one file and if your first line is `os.loadAPI("engine")`!