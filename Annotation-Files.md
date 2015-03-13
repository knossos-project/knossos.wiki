Although Knossos can still load and export `*.nml` files, the recommended way is to use the new annotation files. 

The annotation files `*.k.zip` are zip archives that can currently contain 3 things: 
* A file `annotation.k.zip` which is formerly known as `*.nml` containing general information about the whole annotation and optionally a skeleton (for an easy start the contents are currently the same as you’d get when exporting as `*.nml`, but the vision is to split the skeleton from skeleton independent information)
* several `*.seg.sz` files containing segmentation overlay cubes which are loaded at higher priority than files from disk
* A file `mergelist.txt` containing information about objects which span multiple overlay ids with the following format: 