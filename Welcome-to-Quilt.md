Quilt is a production-proven, high performance pattern generator that writes to hierarchical GDSII and Oasis files. The tool also works with the DOE system in [Variance](https://github.com/philstopford/Variance_GPL). It is available on Windows, macOS and Linux, running on top of .NET Core 3.1

Extensive documentation is available in the repository and available from the help menu when using the releases. 'Standalone' releases bundle all required libraries; other packages will require .NET Core 3.1 to be installed for the tool to launch (macOS is special here - those builds have the required code always integrated).

A quilt is an array of patterns. Each pattern consist of individual pattern elements. Each pattern in the quilt is unique. The quilt represents a factorial across all variations of the pattern elements that the user has configured. The patterns are placed in a uniform grid, with the interval in each axis coming from the largest pattern.

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/quilt_demo_3.png)

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/quilt_demo_4.png)

You can view input, as above, which show the individual components of each pattern element (color-coded) or the final result:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/quilt_demo_4_final.png)

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/quilt_demo_4_fill.png)

Quilt offers multiple primitives (box, L, T, X, U, and S) as well as text (for contact annotation, enabling electrical analysis in offline tools).

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/box_40x30_out.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/Lshape_out.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/Tshape_out.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/Xshape_out.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/Ushape_out.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/Sshape_out.png)

For each of X and Y, you can specify offsets, increments and steps. For patterns with more than one pattern element, you can specify relative positioning using the drop-down.

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/offset_worldOrigin.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/offset_relative.png)

The relative positioning system can also use subshapes' components within the reference pattern element, as shown below.

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/offset_relative_hmiddle.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/offset_relative_hright_vtop_subshape.png)

Rotation, including relative rotation, is available:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/rotation.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/relative_rotation.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/relative_rotation_2.png)

For relative rotation, the pivot point from the reference element can be used, if desired:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/relative_rotation_pivot_1.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/relative_rotation_pivot_2.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/relative_rotation_pivot_3.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/relative_rotation_pivot_4.png)

Pattern elements can also be flipped, and the reference position responds accordingly:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/flip_1.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/flip_2.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/flip_3.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/flip_4.png)


You can also configure arrays within the pattern element:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_1.png)

Array definitions can be referenced across pattern elements.

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_rel.png)

Arrays are built after any rotation of the element:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_2.png)

and can also be rotated themselves:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_3.png)

Relative array rotations can be defined, to non-array or array elements, with the ability to use the reference element's pivot point if desired:

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_rel_rot_1.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_rel_rot_2.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_rel_rot_3.png)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/array_rel_rot_4.png)

Navigating around the pattern, you can simply drag in the viewport, or type in specific X,Y or pattern number values. The output (to GDSII or Oasis) is hierarchical with the pattern view being fully consistent with the output to disk.

![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/patnum.PNG)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/hierarchical_oasis_2.PNG)
![](https://github.com/philstopford/Quilt_GPL/blob/master/Documentation/images/hierarchical_oasis_3.PNG)
