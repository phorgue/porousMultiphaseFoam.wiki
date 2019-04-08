Description
-----------

MNT file handler/reader with bilinear interpolation fonction for the porousMultiphaseFoam toolbox

Format
------

The class reads the file :

.. code::

    x1 y1 z11
    x2 y1 z21
    ...
    xn y1 zn1 
    x1 y2 z12
    x2 y2 z22
    ...
    xn y2 zn3
    x1 y3 z13
    ...
    xn ym znm

Usage
-----

In compatible solvers, the file name is specificied in **transportProperties** as

.. code::

  eventFile "path/to/the/MNTFile";

or 

.. code::

  eventFile path/to/the/MNTFile;


Restrictions
------------

The MNT file can be used in:

- **groundwaterFoam**

- **groundwater2DFoam**