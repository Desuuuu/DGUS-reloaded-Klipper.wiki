In order for the print status to work, you will need to add this command to your start G-code:
```
DGUS_PRINT_START
```
And this command to your end G-code:
```
DGUS_PRINT_END
```

For OctoPrint users, your `GCODE Scripts` configuration should look something like this:

![OctoPrint scripts](images/octoprint_scripts.png)