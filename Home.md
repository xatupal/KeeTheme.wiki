# Values
## Colors
KeeTheme supports the 3 main color formats
- **RGB** used like: `Item = (0,0,255)`. Equivalent to the color blue.
- **HEX** used like: `Item = #00FF00`. Equivalent to the color green.
- **Shortened Hex** used like `Item = #F00`. Equivalent to the color red.
if left blank like `BackColor = ` the color will default to transparent.
## Enums
 The following items will ***only*** work if left empty of supplied with one of thier subsequent enums.
 
#### \<BorderStyle>:
 * `BorderStyle =` Uses the default value which is either it's parent's value or the `Fixed3D` value.
 * `BorderStyle = None` Displays no border
 * `BorderStyle = FixedSingle` Displays a thin line on the border
 * `BorderStyle = Fixed3D` Displays a thicker line on the border
#### \<FlatStyle>:
**Unknown at the moment, perhaps the Dev would fill this out**
 * `FlatStyle =` 
 * `FlatStyle = Flat`
 * `FlatStyle = Popup`
 * `FlatStyle = Standard`
 * `FlatStyle = System`
#### \<BackgroundImageAlignment>: 
 * `BackgroundImageAlignment = ` Uses the default value `TopLeft`
 * `BackgroundImageAlignment = TopLeft` Aligns the image so it positioned in the **Top Left** corner of the area it's in.
 * `BackgroundImageAlignment = TopCenter` Aligns the image so it positioned in the **Middle** of the **Top** area it's in.
 * `BackgroundImageAlignment = TopRight` Aligns the image so it positioned in the **Top Right** corner of the area it's in.
 * `BackgroundImageAlignment = MiddleLeft` Aligns the image so it positioned in the **Middle** of the **Left** area it's in.
 * `BackgroundImageAlignment = MiddleCenter` Aligns the image so it positioned in the **Middle** area it's in.
 * `BackgroundImageAlignment = MiddleRight` Aligns the image so it positioned in the **Middle** of the **Right** area it's in.
 * `BackgroundImageAlignment = BottomLeft` Aligns the image so it positioned in the **Bottom Left** corner of the area it's in.
 * `BackgroundImageAlignment = BottomCenter` Aligns the image so it positioned in the **Middle** of the **Bottom** area it's in.
 * `BackgroundImageAlignment = BottomRight` Aligns the image so it positioned in the **Bottom Right** corner of the area it's in.


## Special Cases
 * `BackgroundImage: <filename>`  \<filename> is replaced by the path to your image.<br>
 *Example:* If you had an image named `Icon.png` located inside your `/KeePass Password Safe/plugins/` folder, you'd use `BackgroundImage: Icon.png`
 * `Name = <string>` \<string> is replaced with a row of characters on the same line.<br>
 *Example:* If you would like to name your theme `My Super Awesome Theme` you would use `Name = My Super Awesome Theme`
 
# Variables
KeeTheme allows the use variables to store colors in the `[Palette]` section. Any items stored here can be used as a value anywhere else. <br>
Example:* If you would like to re-use the same color as your background, you can do the following:
```
[Palette]
SomeVariableName = (0,200,10)
MyNameHere = #FF00FF


[Control]
BackColor = MyNameHere
ForeColor = SomeVariableName
```

# Usage
Now lets go into the details of each item one at a time.<br>
**Note:** *Any images displayed here will be taken of KeyPass un-themed* with only the property it describes changed. 

### [KeeTheme]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>Name = &lt;string></td>
        <td>This names your theme so when you click `Tools` in the top the name of your theme is displayed in the list</td>
        <td><img src="images\ThemeName.png" width="200"></td>
    </tr>
</table>

### [Palette]
Your variables go here. None are required for the plugin to work properly.

### [Other]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>ControlNormalColor = &lt;color></td>
        <td>The default color of the groups list. <em>When unlocked</em></td>
        <td><img src="images\Other_ControlNormalColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ControlDisabledColor = &lt;color></td>
        <td>The default color of the groups list.<em>When locked</em></td>
        <td><img src="images\Other_ControlDisabledColor.png" width="200"></td>
    </tr>
</table>

### [Control]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>The default color of the majority of backgrounds.</td>
        <td><img src="images\BackColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>The default color of the majority of text.</td>
        <td><img src="images\ForeColor.png" width="200"></td>
    </tr>
