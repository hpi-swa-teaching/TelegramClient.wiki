### FFI in squeak installieren

Anleitung unter: http://wiki.squeak.org/squeak/2426

### TDLib Library neu kompilieren/ laden

Anleitung unter: https://github.com/tdlib/td

### TDLib Library hinzufügen

#### Windows (64 Bit):
`tdjson.dll` in den Ordner `…\Contents\Win64\` legen.

#### Linux (Ubuntu):
`libtdjson.so` in den Ordner `…\Contents\Linux\lib\squeak\<versionsnummer>\` legen.

#### Mac:
`libtdjson.dylib` in den selben Ordner wie das Squeak Image legen.

### Debugger ausführen

`Debug open.` vor erstem Start ausführen.

### Telegram Client starten

`Telegram create.` startet Telegram mit UI über FFI.

`Telegram createPythonVersion.` startet Telegram mit Python Server.

`Telegram createTelegram:` startet Telegram ohne UI. Man kann aussuchen welches Backend man verwenden will. 

`Debug create.` cleart das Transcript und Debug Fenster und ruft Create auf.