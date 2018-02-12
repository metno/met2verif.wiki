Initializing a file
-------------------

Initializing the file sets up the locations (their latitude, longitude, and elevation) as well as forecast leadtimes. After initialization, the file will be empty since there are no forecast initialization times added yet.

The location file contains the station id and lat/lon/elev information. Two input formats are supported, the this is auto-detected when opening the file. The standard KDVH metadata format can be used. Alternatively, the following format is also recognized:

.. code-block:: bash

   18700 lat=60 lon=10 elev=30
   4460 lat=61 lon=11 elev=100

To initialize a file a command-like the following can be used:

.. code-block:: bash

   met2verif init -lt 0:66 -l locations.txt -o data.nc -u degrees

This creates a file with forecast leadtimes 0 through 66 (hours). The locations.txt file must contain the location metadata and the file is written to data.nc.

To add a standard name and units (optional) use -s and u respectively.