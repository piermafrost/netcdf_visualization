# netcdf_visualization: User Guide

A small Python library to open, perform basic modifications (slice, average, ...), quickly plot and **interactively edit** gridded netCDF files.
This user guide was written with the help of Claude AI.

## Contents

1. [Overview](#1-overview)
2. [Opening a file: `load`](#2-opening-a-file-load-class)
3. [Dimensions and grid: `ncDimension`](#3-dimensions-and-grid-ncdimension-class)
4. [Variables: `ncGriddedVar`](#4-variables-ncgriddedvar-class)
5. [Operations on variables](#5-operations-on-variables)
6. [Plotting variables](#6-plotting-variables)
7. [Interactive editor: `shaedit` class](#7-interactive-editor-shaedit-class)
8. [Going further: modifying and saving data with command lines](#8-going-further-modifying-and-saving-data-with-command-lines)
9. [Known issues, workarounds and future improvements](#9-known-issues-workarounds-and-future-improvements)
10. [Auxialiary modules](#10-auxialiary-modules)

---


## 1. Overview

### Required packages

The library needs `numpy`, `matplotlib` and `netCDF4`.
The editor needs an interactive matplotlib backend (such as `macosx`, `qtagg` or `tkagg`). In Jupyter, use `%matplotlib widget` (requires `ipympl`) or run from a terminal.

### Main contents

| File | Content |
|---|---|
| `netcdf_visualization.py` | Classes `load`, `ncDimension`, `ncGriddedVar`, `shaedit` |
| `geographic_functions.py` | Grid-cell areas, great-circle distance |
| `graphic_functions.py` | Longitude/latitude tick labels |

### Practical use

This library was designed for quick visualisation of netCDF data, inspired from Ferret syntax:
`shade`, `fill`, `contour` and `plot` fonctions for plotting, automatic coordinates on axes (with longitude/latitude identification),
automatic creation of new windows (controlled by the `overlay` statment), etc.  
The second main goal of this library is to provide an interactive graphic editor of **2D variables** (e.g., land-sea mask, topography, ...) of netCDF files.

The examples in this guide assume a file "model\_output.nc" containing `tas(time, lat, lon)` in K, `oro(lat, lon)` in m and `lsm(lat, lon)` dimensionless (units: '-').

##### Start with

```python
import netcdf_visualization as nv
```

##### Open and close netCDF files

```python
ds = nv.load("model_output.nc")              # read-only by default (mode='r')
print(ds)                                    # show information about dimensions and variables
ds.close()
```

After the `close()` statement, `ds` still exists, with all the metadata, but raw data (field arrays) can no longer be accessed (e.g., for plotting), nor can it be modified (if `mode='r+'` was chosen).

##### Data access

```python
ds = nv.load("model_output.nc")

tas = ds["tas"]                              # access the `ncGriddedVar` "tas"
tas.getValue()                               # return the raw numpy-array of data
tas[0, :, :]                                 # by index      |
tas[0, -30.:30., :]                          # by coordinate | > both returns `ncGriddedVar` objects
```

##### Computation

```python
tas.mean("time"); tas.mean(["lat", "lon"]); tas.sum("time")
tas[0, :, :].integrate(); tas.max(); tas.min("time")
-273.15 + tas                                # scalar number first
tas_var = (-tas.mean().getValue() + tas)**2  # field of squared deviation to the mean
```

##### Plot

```python
tas.mean("time").shade(cmap="viridis")       # time-mean map
tas.mean(["lat", "lon"]).plot()              # area-weighted global mean against time
tas0 = 
tas[0,:,:].mean("lon"]).plot()               # latitudinal profile of the zonal mean of the first time step
ds["oro"].fill(clim=(0, 5000), show=False)   # |
ds["lsm"].contour(o=True, levels=(0.5,))     # | filled plot of orography with contour of lsm=0.5 superimposed
```

##### Interactive graphic editing

Since it is not possible to create new netCDF files with this library, it is recommanded to work on copies of netCDF files before editing them.

In a terminal:
```shell
cp model_output.nc model_output_copy.nc
```

Then, in a Python console or script:
```python
ds = nv.load("model_output_copy.nc", mode="r+")
ds.shaedit(invert_axis='y')                  # navigate between 2D variables ("oro" and "lsm"), select cells, change values, click SAVE
ds.close()                                   # use "invert_axis" for reversed dimensions (e.g., latitude going from north to south)
```

Alternatively:
```python
ds = nv.load("model_output_copy.nc", mode="r+")
shaedit(ds["oro"], ds["lsm"])
ds.close()
```

## 2. Opening a file: `load` class

```python
ds = nv.load(filename, mode="r", **kwargs)
```

| `mode` | Meaning |
|---|---|
| `"r"` | Read-only (default) |
| `"r+"` | Read and write. **Changes the original file** |

Other modes raise a `ValueError`; `load` cannot create a file. Additional keyword arguments go to `netCDF4.Dataset`.

The program will try to get detailed information about physical dimensions (position and bounds of each grid cell)
and cell areas of the horizontal part of the grid.
The program will also firstly assume a longitude-latitude coordinates system, with information about the datum
(Earth ellipsoid parameters). Failure to get this information will be notified as warning messages, without stopping
the process of loading data. As the case may be, the program will assume a default Ellipsoid datum (WGS84), or
assume Euclidian horizontal coordinates if longitude and latitude cannot be identified. The main difference between
ellipsoidal and euclidian being how the weighting of the cells (i.e., cell areas) is computed (if no information
about cell areas is found in the netCDF file).

### Useful members:

| Member | Content |
|---|---|
| `ds["name"]` or `ds.variables["name"]` | A variable (`ncGriddedVar`) |
| `ds.dimensions["name"]` | A dimension (`ncDimension`) |
| `ds.Grid_area`, `ds.Grid_area_units` | Cell areas, shape `(lat, lon)`, and their units |
| `ds.Earth_model` | Ellipsoid parameters used for the areas |
| `ds.filepath`, `ds.mode`, `ds.file_format`, `ds.history`, ... | File metadata (`history` only if present) |
| `ds.create_new_var(var)` | Add a variable to the file (section 8) |
| `ds.shaedit(...)` | Edit all 2D variables (section 9) |
| `ds.close()` | Close the file. Always do this after writing |

Notes: `load` cannot be used in a `with` statement. Variables inside netCDF groups are not wrapped.


## 3. Dimensions and grid: `ncDimension` class

| Attribute | Content |
|---|---|
| `name`, `size`, `units` | Basic description |
| `positions` | Coordinate values (cell centres) |
| `bounds` | Cell boundaries, shape `(size, 2)` |
| `bounds_1D` | Cell edges, shape `(size + 1,)` |
| `axis` | `'X'`, `'Y'`, `'Z'`, `'T'` or `''`. Controls the orientation of plots |
| `positive` | `'up'` or `'down'`. Also affects the orientation of the plots |

Time values are kept as raw numbers. Calendars are not decoded.

### Generation of dimensions by the `load` procedures

When opening a netCDF file with `load`, the procedure will look for "dimensions" of the netCDF files.
NetCDF "variables" that have the same name than a "dimension" will be used as `position` attribute of the `ncDimension` objects.
If no variable is found, the procedure will assume a `1,...,N` array and notify it with a warning message.

The `load` procedure also tries to get the attribute `axis` of the netCDF *dimension* and the attribute `positive` of the corresponding netCDF *variable*.
That last attribute is then passed to the `ncDimension` object. Both attributes determines the orientation of plots.

Finally, the procedure will look for a variable named `area`, `cell_area`, `grid_area`, `grid_cell_area`.
This variable must be 2D variable, and is expected to correspond to the horizontal dimensions.
If no cell area information is found but longitude and latitude are identified, `cell area` will be recomputed according to the Earth model (see below).

### Longitude and latitude detection

The automatic detection of longitude and latitude is based on the **dimension name** (case-insensitive), then on units:

| | Accepted names | Accepted units (examples) |
|---|---|---|
| Longitude | `lon`, `longi`, `longitude`, `nlon` | `degrees_east`, `degree_e`, `deg`, `°` |
| Latitude | `lat`, `lati`, `latitude`, `nlat` | `degrees_north`, `degree_n`, `deg`, `°` |

The unit comparison is case-sensitive, with units in lower case.
Dimensions called `x`, `y`, `rlon` or `nav_lat` are not recognised.
Curvilinear grids with 2D coordinates (usually `nav_lon(y, x)` and `nav_lat(y, x)`, common for oceanic grids of climate models)
are therefore plotted against cell index, and their averages are not area-weighted, unless a `cell area` variable was identified.

### Cell boundaries

For any dimension `dim` of a netCDF file, the `load` procedure looks for a variable named `dim_boundaries`, `dim_boundary`, `dim_bounds`, `dim_bound`, `dim_bnds` or `dim_bnd`.
The CF `bounds` attribute is ignored. If none is found, boundaries are placed at mid-points.

**Boundaries matter**: they are the weights used by `mean` and `integrate` if no `cell area` variable is found.
With `time_bnds` present, monthly data are weighted by month length.

For a recognised grid, latitude edges are limited to ±90° and longitude edges are adjusted to span exactly 360°.
This is only appropriate for global grids, and may generates unwanted behavior for regional grids (issue 9.2).

### Earth model

This library is designed for data on **Earth** coordinates, or abstract euclidian coordinates.
The global attribute `earth_model = "spherical"` selects a sphere of radius 6 371 007.2 m. In every other case WGS84 is used.
There is no option for another planet, like Mars. For example, `Grid_area` and integrals use Earth's size, so rescale them or supply your own areas.
Area-weighted means depend only on relative areas and are much less affected, although no other ellipsoid datum can be used.


## 4. Variables: `ncGriddedVar` class

| Member | Content |
|---|---|
| `getValue()` | The data, as a numpy masked array |
| `name`, `units`, `datatype`, `shape`, `ndim` | Basic description |
| `dimensions` | Tuple of `ncDimension` objects |
| `long_name`, `standard_name`, `title` | Present only if defined in the file |

Data are read from disk at each access. **Every slice first reads the whole variable**, so large files are slow and memory-hungry.
Extract the period or region you need beforehand (for example with `ncks` or `cdo`).

### Slicing

Provide one index per dimension. The result is a new `ncGriddedVar`.

```python
tas[0, :, :]             # first time step
tas[-1, :, :]            # last time step
tas[:, 10:20, 5]         # by index, stop excluded, as in numpy
tas[0, ::2, :]           # with a step
```

**Slicing by coordinate.** If a bound of the slice is a `float`, it is read as a physical position:

```python
tas[0, -30.0:30.0, :]    # latitudes, in degrees
tas[0, -30:30, :]        # integers: these are INDICES, not degrees
```

A warning confirms that the physical interpretation is in use. Keep these limits in mind:

- A step is ignored.
- A range matching no cell, or only one, raises an `IndexError`.
- A single float (`tas[0, 5.0, :]`) is not accepted.

Not supported: `tas[0]` on a multi-dimensional variable, `...`, index lists, boolean masks and numpy integers (convert with `int(i)`).
For anything complex, working directly on the data array is needed: `tas.getValue()[...]`.


## 5. Operations on variables

### On single variables: averages, sums, integrals and extrema

All these methods take `dim`: a dimension name, an index, a list of either, or nothing for all dimensions.
They return an `ncGriddedVar`, even if the result is a scalar; use `.getValue()` to obtain numbers.

```python
tas.mean("time")                        # map
tas.mean(["lat", "lon"])                # time series
tas.mean().getValue()                   # single number
```

| Method | Computes | Weighted? |
|---|---|---|
| `mean(dim)` | Average over unmasked cells | Yes: cell area for lat/lon, cell width for other dimensions |
| `sum(dim)` | Plain sum of values | No |
| `integrate(dim)` | Sum of value × cell area or width | Yes |
| `max(dim)`, `min(dim)` | Extrema | No |

- Average latitude and longitude **in the same call**: `mean(["lat", "lon"])`. `mean("lon").mean("lat")` raises an `AxisError`.
- A misspelt dimension name only prints a warning, and the variable is returned without averaging.
- **Only use `integrate` over all the dimensions of the variable at once.** A partial integral is also multiplied by the cell sizes of the dimensions that remain (issue 9.3). For one time step of a flux in W m⁻², `flux[0, :, :].integrate()` gives W, with units written as `'W m-2 m2'`.
- `integrate` over time uses the file's time units (often days), and appends the full string, such as `days since 2000-01-01`, to the units.

### On two variables (or scalars): arithmetic operations and comparison

Between two variables: `+`, `-`, `*`, `/`, `**`. Both must have equal dimensions (name, units, size and values). `+` and `-` also require identical unit strings.

```python
diff = tas[1, :, :] - tas[0, :, :]
diff.name                 # 'tas_minus_tas'
```

Operation that reduces the number of dimensions (e.g., `mean()`) will not left degenerate (size-1) dimensions,
and no broadcasting is not implemented (`tas - tas.mean("time")` fails).

Because of how the "left" and "right" operations are executed (e.g., `__add__` vs `__radd__`), for operations involving a number (scalar),
**the number must come first** (except for powers):

| Works | Fails |
|---|---|
| `-273.15 + tas` | `tas - 273.15` |
| `2 * tas` | `tas * 2` |
| `0.5 * tas` | `tas / 2` |
| `10 - tas` | `-tas` |
| `tas ** 2` | |
| `tas ** -1` | `1 / tas` |
| | `2 ** tas` |

Division by zero gives masked cells.
Units are meant to be indicative, they are concatenated as text and never simplified (`'K K'`, `'K/K'`).
Scalar operations are treated as if they don't change the units, except for powers
(i.e., scalars are assumed dimensionless for multiplication/division and assumed to have the same units than the variable for addition/subtraction).

`a == b` returns a single `True` or `False`, comparing units, dimensions and all values.


## 6. Plotting variables

| Method | Data | Matplotlib function |
|---|---|---|
| `plot()` | 1D | `plot` |
| `shade()` | 2D, one colour per cell | `pcolormesh` |
| `fill()` | 2D, filled contours | `contourf` |
| `contour()` | 2D, contour lines | `contour` |

Dimensions of size 1 are ignored when counting. If the number of dimensions is wrong, a message is printed and nothing is drawn.

### Common arguments

| Argument | Default | Effect |
|---|---|---|
| `fig`, `ax` | `None` | Where to draw. By default a new figure is created |
| `overlay` or `o` | `False` | Draw on the current axes |
| `show` or `s` | `True` | Call `plt.show()` immediately. Use `False` to combine or save plots |
| `title` | `True` | `False` for none, or your own text |
| `cbar` | `True` (`False` for `contour`) | Draw a colour bar labelled with the units (2D only) |
| `cax` | `None` | Axes for the colour bar (2D only) |
| `clim` | `None` | `(min, max)`, or `'c'` for a range centred on zero (2D only) |

All other arguments (`cmap`, `color`, `levels`, `linewidths`, ...) go to matplotlib.

The automatic title is the first available of `title`, `long_name`, `standard_name` and `name`. Units are added to it when there is no colour bar, including when you supply the text.

### Examples

```python
from matplotlib import pyplot as plt

# Difference map, with a diverging colour map centred on zero
(ds["tas"][1, :, :] - ds["tas"][0, :, :]).shade(clim="c", cmap="RdBu_r")

# Shading with contours on top
tas = tas[0, :, :]
tas.shade(show=False)
tas.contour(overlay=True, colors="k", linewidths=0.5, title="Surface temperature")

# 10 intervals between 250 and 300
tas.fill(levels=10, clim=(250, 300))

# Two panels, saved to a file
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
tas[0, :, :].shade(ax=axes[0], show=False, title="First")
tas[-1, :, :].shade(ax=axes[1], show=False, title="Last")
fig.savefig("maps.png", dpi=200)
```

With `fill` and `contour`, `clim` is converted into levels: 15 intervals by default, or `levels` intervals if it is an integer.
A list of levels combined with `clim` is overridden, so give one or the other.

### Axis orientation

Latitude and vertical (`axis = 'Z'`) dimensions are drawn on the vertical axis, longitude and time (`axis = 'T'`) on the horizontal one. A latitude profile is therefore drawn with latitude upwards. This relies on the `axis` attribute in the file, except for longitude and latitude, which are set automatically. You can set it yourself after loading:

```python
ds.dimensions["depth"].axis = "Z"
```

Axis names are not drawn, and there are no map projections or coastlines. To add labels, use `show=False` followed by `plt.gca().set_xlabel(...)`.


## 7. Interactive graphic editor: `shaedit`

`shaedit` displays 2D fields and lets you select cells and change their values. Typical uses are land-sea masks, topography, bathymetry and other model boundary conditions.
The 2D variable is drawn with **cell indices** as axes, not physical coordinates, to ensure fast graphic-to-data conversion.

### Usage:

```python
ds["oro"].shaedit()            # One variable with exactly two dimensions larger than 1
ds.shaedit()                   # All 2D variables with the same shape as the first one found
nv.shaedit(var1, var2, ...)    # "var*" can be `ncGriddedVar`, `netCDF4.Variable` or numpy arrays
```

Although not designed for it, one can still edit higher dimensions variables as follow:
```python
level = ds["tas"][0, :, :]
nv.shaedit(level)
```

Edit and save one time step or level at a time: saving two slices of the same variable makes the second overwrite the first.

### Details of `shaedit` arguments

| Argument | Effect |
|---|---|
| `fig`, `ax`, `cax` | Existing matplotlib objects. `invert_axis` is ignored if `ax` is given |
| `cmap`, `clim=(min, max)` | Initial colours, for the first variable |
| `invert_axis` | `'x'`, `'y'` or `'both'`. Use `'y'` if latitudes run north to south |
| `show` | `False` to delay display |
| `exclude` | Only available with `ds.shaedit()` call. Listed variables will be excluded from the editor |

When calling `nv.shaedit(...)` directly in a non-blocking session, keep the result (`ed = nv.shaedit(...)`), otherwise the buttons may stop responding.

### Editing, step by step

1. **Select a variable** when editing several variables, with `NEXT VAR` and `PREV VAR` buttons. 
2. **Choose a selection tool.**
   - *rectangle*: drag across the cells for a rectangular selection.
   - *polygon*: click each corner, then the first one again to close the polygon selection. Hit "escape" to make the polygon disappear (the selection remains).
   - *lasso*: same oa *polygon* with freehand drawing.
   - *click on value*: selects **every** cell of the map with exactly the value of the cell cliked on. Useful for categorical variables, such as basin maps.

   Polygon and lasso take the cells whose centre is inside the outline. Rectangle takes all the cell intercepted by the rectangle.
3. **Select cells.** They are highlighted. Selections accumulate; switch to `unselect` to remove some, or use `clear selection`.
4. **Choose which cells to change**: `unmasked data` (default), `masked data`, or `both`.
5. **Choose how**:

   | Mode | Result | Example |
   |---|---|---|
   | `absolute` | New value | `0` sets cells to 0 |
   | `delta` | Current value + number | `-100` lowers by 100 |
   | `%` | Number % **of** the current value | `110` increases by 10 %; `10` divides by 10 |

   Masked cells only accept `absolute`.
6. **Click `replace selection`.** The value box appears.
7. **Type a value and press Enter.** To mask cells, type `mask` (or `nan`, `fill`, `fillvalue`). The map is updated as a preview. Typing another value replaces the preview and does not add to it.
8. **Click `confirm` or `cancel`.** Both clear the selection.
9. **Click `SAVE`** to write to the file. Until then, edits exist only in memory. It writes **all** the variables in the list, not just the one displayed.

After saving, call `ds.close()` to make sure that everything is written to disk.

Do not change the selection between steps 5 and 7: the `cancel`, `delta` and `%` operations rely on the cells selected when `replace selection` was clicked.

Pan and zoom with the matplotlib toolbar, works on the main panel and on the colorbar panel. `reset axis` restores the initial (full) map and colorbar.

TIP: A selection can be made on one variable (e.g., "lsm") to modify **another variable** (e.g., "oro").
To do so, simply switch variable (`NEXT VAR`/`PREV VAR`) between steps 3 and 4.

### Creating a variable

`CREATE NEW VAR` starts from zeros, but keeps the current mask; `DUPLICATE VAR` copy the current field.
Enter a name, choose `int` (int32), `float` (float32) or `double` (float64), and click `CONFIRM`.

- The variable is written to the file as soon as you click `CONFIRM`, before any `SAVE`.
- This requires `mode="r+"`.
- With an empty name, `new_var_N` is used.

### Colours

Type `min, max` in `adjust colorbar`, or a matplotlib name in `colormap`, then press Enter.
Note: these boxes are not refreshed when you change variable.

### Numpy arrays

The editor works on copies. `SAVE` copies the edits into your original arrays; you can also read them from the object:

```python
ed = nv.shaedit(my_array)
edited = ed.arrays[0]
```

Masks are lost when saving to a plain numpy array, so use `ed.arrays` in that case.


## 8. Going further: modifying and saving data with command lines

This library is primarily meant for quick viewing with plotting commands and for graphic data editing with `shaedit`.
Nonetheless, it can be use to handle, modify and save data.
To do so, open netCDF files with `mode="r+"` in `load`. In that mode, and unlike with `shaedit`, **there is no undo**, unless data are transferred to a local copies or views (see examples hereafter).

### Creating a dimension

```python
import numpy as np
depth = nv.ncDimension("depth", positions=np.array([5., 50., 500.]),
                       units="m", axis="Z", positive="down")
```

Provide at least one of `positions`, `bounds` or `bounds_1D`; the others are derived.

### Creating a variable

From an existing variable (same dimensions):

```python
tas_degC = nv.ncGriddedVar("tas_degC", replicate_var=tas, units="degC",
                           value=tas.getValue() - 273.15)
```

From scratch, giving everything explicitly:

```python
import numpy as np
x = nv.ncDimension("x", positions=np.arange(3.), units="m")
v = nv.ncGriddedVar("v", value=np.ma.array([1., 2., 3.]), dimensions=(x,),
                    shape=(3,), units="K", datatype="f4")
```

Use a **masked array** for `value`: `mean` fails on a plain numpy array.

### Changing values

```python
ds = nv.load("copy.nc", mode="r+")

ds["oro"][10:12, 5:8] = 0.0           # written to the file directly

first = ds["tas"][0, :, :]            # a slice lives in memory
first[0, 0] = 280.0                   # the file is not changed yet
first.save_in_file()                  # now it is

ds.close()
```

`save_in_file()` on a slice rewrites the **whole parent variable** as it was when the slice was made. If you changed the variable elsewhere in the meantime, those changes are lost: save one slice before creating the next.

### Adding a variable

```python
diff = ds["tas"][1, :, :] - ds["tas"][0, :, :]
diff.name = "tas_diff"                # must not exist in the file
diff.add_to_dataset()

tmean = ds["tas"].mean("time")
tmean.name = "tas_mean"
tmean.add_to_dataset(ds)              # ds is required after mean, sum, etc.
```

- The variable's dimensions must be identical to those of the file, so a regional subset cannot be added.
- If the name already exists, a message is printed and nothing is written.
- Only `name`, `units`, `standard_name` and `long_name` are copied as attributes, plus the fill value.


## 9. Known issues, workarounds and future improvements

Identified by Claude AI. These issues are currently left for future improvements.

### Wrong results without an error

**9.1. Size-1 dimensions have wrong boundaries.**
Without a boundary variable, a dimension with a single value *p* gets the boundaries (2*p*, 0). If *p* = 0, `mean()` over it returns NaN or masked values and `integrate()` returns 0. If *p* > 0, `mean()` is correct but `integrate()` is wrong and negative.
*Workaround:* remove the dimension first: `tas[0, :, :].mean()`.

**9.2. Regional grids are stretched to 360° of longitude.**
A grid covering 10° W to 30° E gets longitude edges from −170° to 190°: the first and last columns become huge in `shade()`, and dominate averages and integrals.
*Workaround:* use `fill()` for plots, and compute weights yourself for averages:

```python
import numpy as np
data = tas.getValue()                                  # (time, lat, lon)
lat = ds.dimensions["lat"].positions
weights = np.cos(np.deg2rad(lat))[None, :, None] * np.ones(data.shape)
regional_mean = np.ma.average(data, axis=(1, 2), weights=weights)
```

This assumes regular spacing. Subsets made by slicing a *global* file inside the library are not affected.

**9.3. Partial integrals are multiplied by the size of the remaining dimensions.**
On `(time, lat, lon)` data with 30-day steps, `integrate(["lat", "lon"])` returns 30 times the correct value at each time step. `integrate("time")` returns values multiplied by the cell area. The units do not show it. `mean` is not affected.
*Workaround:* reduce the variable to the dimensions to integrate, or use numpy for a time series:

```python
total = (flux.getValue() * ds.Grid_area[None, :, :]).sum(axis=(1, 2))   # (time, lat, lon)
```

### Errors and missing features

**9.4. Averages fail when only one horizontal dimension is available.**
`mean` and `integrate` raise an `AxisError` for files with latitude but no longitude (zonal means), and for sections such as `tas[0, :, 3]` or `tas.mean("lon")`.
*Workaround:* average both dimensions together, or use `numpy.ma.average` with cosine-latitude weights.

### Future directions for improvements:

* Correct the integration issues
* Smarter data-access handling, so that the entire field of data is not read from file, if unnecessary.
* Implement a mode without units checking
* Implement a "regional grid" mode
* Coordinates slicing with steps and single values


## 10. Auxiliary modules

These functions can be used on their own.

```python
from geographic_functions import cell_area, great_circle_distance
from graphic_functions import geographic_ticks
```

| Function | Purpose |
|---|---|
| `cell_area(lon0, lat0, lon1, lat1, a, ecc=0)` | Areas of longitude–latitude cells, shape `(nlon, nlat)`. Edges in degrees, `a` = semi-major axis, `ecc` = eccentricity (0 = sphere) |
| `great_circle_distance(lon0, lat0, lon1, lat1)` | Distance in metres on a spherical Earth, input in degrees |
| `authalic_latitude(phi, ecc)`, `conformal_latitude(phi, ecc)` | Auxiliary latitudes, in radians |
| `authalic_radius(a, ecc)` | Radius of the sphere with the same area |
| `geographic_ticks(ax=None, axis='both')` | Tick labels such as `30°N`, `60°W` |

`cell_area` accepts any radius, so it can provide areas for another planet. For a sphere of Mars' mean radius:

```python
lon_bounds = ds.dimensions["lon"].bounds
lat_bounds = ds.dimensions["lat"].bounds
area_m2 = cell_area(lon_bounds[:, 0], lat_bounds[:, 0],
                    lon_bounds[:, 1], lat_bounds[:, 1], 3389.5e3).T   # (lat, lon)
ds["tas"].Grid_area = area_m2
```

