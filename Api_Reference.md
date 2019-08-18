
# Primary Interface

The `wxpython_builder` module has 3 primary APIs for taking XML [within in the expected format](Xml_Reference) and building an application from it.

## Function application

`wxpython_builder.application` represents the highest level interface. This function takes only a path-like object to a properly-formatted XML file. From there, `application` does essentially everything. It creates a `wx.App` application object. It builds the windows outlined by the XML file, generating a [`Gui` class instance](#class-gui). And it enters the main loop, where execution will remain until the main window is closed.

The expectation is that the Python modules and callback expressions that your XML file specifies will take care of the rest. If you need access to the `Gui` object created by this system, you should use the `app` attribute `py.init`, which will be given the `Gui` object and can store it within your module.

Note that this function relies on the existence of a main window, as defined by [the `app` element](Xml_Reference#element-app) in the XML. If no main window was defined, an error results.

`application` is good for setting up a batch script that lets you double-click on an XML file, which will be loaded and executed like any other application.

## Function build_gui

`wxpython_builder.build_gui` is the lowest-level function in the system. It takes an `lxml.etree` element representing an `app` element, as well as a `wx.App` instance. It returns a [`Gui` class instance](#class-gui).

All of the windows in the `Gui` object returned are created hidden, and no application main loop is started. This gives the calling script full control over how to actually use the set of windows.

This function assumes the following:

* That the current directory and module loading directories are "correct", so that any `module` elements can find the expected modules.

* That any XInclude processing has already been done. Thus, the element and its children conforms completely to the wxPython GUI builder's schema.

* That any `xml:base` elements which are relative paths are relative to the current directory.

## Function load_gui

`wxpython_builder.load_gui` is a lower-level function. It takes a path-like object to an XML file as well as a `wx.App`. It will return a [`Gui` class instance](#class-gui).

It behaves like `build_gui`, but it effectively handles essentially all of the assumptions that `build_gui` makes. It makes sure that the directory of the XML file is part of the module path. It handles XInclude processing. And it also resets the current directory after building the `Gui` object.

# Class Gui

The `Gui` class (returned by `build/load_gui` and provided to the `py.init` script from the `app` XML element) stores all of the windows created by the system. It provides a mechanism to query those windows by name.

Each kind of container window (`frame` or `dialog`) has its own namespace for child window IDs. As such, there is a type, `GuiContainer`, which provides an interface for querying windows by ID.

You should not create instances of these types yourself; you should only get `Gui` objects from `load/build_gui` or via the `py.init` of the `app` XML element. And `GuiContainer` objects should only be obtained from `Gui` objects.

`Gui` interface:

* `app()`: Returns the `wx.App` that this Gui was created with.

* `get_frame(id)`: Retrieves the `GuiContainer` which represents the `frame` window with an `id` attribute equal to the string `id`. Raises an exception if no such `frame` exists.

* `get_frame_wnd(id)`: Retrieves the `wxFrame` window for the given `id`. Shorthand function for `gui.get_frame(id).wnd()`.

* `has_main_wnd()`: True if the `app` element specified a `main-wnd` attribute.

* `get_main_wnd()`: Retrieves a `GuiContainer` for the main window frame defined by the `app` element's `main-wnd` attribute. Returns None if no main window exists.

`GuiContainer` interface:

* `wnd()`: Retrieves the wxWidgets window that represents this `frame` or `dialog`.

* `get_wnd(id)`: Retrieves the child wxWidgets window whose `id` attribute matches the given `id`. Raises an exception if no such window exists.




