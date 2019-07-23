

# General information


## Scripting and event handling.

The `app` element contains a number of 

Any attribute that is prefixed by `py.` stores a single Python expression.


## Attribute groups

There are many elements that share the same set of attributes, based on a variety of factors. To minimize redundancy, this section of the reference will cover these attribute groupings.

### Group Window

Elements that represent actual `wxWindow`-derived windows are (usually) part of this group. The common attributes for this group are:

* `id`: An optional arbitrary string identifier used to fetch this window from the `Gui` object. If this string is not provided, there will not be an easy way to find the window.

	Each `id` must be unique, but its uniqueness is only restricted to a certain context. Frame and dialog ids are required to be unique from each other. Child windows of a particular frame or dialog must have unique `id`s, but children of another frame or dialog can use the same `id`.
	
* `tooltip`: An optional string used as the tool-tip for the window.

### Group Sizer Definition

Any element which represents a window that contains other windows (except the `frame`, which uses the AUI system to manage its direct children) must provide information needed to define a sizer. These attributes define the sizer used.



### Group Sizer Positioning

# Format

## Element: app

## Element: module

## Element: frame

## Element: 

