# Reference
[*PyMOL Wiki*](https://pymolwiki.org/index.php/Main_Page)

## Installing

PyMOL is a commercial project built on an open source foundation.  You can download the full commercial product (the incentive version) from [pymol.org](http://pymol.org) and, for purposes of learning the software, [request a student educational license](https://pymol.org/edu/?q=educational).  However, eventually you will want to install the open source version.

Conda install: `conda install conda-forge::pymol-open-source`

 * [Windows install](https://pymolwiki.org/index.php/Windows_Install)
 * [Linux install](https://pymolwiki.org/index.php/Linux_Install)
 * [Mac install](https://pymolwiki.org/index.php/MAC_Install)

## Learning
  * [Getting started](https://pymolwiki.org/index.php/Practical_Pymol_for_Beginners)
  * [YouTube tutorials](https://www.youtube.com/playlist?list=PLwou46-vQBXNi7vBvWch4W2z2nwr8I55r)
  * [Tips and Tricks](https://docs.google.com/document/d/1rnQC_yfVz3sn1ps6jn_Dgj2SNjGULSdipZXf9IP9HHU/edit?usp=sharing)

## Creating Figures
 * Do **not** save as an image or (horrors!) take a screenshot.  For best results, [ray trace](https://pymolwiki.org/index.php/Ray) the scene and then save the image (using the `ray` and `png` commands).  Note that newer versions of PyMOL support ray tracing from within the Export Image dialog).
 * Set a transparent or white background
 * Disable shadows

## Selections

* `select selection-name, selection-algebra`
* i.e. `select modified, resname hem+glg+cyp`

## Alignment
Here is how you align two proteins:

* `align mobile, target`

## Color By Mutation

<img src="https://pymolwiki.org/images/0/06/Color_by_mutation.png" width="200">


* First, download the color-by-mutation script [here](https://pymolwiki.org/index.php/Color_By_Mutations) and place it in your current directory.
* In PyMOL, execute the following:
` run color_by_mutation.py;
color_by_mutation protein1, protein2`

## Example Project
 * Fetch PDB 3TU1
 * Remove waters
 * Color protein with white carbon color scheme
    * Show as cartoon with thin sticks (radius 0.15)
 * Color ligand with green carbon color scheme and display as sticks (normal radius)
 * Add transparent protein surface (0.2)
 * Orient around the ligand
 * Find the polar contacts between the ligand and other atoms
 * Ray trace and save as 800x600 png

![](https://raw.githubusercontent.com/dkoes/docs/master/3tu1.png)
