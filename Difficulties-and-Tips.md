## Some Tips for Developers

1. **Github-Workflow**
First of all you have to create an issue to each change. This is split into a feature request or a bug request. While creating the issue we provide a template with further instructions. You have the possibility to tag the issue or to assign somebody to this issue. After creating the issue you have to link a branch to it. The default branches _"development"_ and _"master"_ are protected. This means that you are only able to commit code to a feature (or bug)- Branch. Use this naming-convention: feature/GH-{issue-nr.} or bugfix/GH-{issue-nr.}. <br><br>
After pushing your code to the specific branch and resolving your issue you will merge this branch to the development branch. Create a self-describing pull request. To merge the branch your PR will have to fulfill two requirements:
- Another person has to review your code
- Every test (CI) has to be green 

2. **Generated Squeak**
We explored automatically generating all messages which can be sent and received by TDLib via a C# project. Our progress can be seen [here](https://github.com/Mrnikbobjeff/TeleSqueakGenerator). Naming schemes still need to be adapted to comply with idiomatic squeak. We decided against including the code at that time as we had to setup initial concerns such as authorization. Now that this project gained some traction and more features future groups may decide there is worth in generating all classes.

3. **SAR File generation**
Sar files may be generated manually, but it is advisable to build on our automatic release. This is be used to automatically generate sar files on every sprint release. It requires all platform binaries to be stored into the TDLib folder inside the Resource folder of the squeak image.

4. **Multithreading**
In general you would use a separate thread which runs in the background and received new messages from TDLib. FFI only supports one thread, so we had to use the `processor yield` function to switch between normal program execution and stopping the execution for a not noticeable amount of time to fetch new messages.

In general, you should also use proper thread management tools like Semaphores and Mutexes. Occasionally, there can be hard-to-reproduce, hard-to-recognize and hard-to-fix bugs, that are most likely related to switching threads with bad timing. However, those bugs are infrequent, mostly due to the fact that there is no parallelism but only concurrency (i.e. only one thread can be active at a time).

## Performance issues and Developer Mode

If you have a lot of chats, opening telegram might take a while and slow down the developement process. To speed up the performance you can enable the `devMode` which currently disables profile pictures. The `devMode` variable can be found in the class `TCUTelegram`.

***
## Error Handling
### Some errors we encountered frequently
* `external module not found`: Your tdlib file might not be in the right place, look at `FFIClient>>moduleName` for the correct place. If it's there, it might not be downloaded completely or have the wrong name. Also try restarting Squeak. If none of that works try building the library yourself with info's from [here](https://tdlib.github.io/td/build.html) (programming language must be C).
* **errors with `ExternalLibraryFunction` or other FFI-Classes**: Your FFI-Version might not be supported. If you installed FFI by Squeak starting configuration or by the wrong command look in our [setup guide](https://github.com/hpi-swa-teaching/TelegramClient/wiki/Setup-Guide).
* **Segfault when reopening the image**: Try deleting the current tdlib file. Now the image should open with some error message. Abandon it. Now you can safely put the tdlib back at its place or download it again. Note: this might not work if the image automatically re-downloads the library on itself.
* **stuck on first authentication screen**: You might have another `TCUTelegram` instance alive in your image, try closing it before restarting.
* **phone number is not accepted**: You can only log in some finite amount of times with the same phone each day. Try using a different phone number or telegram's testing data center supported by `TCTTestCore`. Also consider taking a break ;)

### The last resort
> When everything else has failed you,  
and your friends can't reproduce, too,  
when images crash for no reason,  
you need to get rid of the treason,  
try running this last piece of magic,  
for Squeaks object clean-up is tragic.  
&nbsp;  
_**An ancient HPI proverb**_


```
TCCCore allSubInstances do: [:e | (e respondsTo: #terminate) ifTrue: [e terminate] ifFalse: [e freeClient. e becomeForward: nil]]. TCUTelegram allInstancesDo: [:t | t delete]
```

### A warning for developers
In commit [bc4b05395ea1db6c49034960a23c81a03cf2e266](https://github.com/hpi-swa-teaching/TelegramClient/commit/bc4b05395ea1db6c49034960a23c81a03cf2e266) we split the `-Tests` package into multiple smaller packages. This change will most likely result in hard to fix conflicts and you should proceed with caution (and maybe a second image) when checking out commits from before that commit. Same goes for switching from before-bc4b05395ea1db6c49034960a23c81a03cf2e266 to after-bc4b05395ea1db6c49034960a23c81a03cf2e266 commits.


***
## Mac Setup Guide (unofficial)

We aimed for providing a stable Version of TelegramClient in Squeak for Ubuntu, Windows and MacOS, but had lots of difficulties under MacOS and decided to not provide official support for Mac as we have limited resources available. However, part of our team did fully develop on Mac. We found the following workarounds:

- Absolute paths are needed for FFI and tdlib to be able to write files under MacOS. We didn't find the root cause of that, but now absolute paths are created and used by default.
- `external module not found` is the default under MacOS. To solve the issue, edit `/Contents/Info.plist` and set `SqueakPluginsBuiltInOrLocalOnly` to false. This allows Squeak to access the library
- When squeak quits unexpectedly, undo the change in the info.plist, open squeak, abandon the debugger and redo the plist change again. It might also be a good idea to write a script that does that for you

With these two tips, Telegram runs stable on our machines. However, do proceed with caution and on your own risk.