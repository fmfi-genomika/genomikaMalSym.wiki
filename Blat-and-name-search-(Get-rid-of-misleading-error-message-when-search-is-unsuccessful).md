## Where is the warning dialog code located?

The warning dialog code is injected as javascript code inside `htmlWarnBoxSetup` function of `/kentsrc/kent/src/lib/htmshell.c` file. However there is exact the same (or with very minor changes) code
in `/kentsrc/kent/src/hg/js/utils.js` file which seems to be unused.

The `htmshell.c` currently handles all unexpected errors and displays the dialog with additional text if it catch some errors. The text is often not very descriptive, therefore is not suitable for user.

## Changes
### Go back button
The OK button currently just hides the error dialog and the screen remains empty.
Below changes will redirect user to the previous screen when he clicks that button or to the title screen
of the genome browser (http://genomika.compbio.fmph.uniba.sk/), if no previous screen is available or the previous screen is from different domain.

Change `htmlWarnBoxSetup` function of the `htmshell.c` file from the line that defines the `hideWarnBox` function. Below are lines to change.
```
dyStringPrintf(dy,"function hideWarnBox() {"
            ...
            "warnList.innerHTML='';"
            "var url = location.protocol + '//' + location.hostname;"
            "if(document.referrer.match(url)) {history.back();} else {location.assign(url);}"
          "}\n");
```
### Default error message
Default error message can be used for unexpected errors to do not show possible bug details to user, which might be also misleading. The previous error message can be instead logged to browser console.

Edit `htmlVaWarn` function of the `htmshell.c` file.
Remove `<ul>` and `<li>` from the dialog. Use `<p>` instead. Look for the snippet below and change it to:
```
dyStringPrintf(dy,
    "showWarnBox();"
    "var warnList=document.getElementById('warnList');"
    "warnList.innerHTML += '%s';\n", jsEncodedMessage);
```

Edit `htmlWarnBoxSetup` function. Center the text and change it to _Go back_. Look for `showWarnBox` inside that function. Below are the lines to change.
```
fprintf(f,"<center>"
            ...
            "<p style='text-align: center;' id='warnList'></p>"
            ...
);
dyStringPrintf(dy,"function showWarnBox() {"
            "document.getElementById('warnOK').innerHTML='Go back';"
            ....
          "}\n");

```

Set default warning page while still not touching the previous code and
log previous error to console. Look for `htmlWarnEncode` function.
```
char *tmpWarning = "Something went wrong!";
char *fullWarning = javascriptEncode(htmlWarnEncode(warning));
char *warningBR = htmlWarnEncode(tmpWarning);

....

dyStringPrintf(dy,
    "showWarnBox();"
    "var warnList=document.getElementById('warnList');"
    "console.error('%s');"
    "warnList.innerHTML += '%s';\n", fullWarning, jsEncodedMessage);

```
### Compile changes
Change directory to `/kentsrc/kent/src/` and run `make alpha`.

Then change directory to `/kentsrc/kent/src/hg` and run `make alpha`.

## Possible improvements
* Detect dead code in `utils.js` and get rid of it.
* Get rid of creating .js functions in .c files, move to utils.js or other .js file.
