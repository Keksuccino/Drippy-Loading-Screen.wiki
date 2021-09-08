## 0. About
The **Layout Editor** is a fully functional GUI editor, modded into Minecraft, allowing you to edit the loading screen like you would edit an image in your favorite image editor.

It imitates its big editor siblings in many ways, like shortcuts and menu design.

![1](https://user-images.githubusercontent.com/35544624/132387383-4b7a470a-802f-4427-8149-2044201ee2aa.png)

## 1. Where to find the Editor
You can find the Layout Editor in the [Customization Helper](./Customization-Helper#layouts) menu bar.

## 2. Using the Editor
Using the Layout Editor is just as simple as using Paint!

When you open the editor, you will see an editor window that should contain all vanilla loading screen elements.

### 2.1. The Menu Bar
One of the most important things in the editor is the menu bar at the top.

![2](https://user-images.githubusercontent.com/35544624/132387791-57b443c6-301e-4566-9d3d-c53c143f93f8.png)

#### 2.1.1. Layout
The **Layout** tab contains everything related to the current layout.<br>
You can edit its properties, like enabling special requirements for the layout to load, and **save** it.<br>
It can also be used to quickly switch between layouts without going back to the [Customization Helper](./Customization-Helper).

![layout](https://user-images.githubusercontent.com/35544624/132387959-0d5cff32-5a6b-4cc7-b6f9-642f24bda759.png)

#### 2.1.2. Edit
The **Edit** tab contains basic actions to manage your layout, like **copy/paste elements** or **undo/redo actions**!

![edit](https://user-images.githubusercontent.com/35544624/132388336-901a0383-b81d-43af-99d7-c4ae915b3d8b.png)

#### 2.1.3. Element
The **Element** tab contains everything related to what your layout contains - the layout elements.<br>
You can add new elements to your layout here and manage **deleted/hidden vanilla elements**.

![element](https://user-images.githubusercontent.com/35544624/132388456-f0799eb0-ffe4-4487-9f13-6c4913d556a6.png)

### 2.2. Layout Properties
You can find the layout properties by clicking on **Layout -> Properties** in the menu bar or by right-clicking the **blank** editor background.

This will open a context menu with settings to set special requirements for the layout to load and some loading-screen-related things like the **background color** or the option to set a **background image**.

![background_rightclick](https://user-images.githubusercontent.com/35544624/132388816-9b8d7231-cfc3-4def-abe3-18da6bb5235e.png)

### 2.3. Element Properties
Every element in your layout has its own properties. You can access these properties by **right-clicking** the element.

> **NOTE**: Not all types of elements have the same properties.

![element_properties](https://user-images.githubusercontent.com/35544624/111088664-97fc1c00-8528-11eb-835f-cf27ca3fa595.png)

## 3. Understanding Element Orientations
Every element in your layout has an [orientation](./Element-Orientations).<br>
By default, this is always the `top-left` orientation for all elements you've added to a layout and different orientations (depending on the element) for vanilla elements that were already part of the screen.

You can change the orientation of an element by right-clicking it and clicking on **Set Orientation**.

![set_orientation](https://user-images.githubusercontent.com/35544624/132389573-9ee71e1b-7d84-42a6-8e27-08688742a816.png)

Your element will then be moved to the origin point of your choosen orientation, which shows you from where the element's position will be calculated.<br>
It depends on its orientation how an element will act when resizing the window. You can easily **test this by resizing the editor window**.

For a more detailed description about how orientations work and how to choose the correct orientation, you should take a look at the [Element Orientations](./Element-Orientations) page!

## 4. Handling Stacked Elements
Sometimes, multiple elements will be on the same position, making it impossible to reach the one at the bottom.

Every element in the editor has its own "level", let's call it "layer".<br>
You will not really recognize this until you need it.

By right-clicking an element stack and clicking on the **Choose Layer** button, you will be able to choose between every element at the position of your mouse.

![layers](https://user-images.githubusercontent.com/35544624/132390727-766a3cac-ae20-4502-8a5a-7d74aee07ab8.png)

## 5. Shortcuts
The Layout Editor has some very useful and well known shortcuts to quickly navigate through it.

### CTRL + Z
This shortcut will **undo** the last thing you've changed in the layout.

### CTRL + Y
This shortcut will **redo** the last step if you've previously used the **CTRL + ALT + Z** shortcut.

### CTRL + S
This one will save your layout.

### CTRL + C
Pressing this shortcut will copy the selected elements.

### CTRL + V
This shortcut will paste copied elements to the layout. This can also be used to copy elements to a new layout.

### DEL
When an object is focused, you can press **DEL** to quickly delete the object.

### Arrow Keys
You can move focused objects by using the arrow keys.

### SHIFT-Click
When pressing **SHIFT** while resizing an object, it will be resized by its aspect ratio.

### CTRL-Click on Elements
Pressing **CTRL** while clicking on elements will allow you to select multiple elements at once (group select), to move them all together by using the **arrow keys** or changing their properties by rightclicking them.