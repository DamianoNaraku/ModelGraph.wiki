First we need to know the interface.

![](https://mgpoca.by.files.1drv.com/y4mne2taK1YiCZ104RNDgRxc5oTBZLkm-q4sq71oGmt73QTVOFdp2e8ZQqQLX8MAJczLFm732YccI84C4eiy4EhEbuGNn8WkUXQc-8vPmkxBj2FLNbQjpahirMGYubwM4cZjFljX9DbW4A-B2NFGzhnaoniH56Zt1WA8WRgJk2MZDVp0oeGnuryz3Vrt4g_-fa5K3vNgutzrF4lgI7PLbvvXg?width=1366&height=665&cropmode=none)

1 Is the **_left sidebar_**, used to insert Classes and Enumerations in M2, and instances of the classes defined in M2 inside the M1 graph. The left sidebar of M2 is immutable (because M3 is immutable), on M1 it is automatically updated once a M2 class is created or renamed.

2 Is the **_Console_**, currently only a draft, will be expanded and explained in [his own page](https://github.com/DamianoNaraku/ModelGraph/wiki/Console).

3 Is the graph, the core of the application will display the current Metamodel or Model diagrammatically.

4 is the **_right sidebar_** is focused on editing a selected sub-element of the graph and is composed of:

4.1: the **_style editor_**

![style editor screenshot](https://lh5.googleusercontent.com/tu0SUcdrt_1jCEdJEAPawCbWZTPsSdGYJbml7lm1H-UfHZyUkjpsZtNaAKoTHCxQJtvh2nRhIahiaztupuRD=w1366-h695)

 is used to layout, customize the graphical appearance and add features or constraints through Viewpoints, it is a wide topic described [here](https://github.com/DamianoNaraku/ModelGraph/wiki/Graph-Customization).

4.2: the **_structured editor_** (or **_tree view_** of the model) is a section describing the (meta)model. It is a non customizable, tree-like viewpoint. This section can be used to select, locate and edit invisible or stacked elements, or just as a different built-in additional viewpoint.

4.3: the **_raw editor_** will display the of eCore text generated from the selected fragment, it is currently readonly but will become editable with next updates (low priority).

5: finally the **_Topbar_** contains options to edit some M3 options, rename primitive types, export and import save files, edit the overall graphical theme, changin user... and generally any action with a wide influence range.