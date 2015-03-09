#ncgeovariable

is a subclass of [ncvariable](ncvariable) with more sophisticated capabilities. See [NctoolboxUtilityFunctions](NctoolboxUtilityFunctions) for some tools which make use of these enhanced capabilities.  The [_ncgeodataset_](ncgeodataset) class references _ncgeovariable_.


    >> nc = ncgeodataset('http://geoport.whoi.edu/thredds/dodsC/examples/bora_feb.nc');
    >> nc.variables     % list the variables
    >> gvar = nc.geovariable('salt')

    gvar = 

      4-D ncgeovariable array with properties:

           dataset: [1x1 ncgeodataset]
              name: 'salt'
              axes: {4x1 cell}
        attributes: {6x2 cell}


Get coordinate axes (NB this returns all the variable names, without the blanks as opposed to the ncvariable/ncdataset/cfdataset methods and properties):
 
    >> gvar.axes

    ans = 

    'lat_rho'
    'lon_rho'
    'ocean_time'
    's_rho'
 
Grab variable attribute value from specific key:
 

    >> gvar.attributes

    ans = 

        'long_name'      'averaged salinity'       
        'units'          '1'                       
        'time'           'ocean_time'              
        'coordinates'    'lat_rho lon_rho'         
        'field'          'salinity, scalar, series'
        '_FillValue'     [                       0]

    >> longname = gvar.attribute('long_name')

    ans =
    averaged salinity

You can see the size of the variable:

    >> size(gvar)

    ans = 
          8          20          60         160

>> The following returns data values from the geovariable object, using matlab index notation:

    >> salt = gvar.data(1:end, :, 1:50, 1:50);
 
The following returns the coordinate grid with standardized field names where appropriate (also `grid_interop` does the vertical coordinate conversions and time-to-matlab datenum convention conversion:

    >> grid = gvar.grid_interop(1:end, :, 1:50, 1:50)
    
    grid = 
 
     lat: [50x50 double]
     lon: [50x50 double]
    time: [8x1 double]
       z: [4-D double]

Now you have the information you need to do analysis, or make a plot, for example:

    >> pcolorjw(grid.lon,grid.lat,double(squeeze(salt(end,end,:,:)));

You will likely want to use the `grid_interop` method, but if for some reason you want to see the original variable names, or look at unconverted time values, you can also use the `grid` method:

    >> rawgrid = gvar.grid(1:end, :, 1:50, 1:50)

    rawgrid = 

       lat_rho: [50x50 double]
       lon_rho: [50x50 double]
    ocean_time: [8x1 double]
         s_rho: [20x1 double]


Subset on lat/lon values and time values or indices based on the fields in input structure:

    >>s.time=['12-Feb-2003' '16-Feb-2003']; % Can be omitted or s.t_index=[i1 i2]; can be used for subsetting time using indices
    >>s.t_stride=2; % Can be omitted
    >>s.lat=[43.7551   45.8778];
    >>s.lon=[11.4735   14.4367];
    >>s.h_stride=[2 2]; % Can be omitted
    >>s.z_index=[1 3]; % Can be omitted
    >>s.v_stride=2; % Can be omitted
    >>sub = gvar.geosubset(s); % Subset method


Get time (returned as datenum) or indices for time within window:
 
    >> time = gvar.timewindow(731623.5,731626.5) %args in datevec or datenum form.

     time = 

        index: [4x1 double]
         time: [4x1 double]



Get lat/lon indices within subset bounds. (If lat/lon are vectors, output is: `[minlat_ind maxlat_ind minlon_ind maxlon_ind]`.):
 
    [rowmin rowmax colmin colmax] = geoij(gvar, subsetstruct);
 
It may be useful to return to identify the time axis for a given geovariable.

To find the name of the netcdf variable that provides the time axis for geovariable use `gettimename`.
 
    >> name = gvar.gettimename()
 

To return the geovariable object representing the time axis for a given geovariable use `gettimevar`.
 
    >> t_gvar = gvar.gettimevar()
 