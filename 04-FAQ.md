## OSError: application not found: ....path\GoB_Import.zsc
![Screen Shot 08-11-20 at 01 47 PM](https://user-images.githubusercontent.com/1472884/89910100-1ccc3380-dbf0-11ea-87cf-312993d771bb.PNG)

This error happens because there is no or a wrong default program configured to open .zsc files. Change the default program for .zsc files to run with ZBrush to fix this issue.

### Context menu
1. open the context menu by right clicking on a .zsc file
2. choose "open with". Make sure to use "Chose another app" to set it as default.
![image](https://user-images.githubusercontent.com/1472884/89911901-41c1a600-dbf2-11ea-823a-12b9c718d6b7.png)
![image](https://user-images.githubusercontent.com/1472884/89912277-aa108780-dbf2-11ea-972f-bb780318ba82.png)


### windows settings for default apps by file extension
![image](https://user-images.githubusercontent.com/1472884/89910867-083c6b00-dbf1-11ea-9bfb-418bfbf2d53f.png)
![image](https://user-images.githubusercontent.com/1472884/89911087-518cba80-dbf1-11ea-904b-a8fc4f6d5bd3.png)


### Registry entry for .zsc default program
`HKEY_CLASSES_ROOT\zbrush.script.1\shell\Open\command`


***

## other errors