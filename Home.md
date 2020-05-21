# Mod Organizer 2 - Plugin Python Proxy

The [plugin_python](https://github.com/ModOrganizer2/modorganizer-plugin_python) repository contains the implementation of the proxy plugin for python language plugins in
Mod Organizer 2.

This Wiki is intended for MO2 developers, not plugin creators. If you are looking
for documentation on how to create a python plugin, please refer to the
[MO2 wiki](https://github.com/ModOrganizer2/modorganizer/wiki/Writing-Mod-Organizer-Plugins).

## Introduction

The project is made of two sub-projects: `runner` and `proxy`.
The `proxy` only contains the `ProxyPython` implementation which is the C++ proxy plugin
that is actually loaded by MO2.
The `runner` project contains all the bindings between `uibase` and python.

If you need to modify the python interface, e.g. following `uibase` changes, you only need
to take a look at the `runner` project.
