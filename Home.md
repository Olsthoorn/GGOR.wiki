# Welcome to the GGOR wiki!

`GGOR` is a Dutch acronym for `Desired Groundwater and Surface-water Regime` (`DGSR`). Hence, I could have used `DGSR` as its name instead, but the `GGOR` acronym is between the ears of every hydrologist in the Netherlands, where it is used all the time and the basis for measures to manage groundwater for mainly agricultural purposes throughout the country, so that I decided to keep it.

The `doc` folder has a the technical background documentation in the document `GGOR-tool.lyx` and its `.pdf` file for this project. For the `LyX` format see [www.Lyx.org](https://www.lyx.org/). It's a free word processor that translates to TeX and very convenient when working with mathematical formulas and, contrary to Microsoft's World, it never crashes.

The implementation for the `GGOR` uses Python 3. The implementation is both analytical and numerical. The numerical implementation  makes use of USGS's groundwater code [MODFLOW-USG](https://www.usgs.gov/software/modflow-usg-unstructured-grid-version-modflow-simulating-groundwater-flow-and-tightly). Both implementation are in the folder `src` which has subfolders `analytic` and `numeric`.

## What it does
It simultaneously simulates the shallow groundwater in a cross section for each and every parcel in an area, which may contain thousands of such parcels. This yields the varying water table as a function of time of all these parcels and at the fluxes and flows at the same time. After the simulation, the characteristics of each individual parcel or for any subset of parcels or for all of them can be computed and visualized to characterize the region. The characteristics are the `GLG` (average low watertable), the `GHG` (the average high watertable), the `GVG` (the spring watertable). Other characteristics are the day to day water balance components which may be summarized to summer and winter averages or in any way desired.

The cross sections are numerically simulated in full detail, e.g. with 1 m wide computation cells. This detail is impossible to reach with a full 2 or 3d numerical model. That's why it simulates only cross sections, but it does so simultaneously.

The cross sections are also simulated analytically, hence without referring to any numerical grid. This is done for comparison and also because the analytical implementation can readily be implemented in `ARCGIS` or `QGIS`. It's completely written in Python, while the doc provides the mathematical background. The available analytical solutions are limited, so that there are analytical limitations to what can be achieved. The numerical approach is more versatile but is impossible to prove right without analytical comparison and more cumbersome to implement in a GIS as a stand-alone application.

So the results are the detailed and simultaneously simulated watertable and flows in the cross section of each and every parcel of a region. However, the direct spatial connection to the region is lost. It is nevertheless contained in the GIS database, which keeps the true coordinates, the area and the circumference of each parcel in the region, and which are used to back-transfer the results to the original region.
