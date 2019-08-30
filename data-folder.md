The data folder holds the input data used by the simulator. The input is split over two subfolders

* `meteo` for the meteo data.
Each meteo file is a text file which currently has a simple format consisting per line of a date the net precipitation on that date and the net evapotranspiration on that date, both specified in mm on that day.
There may be many meteo files in this folder. The correct one must be specfied in the python source.
* `spatial` which for the spatical data. There is one subfoler for each region or project.
The data are most often a save from a GIS which contains the GIS `shapefile` with the spatial data.
A GIS `shapefile` consists of several subfiles. Only the `DBASE` file of the, i.e. the one with `.dbf` extension is used. It is a large table with one record for each parcel. The data it contains per parcel, i.e. the fields, are specified in the dict  called `colDict` in the top of the module `ggor_tools.py`. This dict is a translation dictionary, which converts whatever header is in the `.dbf` file to corresponding name used in the Python code, in fact to the corresponding column of the `pandas.DataFrame` that the `.dbf` table is converted to after being read in. This avoids having to edit the code when labels are changed in GIS. This dictionary can be specified as a separate table that may be stored as a text file or directly as a dict in a Python file.
This folder may contain the data for many different regions. The one to simulate must be specified in the python source code.