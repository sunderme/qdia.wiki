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

# Adding elements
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


# Editing
Elements can be moved around via drag and drop.

Selected elements show handlers which in turn can be draged to change size.
## Toolbar
## Menu Item
The menu "Item" offers editing of selected elements.
![Menu Item](./images/Menu_Item.png)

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