</table>

### [Form]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>The default color of the majority of backgrounds thats included in a form.</td>
        <td><img src="images\BackColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>The default color of the majority of text thats included in a form.</td>
        <td><img src="images\ForeColor.png" width="200"></td>
    </tr>
</table>

### [Button]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>BorderColor = &lt;color></td>
        <td>The border color of buttons if their <em>FlatStyle</em> is set to <em>Flat</em>. Otherwise Un-Used</td>
        <td><img src="images\FlatButtons.png" width="200"></td>
    </tr>
    <tr>
        <td>FlatStyle = &lt;FlatStyle></td>
        <td>The style of buttons. <strong>Note:</strong> Styles may appear different depending on your OS.</td>
        <td><img src="images\ButtonStyles.png" width="200"></td>
    </tr>
</table>

### [TreeView]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>The background color of the TreeView that lists all your groups.</td>
        <td><img src="images\TreeView_BackColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>The text color of the TreeView that lists all your groups.</td>
        <td><img src="images\TreeView_ForeColor.png" width="200"></td>
    </tr>
    <tr>
        <td>SelectionColor = &lt;color></td>
        <td>The text color of the selected group in your TreeView.</td>
        <td><img src="images\TreeView_SelectionColor.png" width="200"></td>
    </tr>
    <tr>
        <td>BorderColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>BorderStyle = &lt&lt;BorderStyle></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
</table>

### [RichTextBox]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt&lt&lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ForeColor = &lt&lt&lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>SelectionColor = &lt;color></td>
        <td>The text color of the RichTextBox and the Notes form in the Edit Entry</td>
        <td><img src="images\RichTextBox_SelectionColor.png" width="200"></td>
    </tr>
    <tr>
        <td>BorderStyle = &lt&lt;BorderStyle></td>
        <td>The style of the border in the RichTextBox</td>
        <td><img src="images\RichTextBox_BorderStyle.png"  width="200"></td>
    </tr>
</table>

### [LinkLabel]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>UnUsed</td>
        <td></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>LinkColor = &lt;color></td>
        <td>The default color of the majority of any link thats built into KeePass.</td>
        <td><img src="images\LinkLabel_LinkColor.png" width="200"></td>
    </tr>
</table>

### [ListView]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>The background color of the list of your entrees.<br><br><strong>NOTE:</strong>If you don't set both <em>OddRowColor</em> and <em>EvenRowColor</em> to a color, but you do set <em>BackColor</em>; KeeTheme defaults both to black (visible in image)</td>
        <td><img src="images\ListView_BackColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>BorderStyle = &lt;BorderStyle></td>
        <td>The style of the border of the box surrounding the List of your entrees.</td>
        <td><img src="images\ListView_BorderStyle.png" width="200"></td>
    </tr>
    <tr>
        <td>OddRowColor = &lt;color></td>
        <td>The background color of every <strong>odd</strong> row.<br><br><strong>NOTE:</strong> The row counting algorithm starts at 0 so the first row counts as <em>even</em>.</td>
        <td><img src="images\ListView_OddRowColor.png" width="200"></td>
    </tr>
    <tr>
        <td>EvenRowColor = &lt;color></td>
        <td>The background color of every <strong>even</strong> row.<br><br><strong>NOTE:</strong> The row counting algorithm starts at 0 so the first row counts as <em>even</em>.</td>
        <td><img src="images\ListView_EvenRowColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ColumnBorderColor = &lt;color></td>
        <td>The color of the line dividing each column.</td>
        <td><img src="images\ListView_HeaderColumnColor.png" width="200"></td>
    </tr>
    <tr>
        <td>HeaderBackColor = &lt;color></td>
        <td>The background color of the headers of each column.</td>
        <td><img src="images\ListView_HeaderBackColor.png" width="200"></td>
    </tr>
    <tr>
        <td>HeaderForeColor = &lt;color></td>
        <td>The text color of the headers of each column.</td>
        <td><img src="images\ListView_HeaderForeColor.png" width="200"></td>
    </tr>
    <tr>
        <td>HeaderColumnBorderColor = &lt;color></td>
        <td>The border color of the headers of each column.</td>
        <td><img src="images\ListView_HeaderColumnBorderColor.png" width="200"></td>
    </tr>
    <tr>
        <td>BackgroundImageAlignment = &lt;BackgroundImageAlignment></td>
        <td>Determines where the image(if supplied) is aligned to.</td>
        <td><img src="images\ListView_BackgroundImageAlignment.png" width="200"></td>
    </tr>
    <tr>
        <td>BackgroundImage = &lt;BackgroundImage></td>
        <td>Places a image behind all the your entrees.</td>
        <td><img src="images\ListView_BackgroundImage.png" width="200"></td>
    </tr>
    <tr>
        <td>GroupForeColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>GroupBackColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>GroupHighlightColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
