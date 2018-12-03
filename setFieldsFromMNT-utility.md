###  Description
set the permeability field by performing bilinear interpolation using 
MNT file which should be in the form :

    x1 y1 z1
    x2 y1 z2
    ...
    xn y1 zn
    x1 y2 zn1
    x2 y2 zn2
    ...
    xn zm z(nXm)
__
with x sorted in ascending order.

### Usage
`setFieldsFromMNT -file MNTfile -field field_to_initialize -offset offset_value`

### Options
`-file` : **required** to specificy the MNT file used for bi-linear interpolation

`-field` : **required** to specificy the field to interpolate

`-folder` : **optional** <_constant_> to specify the folder containing fields.

`-offset` : **optional** <_0_> to add an offset to the interpolated value

### Restrictions

- the interpolated field should be a **volScalarField** 
