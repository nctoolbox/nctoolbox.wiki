### Q: Why nctoolbox?

### A: nctoolbox can access many common data model datasets...

    nc = ncdataset('localfile.nc')   % NetCDF file
    nc = ncdataset('localfile.grb')  % GRIB file
    nc = ncdataset('localfile.grb2') % GRIB2 file
    nc = ncdataset('http://geoport.whoi.edu/thredds/dodsC/coawst_2_2/fmrc/coawst_2_2_best.ncd') % DAP URL
    nc = ncdataset('http://www.mbari.org/staff/brian/pub/m1_pco2.nc') % NetCDF URL

### ... and it is simple to use

    nc = ncdataset('http://www.mbari.org/staff/brian/pub/m1_pco2.nc')
    p = nc.data('pco2')
    t = nc.data('time_d')
    plot(t, p)
    datetick('x')
    set(gca, 'XLim', datenum(['2005-01-01'; '2008-01-01']))

###Q: Why is nctoolbox READ-ONLY?

###A: The Matlab API is okay for writing.

In short, Matlab already has built-in support for writing HDF, HDF5, and NetCDF files. For reading, although Matlab now supports OPeNDAP, it doesn't take advantage of CF Conventions if they exist, which makes it harder to access standardized datasets.   *nctoolbox* greatly simplifies data access by providing a very simple and intuitive API. Here's a brief synopsis of the differences:

<table>
    <tr>
        <td/><td>NCTOOLBOX</td><td>Matlab built-in APIs</td>
    </tr>
        <tr>
        <td>Read local files</td><td>YES</td><td>YES</td>
    </tr>
<tr>
        <td>Read files on a web server</td><td>YES</td><td>NO</td>
    </tr>
<tr>
        <td>Read OpenDAP URLs</td><td>YES</td><td>YES</td>
    </tr>
<tr>
        <td>Use the same API to read different types of data formats?</td><td>YES</td><td>NO</td>
    </tr>
<tr>
        <td>Easy to understand</td><td>YES</td><td>http://www.mathworks.com/help/techdoc/ref/netcdf.getatt.html </td>
    </tr>
<tr>
        <td>Write HDF, HDF5, and NetCDF files</td><td>NO</td><td>YES</td>
    </tr>
</table>

Code Comparison - Reading variable names from a local NetCDF file:

**Matlab built-in NetCDF API**

    ncid = netcdf.open('m1_pco2.nc', 'NC_NOWRITE');
    [numdims, numvars, numglobalatts, unlimdimID] = netcdf.inq(ncid);
    varnames = {};
    for i = 0:(numvars - 1)
        [varnames{i + 1, 1}, xtype, dimids, numatts] = netcdf.inqVar(ncid,i);
    end

**nctoolbox**

    ds = ncdataset('m1_pco2.nc');
    varnames = ds.variables;