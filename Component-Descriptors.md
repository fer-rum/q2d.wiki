# What is a Component Descriptor?
## General Information
A _component descriptor_ is an abstract representation of a certain type of components from which concrete components can be inferred.
(One might compare it to _classes_ in object-oriented programming.)

Component decriptors are part of the _component hierarchy_ and contain sub-descriptors like _component element descriptors_ and _boolean function descriptors_.

## The Component Element descriptors
These describe parts that serve a special function with respect to the component that will be inferred.

### Port Descriptors
A port is the interface between a component and the outside world.
The related port descriptors are used for specifying which ports any component, inferred from the given descriptor, has and what their properties are.

### Configuration Bit Group Descriptors
**(optional)**

Some component types may have configurable bits that might be set or unset to alter the function of the given component.
These configurable bits are grouped to help maintaining an overview.

## Boolean Function Descriptors
The inner workings of an component can be described as a boolean function where the ports and, if present, the configurable bits serve as variables. 

# How to create a component descriptor
A component descriptor is created from a set of files.
Some of them may be re-used across several components if the user whishes it.
To create a new component descriptor, the user has to provide at least a valid _main descriptor file_.

## The main descriptor file
**(unique per component type)**

This file contains the entry point for the process of creating a component descriptor.
Its contents is simple JSON.

**Convention:** The main descriptor file is named like the component type it describes (and prefixed with _.json_).

**Note:** All paths included in the main descriptor file are treated as relative to the files base directory.

For internal details have a look at the [[Component Descriptor File JSON Syntax]].

## The symbol file
The components symbol on the schematic is created from a simple SVG-file.

**Note:** Users of _Inkscape_ must make sure that their files are saved as plain SVG and not the _inkscape_-variant. 
Otherwise a successfull loading of the symbol file is not guaranteed.