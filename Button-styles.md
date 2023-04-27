Here are the available button styles and how to use them.
# Standard Xaml styles

## Primary button
Resource name: `PrimaryButton`  
It uses the `AccentColor` brush as normal background. Text is written using a semibold weight. It should be used to indicate the primary/default choice for the user in a dialog.

![image](https://user-images.githubusercontent.com/39953434/234863324-4e8432ae-9e94-411f-8fc1-85106b1668b4.png)

```xaml
<Button Style="{DynamicResource PrimaryButton}" Click="Button_Click">
Primary button
</Button>
```

## Normal button
Resource name: `NormalButton`  
It uses neutral colors of the current theme. Text is using a normal weight. It should be used for normal buttons, where you don't really need to catch the attention of the user.

![image](https://user-images.githubusercontent.com/39953434/234863212-b021fd33-0acb-47b3-929f-795feeea261d.png)

```xaml
<Button Style="{DynamicResource NormalButton}" Click="Button_Click">
Normal button
</Button>
```

# Extended controls

## MasterAccentSplitButton
The `MasterAccentSplitButton` is a button that it usually used to start an activity in the application. For example, in Microsoft Office, you can find them in the Backstage view, to create new documents.
It's a split button that uses the `AccentColor` brush as background. The text uses a semibold weight. It supports an icon (brush resource).

![image](https://user-images.githubusercontent.com/39953434/234863128-847233f2-b663-4429-99b7-8799f6b0f87c.png)


### Properties
* `string` Text: The text to display in the button.  
* `brush` Icon: The icon to display in the button.  
* `object` DropDownContent: The content of the dropdown menu.  

### Methods
None.

### Events
* `RoutedEventHandler` Click: Occurs when the user clicks the left part of the button.  

```xaml
<buttons:MasterAccentSplitButton Text="Create new" Icon="{DynamicResource IconMagic}" Click="MasterAccentSplitButton_Click">
   <buttons:MasterAccentSplitButton.DropDownContent>
      <StackPanel>
         <MenuItem Header="ddd" />
         <MenuItem Header="ddd" />
      </StackPanel>
   </buttons:MasterAccentSplitButton.DropDownContent>
</buttons:MasterAccentSplitButton>
```