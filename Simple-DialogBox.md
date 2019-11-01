A simple dialog box is a window without an icon in the header and message.    
Default window title is empty. How to change it, you can read [here](https://github.com/vertigra/ExtendedDialogBox/wiki/Editing-dialog-box-title)

In the simple case, it is enough

```C#
new DialogBox("Test simple dialog box").OkButton();
```

This code will display a simple dialog box with an OK button and "Test simple dialog box".