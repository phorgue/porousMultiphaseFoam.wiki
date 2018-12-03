###  Description
Initialize a given field y performing linear interpolation using 
values given as table **(x,y,value)**

The file should be a RectangularMatrix i.e. in the form : 

    N 3
    (
    (x1 y1 value1)
    (x2 y2 value2)
    ...
    (xN yN valueN)
    )

with N the number of given points.

### Usage
`setPermeabilityFieldFromXY -file inputFile_file -field fied_to_interpolate`

### Options
`-file` : **required** to specificy the MNT file used for bi-linear interpolation

`-field` : **required** to specificy the field to interpolate

`-folder` : **optional** <_constant_> to specify the folder containing fields.

`-offset` : **optional** <_0_> to add an offset to the interpolated value

### Restrictions

- The interpolated field should be a **volScalarField**. 

- Only **x** and **y** values of the cell position are used for interpolation.


`Return to porousMultiphaseFoam main page <Home>`__
