## Installationsanleitung - Squeak Telegram Client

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

Vor dem ersten Ausführen im Workspace `Debug open.` ausführen

### Telegram Client starten

Im Workspace `Telegram debugNew.` ausführen.