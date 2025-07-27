This page gives an introduction on how to use qdia.

# Features
* Use model mimics Cadence Virtuoso and xcircuit
    - right-button draw zooms in 
    - middle click finishes command
    - right click cancels command
    - strict use of grid, all points must lie on a grid
    - elements support default grid for main connections
* export to SVG
* copy and paste into external programs (png)
* offers most-used elements for circuit diagrams

# GUI
![GUI](./images/GUI.png)
The left panel offers drawing of basic shapes or the addition of elements.

# Drawing
QDia allows drawing of basic shapes and lines.

## Drawing lines
![Toolbar Lines](images/Toolbar_Line.png)

Line/Spline drawing is started by pressing on the line icon in the toolbar.
The drop-down list allows selection of the line-type, i.e. line/spline and where arrowheads are added.

Lines are multi-point lines. Left click sets the current point and adds an new point.
"BackSpace" removes the last point.
Middle click/left double click finishes the current line, right-click cancels it.
In both cases the line command remains active. Another right click then terminates the command.

Splines are only two point splines. After setting the second point, the spline handlers is selected and curvature of the spline can be changed. Left click switches to the next handler. Are spline is finished with middle click (or right click to cancel)

![Spline](images/Spline.png)

## Drawing shapes
![Basic Shapes](images/Draw_Shapes.png)

The left panel, subsection "basic shapes" offers a range of shapes to draw.
All of them start with with click and finish with a second click to set position and width/height.

For arc, it always places a 3/4 arc. The angles can be changed via selecting and dragging its handlers.

All drawn shapes allow double clicking, which inserts a text at the center of the shape. 
The text can be moved around and it will always move alongside the shape if the shape is moved.


## Menu Create
![Menu Create](./images/Menu_Create.png)

The menu "Create" offers adding of often used elements, like dot,rect, line or text.
These elements are also bound to shortcuts.

| Function | Shortcut |
| --- | --- |
| Create dot | "." |
| Create Line | "w" |
| Create Rect | "b" |
| Create Text | "t" |

# Adding elements
![Insert Elements](images/Insert_Element.png)

All other sections allow to insert elements.
Elements can be placed, flipping/rotating is possible directly by pressing F/shift-F or R/shift-R.
Middle click places the current element and ends the current command, right-click cancels the current command.
Left click continues the current command, so multiple copies of the same element may be placed.

# Creating text
![Toolbar Create Text](images/Toolbar_CreateText.png)

Creating text is started by using Toolbar or the shortcut "t".

On click, the text editor is started. Now text can be put in.
To end text editing, a click outside the text field is necessary.

Alignment and font can be selected in the toolbar, see section [text editing](#editing-text).

# Editing
Elements can be moved around via drag and drop.

Selected elements show handlers which in turn can be draged to change size. The currently dragable handler changes color from turquoise to red when active. 

![Draging a handler](images/Edit_Hover.png)

## Toolbar
## Menu Item
The menu "Item" offers editing of selected elements.

![Menu Item](./images/Menu_Item.png)

| Menu entry | Shortcut | Description |
| --- | --- | --- |
| Delete Item | Del | delete selected items |
| Copy | C | copy selected items. New items can be moved by mouse and placed via left-click |
| Duplicate | CTRL+D | copy selected items and place new items slightly offset |
| Move | M | selected items can be moved by mouse and placed via left-click |
| Bring to Front | CTRL+F | Bring element to front |
| Bring to Back | CTRL+T | Bring element to back |
| Bring up | CTRL+U | Bring element one up |
| Bring down | CTRL+Shift+U | Bring element one down |
| rotate right | R | Rotate selection right |
| rotate left | Shift+R | Rotate selection left |
| Flip X | F | Flip selection horizontally |
| Flip Y | Shift+F | Flip selection vertically |
| Scale |  | Bring element one down |
| Group Items | CTRL+G | Make group out of selection. Groups can only be handled together. |
| Ungroup Items | Ctrl+Shift+G | Disovle selected group(s) |
| Tap | Shift+T | Tap element for chosing color |
| Make User Element | | Make a user element out of selection. User elements are stored permanently and can be reused from the left panel/user elements |
| Lock | L | Lock selected items to current position |
| Unlock | Shift+L | Unlock locked items |


## Contex menu
Selected elements have a context menu which is shown on right-click on a selected element/shape.
It offers the same functions as "Menu Item".

## Editing color
The color and line style of elements/shapes can be changed via the toolbar. Clicking the drop-down arrow opens the color selection dialog.

![Toolbar Color](images/Toolbar_Color2.png)

![Toolbar Color Dialog](images/Toolbar_ColorDialog.png)

## Editing text
Text can be edited by double-clicking on it. This open the text editor to change text.

Alignment and font can be changed via the toolbar.

![Toolbar Text](images/Toolbar_text2.png)

# View
![Menu View](./images/Menu_View.png)

Zooming is offered via this menu, by CTRL+Scroll wheel, the toolbar or right-click drag.

The Grid can allso be chantged to be finer ("+") or coarser ("-"). Each pressing of the key doubles/halves grid resolution.
Elements which do not lie on the current grid, remain there. Moving elements does only move by grid steps.

The grid can also be hidden here.

# File Menu

![Menu File](./images/Menu_File.png)

## File Open/Save
Qdia stores diagram as json files (extendsion "qdia").

## Export diagram 
This function allows to export of the diagram as an image.
Available image formats are typically PNG,JPEG,SVG and PDF.

## Import diagram
An existing diagram can be imported into the current diagram via File/Import diagram.
The imported diagram is moved with the mouse and placed on left-click.

