# Default style

By default, any textbox will get the new theme, using the `AccentColor` when focused.  
<img width="253" alt="image" src="https://github.com/sebbouez/Coho.UI/assets/39953434/ad8b594e-af78-4198-b016-b0487ff0cec7">


# Extended controls

## FolderPickerTextbox
The `FolderPickerTextbox` is a textbox that contains a button that allows the user to open the native folder picker dialog to select a folder.  
<img width="191" alt="image" src="https://github.com/sebbouez/Coho.UI/assets/39953434/9b579ac0-f57f-4874-8f12-28fa5f5de44f">


### Properties
* `string` **Text** : The value of the textbox.

### Events
* `EventHandler<string>` **SelectionChanged** : This event fires when the users selects a path in the folder picker dialog. The string argument is the selected path.

### Examples

``` xaml
<textboxes:FolderPickerTextbox x:Name="TbDefaultFolder" Width="240" />
```