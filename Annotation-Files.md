Although Knossos can still load and export `*.nml` files, the recommended way is to use the new annotation files. 

The annotation files `*.k.zip` are zip archives that can currently contain 4 things: 
* A file `annotation.xml` which is formerly known as `*.nml` containing general information about the whole annotation and optionally a skeleton (for an easy start the contents are currently the same as you’d get when exporting as `*.nml`, but the vision is to split the skeleton from skeleton independent information in the future)
* several `*.seg.sz` files containing segmentation overlay cubes which are loaded at higher priority than files from disk and saved when cubes got edited  
the filenames consist of: the experiment name, '\_', the magnification, 'x' 'y' and 'z' with their respective cubes coordinates  
e.g. `2012-03-07_AreaX14_mag1` `_` `mag1` `x41` `y40` `z22` `.seg.sz`  
You can generate these by dumping the in-memory representation of a [snappy](https://github.com/google/snappy)-compressed cube into a file using a snappy library binding or a tool like [snzip](https://github.com/kubo/snzip) which does so with its `snappy-in-java` format. 
* A file `mergelist.txt` containing information about objects which span multiple overlay ids with the format specified below
* Several `*.xyz` files containing vertices, colors and indices to define a *point cloud*. The filename usually consists only of the tree id to which the point cloud belongs. Otherwise the point cloud will be associated to a newly created tree. The format is specified [below](https://github.com/knossos-project/knossos/wiki/Annotation-Files/_edit#point-cloud-xyz).

###Merge list

The merge list is used to group supervoxels (groups of voxels with the same unique ID) into objects and assign information to them. 
It’s just a text file where each object occupies 4 lines. 
```
Object = Object_ID, ToDo_flag, Immutability_flag, Supervoxel_IDs, '\n', Position, [' ', Color], '\n', Category, '\n', Comment, '\n';

Object_ID = uint64, ' ';
ToDo_flag = Immutability_flag = (0|1), ' ';
Supervoxel_IDs = uint64, {' ', uint64};
Position = int32, ' ', int32, ' ', int32;
Color = uint8, ' ', uint8, ' ', uint8;
Category = Comment = −'\n';
```
`Object_ID` is a unique identifier for the group of `Supervoxel_IDs`.  
`ToDo_flag` represents objects marked to be evaluated by the annotator.  
The `Immutability_flag` is used to represent if an object should persist in the list after it was merged by proofreaders (i. e. for later unmerging, usually all initial objects given to proofreaders are marked as immutable).  
`Position` are space-separated x, y and z voxel coordinates assigned to an object.  
`Color` is an optional space separated tuple of the red, green and blue components of a custom color.  
`Category` and `Comment` each occupy a line on their own – without any escape characters. 

Example: 
```
3150 1 1 5352 3297 3971 4104 2654 4153 4046 2257 3624 3150 4100
5333 5267 2880
mito
whatever one may want to add here
```
```
3151 1 0 2257 2654 2663 3018 3023 3029 3150 3294 3297 3298 3363
1024 2048 4096 16 25 222
neuron
proofread merge
```

### Point cloud (`.xyz`)
A point cloud is a collection of points, colors and indices. In KNOSSOS we represent it as triangle mesh. The filename usually consists only of the tree id to which the point cloud belongs. Otherwise the point cloud will be associated to a newly created tree.
The format is a simple space-separated variation of the text-based `.xyz` file format:
```
Version
Vertex_Count
Vertex, {Vertex}
Index, {Index}
```
```
Version = v., '\n';
Vertex_Count = int32, '\n'
Vertex = Position, [' ', Color], '\n';
Position = int32, ' ', int32, ' ', int32;
Color = float, ' ', float, ' ', float
Index = uint32, '\n'
```

`Version` is a version number for the file format. The current version number is: `v0`.  
`Position` are space-separated x, y and z voxel coordinates assigned to the vertex.  
`Color` is an optional space separated tuple of the red, green, blue and alpha components of a custom color.  
`Index` indexes into the vertices to define a triangle.  

Example: 
```
v0
3
0 0 0 1 0 0 1
100 0 0 1 0 0 1
50 50 0 1 0 0 1
0
1
2
```