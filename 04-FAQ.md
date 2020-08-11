### OSError: application not found: ....path\GoB_Import.zsc
![Screen Shot 08-11-20 at 01 47 PM](https://user-images.githubusercontent.com/1472884/89910100-1ccc3380-dbf0-11ea-87cf-312993d771bb.PNG)
* default program for opening .zsc is not set to zbrush
* set default open with
* fix it in the registry: HKEY_CLASSES_ROOT\zbrush.script.1\shell\Open\command
