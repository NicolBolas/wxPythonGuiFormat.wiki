# General information

Since wxPython GUI Builder is based on wxPython and thus wxWidgets, this documentation will not attempt to explain wxWidget-specific concepts. So the details of the sizer mechanism or AUIs will not be covered. There are many pages on the Internet about such things.

There are two ways to build the GUI from a given piece of XML: the simple way or the more complex route.

The simple way is to call `wxpython_builder.application`, with the path to the XML file to process. This function will create a `wx.App` object, call the lower-level functions, and enter the main loop. This function therefore only returns when the main window is closed.

Note that this function relies on the existence of a main window, as defined by [the `app` element]((#element-app) in the XML. If no main window can be found, an error results.

The more complex way to use the system is to call `wxpython_builder.load_gui/build_gui`. The former function takes a path to an XML file to read (and process the XIncludes of), while the latter takes an already loaded (and XInclude-processed) lxml.etree element node. The return value is a `Gui` object, through which one can query all of the `frame`, `dialog` and individual control child windows. Frame and dialog windows are created hidden, so you can query a specific window and show it, as your code sees fit. You also have control over when the main loop is entered, and what happens after a frame is closed.

The simplified `application` mechanism provides hooks to get at the `Gui` object (through the `app`'s `py.init` attribute), so you can do window querying and such before the window is displayed. `application` is good for setting up a batch script that would let you double-click on an XML file to load and execute.

## Scripting and event handling

The `app` element contains a number of [`module` elements](#element-module). These define Python modules which are to be made . Note that the path to the target XML file is part of the current path, so Python files in the same directory and packages in subdirectories are available.

Any attribute that is prefixed by `py.` stores a single Python expression. These attributes are usually event handlers for a window of some kind. For event handlers, these expressions will be invoked whenever the event fires, being given a single parameter `event`. The only Python modules that are available to any particular `py.` element are those in the `module` list, as well as `wx` itself. Since `py.` elements are restricted to expressions, if you need more involved processing, you will need to call out to some other function.

## Boolean value

Some attributes have boolean values. This system uses lowercase "true" and "false" as the only valid boolean values.

## Attribute groups

There are many elements that share the same set of attributes, based on a variety of factors. To minimize redundancy, this section of the reference will cover these attribute groupings.

### Group Window

Elements that represent actual `wxWindow`-derived windows are (usually) part of this group. The common attributes for this group are:

* `id`: An optional arbitrary string identifier used to fetch this window from the `Gui` object. If this string is not provided, there will not be an easy way to find the window.

	Each `id` must be unique, but its uniqueness is only restricted to a certain context. Frame and dialog ids are required to be unique from each other. Child windows of a particular frame or dialog must have unique `id`s, but children of another frame or dialog can use the same `id`.
	
* `tooltip`: An optional string used as the tool-tip for the window.

* `width`: Optional integer defining the window's expected minimum width.

* `height`: Optional integer defining the window's expected minimum height.

### Group Sizer Definition

Any element which represents a window that contains other windows (except the `frame`, which uses the AUI system to manage its direct children) must provide information needed to define a sizer. These attributes define the sizer used.

The name of the attribute tells you what kind of sizer is being created, and you cannot mix attributes for different kinds of sizers. All window-containing elements must provide attributes for one of the sizer types.

For box sizers, the following attributes are available:

* `box.orient`: Required for a box sizer. Defines the orientation of the sizer: `"horizontal"` or `"vertical"`.

For grid sizers, the following attributes are available:

* `grid.columns`, `grid.rows`: At least one of these must be present for a grid sizer. These define the number of columns and rows for the grid. 0 or not specifying one of them means that the number should be automatically determined (essentially expanding indefinitely in that direction).

* `grid.vgap`, `grid.hgap`: Optional. These define the gap in pixels between columns or rows respectively. Defaults to 0.

* `grid.fixed`: Optional, boolean value. If this is true, then the sizer will be a `wxGridSizer` with all columns and rows sharing the same size. If true, the sizer will be a `wxFlexGridSizer`, which allows columns and rows to have the width and height of the largest item within each, respectively.

    Defaults to false.

### Group Layout Positioning

When a WX window is added as a child of another window, its position and size is (usually) governed by a sizer. Attributes prefixed by `layout.` affect the way the current window is added to its direct containing sizer. These are essentially parameters to `wxSizer::Add`.

* `layout.halign`: Optional. Defines the horizontal alignment of the window within the sizer's space. It may be "top", "center", or "bottom".

	Defaults to "top".
	
* `layout.valign`: Optional. Defines the vertical alignment of the window within the sizer's space. It may be "left", "center", or "right".

	Defaults to "left".
	
* `layout.expand`: Optional, [boolean valued](#boolean-value). If true, then the window's size will expand to take up all of the available space provided by the sizer for that area. Otherwise, the window will be limited to its preferred size (specified either explicitly or computed implicitly).

* `layout.proportion`: Optional integer. If the value is non-zero, this represents the ratio of the leftover area the sizer will give this control relative to other controls with non-zero `proportion` values.

	Defaults to 0.
	
* `layout.border-size`: Optional integer. Defines the number of pixels of space between this window and the edge of the sizer region in the directions specified by `border-dir`. If this attribute is specified, so too must be `border-dir`.

	Defaults to 0.
	
* `layout.border-dir`: Optional. The directions that the border size applies to. This value is a `|` separated series of the following directions: "left", "right", "top", and "bottom". So if you want a particular spacing border on the left and right, you specify `left|right`. You may also use "all" to specify all directions.

### Group AUI Positioning

The direct child windows of the [frame window](#element-frame) are managed, not by the WX sizer system, but by WX's AUI system. These use a separate set of attributes, owing to their more complex nature. These attributes provide the contents of a `wxAuiPaneInfo` object which is applied to that particular child window.

* `aui.name`: Optional. AUI panes are given names, which allows the system to distinguish a specific pane. This makes it possible to save the AUI configuration and restore it later, or to find AUI panes which are hidden and revive them or whatever. Names must be unique with an AUI.

	Because of the importance the AUI system places on names (particularly in saving/restoring pane layouts), the builder adds some additional logic. If you do not specify an `aui.name`, the system will use the window's `id` as the name. If you did not specify that as well, the system will generate an identifier name, based entirely on the order the items appear in the XML file.

* `aui.dock`: Required. Specifies the direction the window will be docked in, relative to the main window. The directions are "top", "bottom", "left", "right", and "center"; the latter is only valid if the element is a [`panel`](#element-panel), not a `toolbar`.

* `aui.row`: Optional integer. Defines the row that this docked item appears in within its layer. This value is meaningless for a pane docked in the center.

* `aui.layer`: Optional integer. Defines the layer number for this docked item. Higher numbers are farther from the center pane. This value is meaningless for a pane docked in the center.

* `aui.resizeable`: Optional [boolean value](#boolean-value). Specifies whether the pane can be resized. This is meaningless for a pane docked in the center.

	For `panel`s, this defaults to true; for `toolbar`s, it defaults to false.

* `aui.gripper`: Optional [boolean value](#boolean-value). Specifies whether the pane will have a place to grab that can be used to reposition it or tear it away. Note that if a `panel` does not have a gripper, its `aui.caption` will not be visible, and its `aui.button`s will be irrelevant.

	Defaults to true.

# Principle elements

## Element app

The application node consists of a number of `module` nodes, followed by any number of frame and dialog windows.

Attributes:

* `main-wnd`: Optional. Specifies the `id` of a `frame` child of the `app` which should be considered the main window. The `application` function relies being able to find a main window. The loader will error if you specify a main window which cannot be found.

    If you do not specify this attribute, it will assume that the frame with the `id` of "main" is the main window. However, it will not error immediately if no "main" is provided. Only `application` will emit an error if no main window is provided.

* `py.init`: Optional. Specifies a Python expression to invoke. This expression is given the parameters `app` and `gui`, in that order. `app` is the `wx.App` being used by the application. `gui` is the `Gui` object created as the result of processing the XML. If this attribute is specified, this function will be called even if you use `load_gui` or `build_gui` directly (both of which take the `wx.App` object for the application and return the `Gui` object being built).

    The modules available to this script are those which are available to any window child of this `app` element.

## Element module

Specifies a Python module to load and make available to any `py.` attributes used anywhere in this file. Essentially, it works as an `import` statement in Python. The directory where the XML file was found is considered the root directory for searching for modules, so any loose `.py` files in that directory will be made available to load as modules, as will any packages.

Attributes:

* `name`: Required. The name of the module/package/submodule to include.
* `as`: Optional. Makes the given module accessible using the given name. The given name cannot have dots.

Loading submodules is slightly different from `import`. In Python, you can do something like `import wx.aui` without importing `wx`. That is, you can import a submodule without importing the root module. In such a case, `wx.aui` can be used, but nothing else from `wx` is made available.

This system forbids loading a submodule if the root module is not loaded, *unless* you load the submodule with an `as` attribute to give it a specific name.

The system will error if you attempt to load a module `as` a previously loaded module name. Also, `wx` is always loaded, so you do not need to specify it.

## Element frame

Creates a `wxFrame` with child windows specified by its element children. It may only have `panel` and `toolbar` elements as children.

Though a `wxFrame` is certainly a `wxWindow`-derived object, it is not part of the window attribute group. Though it does have some of its attributes, their meaning is different in this context.

* `id`: Required. An arbitrary string that is used to query the frame from the `Gui` object returned by `load_gui/xml`. It must be unique among all other `frame` and `dialog` objects.
* `width`: Required. The width of the window.
* `height`: Required. The height of the window.
* `title`: Required. The string name of the window shown in the frame's title bar.

`frame` windows under this system manage their children via the AUI system.


## Element panel

A panel is a `wxPanel` element which is managed by the AUI of the main frame.

This element can contain any container or control element.

Attributes:

* [Window group](#group-window) attributes

* [AUI positioning](#group-aui-positioning) attributes

* [Sizer group](#group-sizer) attributes.

* `aui.caption`: Optional string. Provides a visible name for the pane within its gripping area. If `aui.gripper` is set to false, then this will not be displayed.

* `aui.buttons`: Optional. Specifies the names of buttons that are visible on the panel area, as a `|` separated list of names. Valid button names are "close", "pin", "minimize", and "maximize". Since they are displayed on the panel's gripping area, if `aui.gripper` is set to false, then these buttons will not be displayed.

	Defaults to no buttons.

* `aui.floatable`: Optional, [boolean value](#boolean-value). Specifies whether the panel can be pulled away and made into a floating window.

## Element toolbar

A toolbar is a `wxPanel` child of a `frame`, but its `wxAuiPaneInfo` is set to be a toolbar. This prevents it from being floatable and gives it a very specific toolbar-like styling. It also fixes its size to the one you specify.

This element can contain any container or control element.

Attributes:

* [Window group](#group-window) attributes

* [AUI positioning](#group-aui-positioning) attributes

* [Sizer group](#group-sizer) attributes.

# Containers

Containers are elements below `panel` and `toolbar` which can contain other containers or controls. These can be nested arbitrarily.

## Element sizer

The `sizer` is precisely and only that: a `wxSizer`-derived sizer that is inserted into the containing window. All direct child windows (or other sizers) of this sizer are inserted into this sizer.

Since this is not a window, it does not have all of the Window group attributes.

Attributes:

* `width`: Optional. Specifies the default width of the sizer.

* `height`: Optional. Specifies the default height of the sizer.

* [Sizer group](#group-sizer) attributes. These specify the exact type of sizer.

* [Sizer layout group](#group-layout-positioning) attributes.

## Element pane

The `pane` defines a simple window that contains other windows. It is of type `wxPanel` (the element is named `pane` to differentiate it from the frame child `panel`). The principle difference between `pane` and `sizer` is that `pane` is a window.

Attributes:

* [Window group](#group-window) attributes

* [Sizer group](#group-sizer) attributes. These specify the exact type of sizer.

* [Sizer layout group](#group-layout-positioning) attributes.

## Element box

The `box` defines a visually-distinct box containing other windows. It is of type `wxStaticBox`, and the box is required to have a user-provided name. Note that `wxStaticBox` requires the use of a box sizer (specifically a `wxStaticBoxSizer`), but this system bypasses that, allowing you to put any kind of sizer in a `box`.

Attributes:

* `label`: Required. The visual description of this box.

* [Window group](#group-window) attributes

* [Sizer group](#group-sizer) attributes. These specify the exact type of sizer.

* [Sizer layout group](#group-layout-positioning) attributes.

## Element coll-pane

The `coll-pane` element defines a container of elements which can be collapsed, so that the child windows are no longer visible. This creates a `wxCollapsiblePane` object.

Attributes:

* `label`: Required. The label on the collapse button.

* [Window group](#group-window) attributes

* [Sizer group](#group-sizer) attributes. These specify the exact type of sizer.

* [Sizer layout group](#group-layout-positioning) attributes.

# Control windows

Controls are windows that provide specific UI functionality. The user interacts directly with these. They usually do not have children, or if they do, those children are not directly window elements.

## Element static text

Attributes:

* [Window group](#group-window) attributes

* [Sizer layout group](#group-layout-positioning) attributes.


## Element button

Attributes:

* `label`: The text for the button.

* `py.action`: A function to invoke when the button is clicked.

* [Window group](#group-window) attributes

* [Sizer layout group](#group-layout-positioning) attributes.

## Element spacer

A `spacer` simply inserts space into the current sizer. It acts like a non-visible window that takes up a certain amount of room in the layout. This uses `wxSizer::Add` to add space rather than a window.

Attributes:

* `size`: Optional. The size to be taken up by the spacer. If you want a proportional space, you need not provide this value.
* [Sizer layout group](#group-layout-positioning) attributes, but really only `layout.proportion` is of particular value.

## Element checkbox

Adds a checkbox control, as a `wxCheckBox` object.

Attributes:

* `label`: Required. The text for the checkbox.

* `states`: Optional. Specifies the number of states for the checkbox. This may be "two", "three", or "three-user". The difference between the latter two is that with "three", the user cannot directly set the checkbox to the third state.

* `default`: Optional. Specifies the initial state of the checkbox. This can be "true", "false", or "undef", the latter being for the 3rd state.

* `py.action`: A function to invoke when the checkbox is checked.

* [Window group](#group-window) attributes

* [Sizer layout group](#group-layout-positioning) attributes.

## Element radiobox

Adds a series of named radio buttons within a box. This box is defined via `wxRadioBox`.

The names of the radio buttons in the box are defined by a series of child `radio` elements. Each `radio` element has an attribute `label` specifying the label for that button.

Attributes:

* `label`: Required. The text label for the box.

* `orient`: Optional. Defines the stacking direction for the radio buttons: "horizontal" or "vertical". Note that, while `wxRadioBox` does indeed allow for 2D grid-like stacking, this system limits you to a single column or row.

    Defaults to "vertical".

* `default`: Optional. Specifies the initial value set by the radio box. It can be a 0-based integer index or the text name of one of the radio buttons.

    Defaults to "0".

* `py.action`: A function to invoke when the radio option is changed.

* [Window group](#group-window) attributes

* [Sizer layout group](#group-layout-positioning) attributes.

## Element text-ctrl

Creates a text control via `wxTextCtrl`.

* `multiline`: Optional, boolean value. If true, then the text control will be multiline.

    Defaults to false.

* `readonly`: Optional, boolean value. If true, then users cannot change the text.

    Defaults to false.

* `wrap`: Optional, boolean value. If false, the text box will have a horizontal scrollbar. Otherwise, it will word-wrap.

    Defaults to true.

* `rich`: Optional, boolean value. If true, then the text box will have rich editing features.

    Defaults to false.

* `default`: Optional. Provides the initial text for the control.

* `py.entry`: Optional. Python expression to be called when the user presses \<ENTER>. It is given the `event` parameter. The presence of this attribute also causes the control to capture the \<ENTER> key.

* `py.change`: Optional. Python expression to be called when anything changes the control's text. It is given the `event` parameter.

* [Window group](#group-window) attributes

* [Sizer layout group](#group-layout-positioning) attributes.

## Element spin-ctrl-int and spin-ctrl-float

These both create spin controls, one for integers (`wxSpinCtrl`) and one for floating-point values (`wxSpinCtrlDouble`). They have mostly identical functionality, save that one works with integers and the other with floats.

Attributes:

* `min`/`max`: Defines the closed range over which the spin control operates. Defaults to [0, 100].

* `default`: Optional. Defines the initial value. Defaults to `min`.

* `wrap`: Optional, boolean value. If true, specifies that the spin wraps around at `min` and `max`.

* `increment`: Optional, available only to `spin-ctrl-float`. Specifies the amount that single clicks of up/down will move the value. Defaults to 1. Note that `wxSpinCtrlDouble` makes *no effort* to prevent you from giving the control a value which is not a multiple of `increment`.

* `min-digits`: Optional, available only to `spin-ctrl-float`. Specifies the minimum number of digits past the decimal to display. Defaults to 0 (display as few digits as the value allows).

* [Window group](#group-window) attributes

* [Sizer layout group](#group-layout-positioning) attributes.

## Element py.control

This element represents a WX control created by a user-provided script. The attribute `py.window` defines a Python expression that will evaluate (given the parameters below) into some form of wxWindow-derived class. This could be an existing wxWidgets control that the builder does not support, or it could be a new user-derived window class.

Because a `py.control` is intended to be an actual control, the expression is only permitted to return a single window. Also, the Python script only creates the window; matters of layout, ID value, and so forth are all defined by the builder using the usual attributes, as specified below.

Speaking of attributes, you may specify additional attributes on `py.control` as you see fit, so long as they have a namespace. Namespace-less attributes of `py.control` are owned by the builder and will behave as it defines them.

`py.control` can have any child element (or text nodes), and those elements can contain any data you see fit (attributes of children are not restricted from being in the empty namespace). So you are free to do as you see fit with the child nodes of `py.control`.

Attributes:

* `py.window`: Required. This is a Python expression which results in a `wxWindow`. The expression uses the existing modules, so the common way to work is to simply call a function in one of your modules. This expression is given the following named values:

    * `elem`: The lxml.etree element that represents this `py.control`. You may enquire about attributes and even iterate over child elements as you see fit, but you shouldn't look into its parents.
    * `par_wnd`: The `wxWindow` which is to be the parent of the window you create. Your script ***must*** set this as the parent upon window creation. You do not need to deal with the sizer; it will be handled for you.
    * `wnd_size`: A `wxSize` object, generated by looking at the sizing attributes of the window. You should pass this as the window's `size` parameter when you create it.

* [Window group](#group-window) attributes

* [Sizer layout group](#group-layout-positioning) attributes.


