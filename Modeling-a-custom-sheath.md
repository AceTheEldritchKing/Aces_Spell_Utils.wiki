# Modeling A Custom Sheath

So, you want to make your own custom sheath curio - Great! Your first steps to making your very own custom sheath is to make a model in [Blockbench](https://www.blockbench.net/). This tutorial will assume you are already familiar with using Blockbench as a tool, so I won't be providing an in-depth guide on how to use it.

## Create A New Model
Firstly, you'll want to make a new model. You can use either the Java Block/Item option, or you can use either the Geckolib or Azurelib plugin to make your model (the renderer supports models made with those plugins!).

<img width="274" height="527" alt="image" src="https://github.com/user-attachments/assets/94e65f9b-c272-48bd-bf7c-ddd61e64c3d5" />

## Making The Model
Once you've chosen your plugin of choice, now you can actually model your sheath! I personally make a new group titled `base` where I store all my cubes in. This is the fun part, you can model and texture your sheath however you enjoy - there's really no limits to what you can do (asides from it maybe looking weird on the player if you're too crazy). NOTE: When making your sheath, make sure that the front of the model is facing AWAY from north, otherwise it'll show up backwards on the player model.

Here's an example of a sheath I made using Azurelib:

<img width="1920" height="1040" alt="image" src="https://github.com/user-attachments/assets/e3e11e0b-9b00-4102-9334-b733cf9629c1" />

## Exporting
### Java Block/Item
If you're using the normal Java Block/Item plugin, all you need to do is `file -> export -> export block/item model`. This will export your model and item display in one file for use.
### Geckolib
If you're using Geckolib, you'll need to do `file -> export -> export Geckolib model` and `file -> export -> export Geckolib display settings`. You will also need to save any animation file you've made for your model.
### Azurelib
If you're using Azurelib, you'll need to do `file -> export -> export Azurelib model` and `file -> export -> export Azurelib display settings`. You will also need to save any animation file you've made for your model.