</table>

### [SecureTextBox]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>The background color of the <em>Repeat</em> password form.(<em>when passwords match</em>)</td>
        <td><img src="images\SecureTextBox_BackColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
</table>

### [MenuItem]
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>BackColor = &lt;color></td>
        <td>The background color of the Toolbars and the Footer.</td>
        <td><img src="images\MenuItem_BackColor.png" width="200"></td>
    </tr>
    <tr>
        <td>ForeColor = &lt;color></td>
        <td>The text color of the Toolbars and the Footer.</td>
        <td><img src="images\MenuItem_ForeColor.png" width="200"></td>
    </tr>
    <tr>
        <td>HighlightColor = &lt;color></td>
        <td>The background color of the highlighted toolbar.</td>
        <td><img src="images\MenuItem_HighlightColor.png" width="200"></td>
    </tr>
</table>

### ToolStrip
<table>
    <thead>
        <th>Usage</th>
        <th>Description</th>
        <th>Image (if supplied)</th>
    </thead>
    <tr>
        <td>ButtonSelectedHighlight = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ButtonSelectedHighlightBorder = &lt;color></td>
        <td>The border color of the Search bar when you hover over it.</td>
        <td><img src="images\ToolStrip_ButtonSelectedHighlightBorder.png" width="200"></td>
    </tr>
    <tr>
        <td>ButtonPressedHighlight = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ButtonPressedHighlightBorder = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ButtonCheckedHighlight = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ButtonCheckedHighlightBorder = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ButtonPressedBorder = &lt;color></td>
        <td>The border color of a ToolBar's button when you press it.</td>
        <td><img src="images\ToolStrip_ButtonPressedBorder.png" width="200"></td>
    </tr>
    <tr>
        <td>ButtonSelectedBorder = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ButtonCheckedGradientBegin = &lt;color><br>
            ButtonCheckedGradientMiddle = &lt;color><br>
            ButtonCheckedGradientEnd = = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ButtonSelectedGradientBegin = &lt;color><br>
            ButtonSelectedGradientMiddle = &lt;color><br>
            ButtonSelectedGradientEnd = &lt;color></td>
        <td>Colors a toolbar's button using a gradient between the 3 colors, when your cursor hovers over one.<br><br><strong>NOTE:</strong> The item <em>ButtonSelectedGradientMiddle</em> is Un-Used at the moment.</td>
        <td><img src="images\ToolStrip_ButtonSelectedGradient.png" width="200"></td>
    </tr>
    <tr>
        <td>ButtonPressedGradientBegin = &lt;color><br>
            ButtonPressedGradientMiddle = &lt;color><br>
            ButtonPressedGradientEnd = &lt;color></td>
        <td>Colors a toolbar's button using a gradient between the 3 colors, when your cursor presses one.<br><br><strong>NOTE:</strong> The item <em>ButtonPressedGradientMiddle</em> is Un-Used at the moment.</td>
        <td><img src="images\ToolStrip_ButtonPressedGradient.png" width="200"></td>
    </tr>
    <tr>
        <td>CheckBackground</td>
        <td>The background color for any check boxes in the toolbar and their options.</td>
        <td><img src="images\ToolStrip_CheckBackground.png" width="200"></td>
    </tr>
    <tr>
        <td>CheckSelectedBackground</td>
        <td>The background color for any check boxes in the toolbar and their options.</td>
        <td><img src="images\ToolStrip_CheckSelectedBackground.png" width="200"></td>
    </tr>
    <tr>
        <td>CheckPressedBackground</td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>GripDark</td>
        <td>The color of the line of dots on the left of the toolbar.</td>
        <td><img src="images\ToolStrip_GripDark.png" width="200"></td>
    </tr>
    <tr>
        <td>ImageMarginGradientBegin = &lt;color><br>
        ImageMarginGradientMiddle = &lt;color><br>
        ImageMarginGradientEnd = &lt;color></td>
        <td>Colors the spacing when inside a options list of a button.</td>
        <td><img src="images\ToolStrip_ImageMarginGradient.png" width="200"></td>
    </tr>
    <tr>
        <td>ImageMarginRevealedGradientBegin = &lt;color><br>
        ImageMarginRevealedGradientMiddle = &lt;color><br>
        ImageMarginRevealedGradientEnd = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>MenuStripGradientBegin = &lt;color><br>
        MenuStripGradientEnd = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>MenuItemSelected = &lt;color></td>
        <td>The color of an item in a option list while your cursor hovers over it.</td>
        <td><img src="images\ToolStrip_MenuItemSelected.png" width="200"></td>
    </tr>
    <tr>
        <td>MenuItemBorder = &lt;color></td>
        <td>The border color of an item in a option list when hovered.</td>
        <td><img src="images\ToolStrip_MenuItemBorder.png" width="200"></td>
    </tr>
    <tr>
        <td>MenuBorder = &lt;color></td>
        <td>The border color of the option's list</td>
        <td><img src="images\ToolStrip_MenuBorder.png" width="200"></td>
    </tr>
    <tr>
        <td>MenuItemSelectedGradientBegin = &lt;color><br>
        MenuItemSelectedGradientEnd = &lt;color></td>
        <td>A gradient background color of an option button when hovered.</td>
        <td><img src="images\ToolStrip_MenuItemSelectedGradient.png" width="200"></td>
    </tr>
    <tr>
        <td>MenuItemPressedGradientBegin = &lt;color><br>
        MenuItemPressedGradientMiddle = &lt;color><br>
        MenuItemPressedGradientEnd = &lt;color></td>
        <td>A gradient background color of an option button when clicked.<br><br><strong>NOTE:</strong> The item <em>MenuItemPressedGradientMiddle</em> is Un-Used at the moment.</td>
        <td><img src="images\ToolStrip_MenuItemPressedGradient.png" width="200"></td>
    </tr>
    <tr>
        <td>RaftingContainerGradientBegin = &lt;color><br>
        RaftingContainerGradientEnd = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>SeparatorDark = &lt;color><br>
        SeparatorLight = &lt;color></td>
        <td>The line colors of the separators in the toolbar.</td>
        <td><img src="images\ToolStrip_Separator.png" width="200"></td>
    </tr>
    <tr>
        <td>SeparatorDark = &lt;color><br>
        SeparatorLight = &lt;color></td>
        <td>Un-Used.</td>
        <td></td>
    </tr>
    <tr>
        <td>ToolStripBorder = &lt;color></td>
        <td>The border color of the toolbar.</td>
        <td><img src="images\ToolStrip_Border.png" width="200"></td>
    </tr>
    <tr>
        <td>ToolStripDropDownBackground = &lt;color></td>
        <td>The border color of the dropdown menu of a toolbar's option.</td>
        <td><img src="images\ToolStrip_DropDownBackground.png" width="200"></td>
    </tr>
    <tr>
        <td>ToolStripGradientBegin = &lt;color><br>
        ToolStripGradientMiddle = &lt;color><br>
        ToolStripGradientEnd = &lt;color></td>
        <td>A gradient of colors to make the background color of the toolbar.</td>
        <td><img src="images\ToolStrip_Gradient.png" width="200"></td>
    </tr>
    <tr>
        <td>ToolStripContentPanelGradientBegin = &lt;color><br>
        ToolStripContentPanelGradientEnd = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>ToolStripPanelGradientBegin = &lt;color><br>
        ToolStripPanelGradientEnd = &lt;color></td>
        <td>Un-Used</td>
        <td></td>
    </tr>
    <tr>
        <td>OverflowButtonGradientBegin = &lt;color><br>
        OverflowButtonGradientMiddle = &lt;color><br>
        OverflowButtonGradientEnd = &lt;color></td>
        <td>A gradient of colors to make the background color of the overflow button.</td>
        <td><img src="images\ToolStrip_OverflowButtonGradient.png" width="200"></td>
    </tr>
</table>

# Contributors
[Frustrated-Programmer](https://github.com/Frustrated-Programmer)
