# Coordinates of the center of the modeling domain area
UTM: 518619.00 m E, 4426302.00 m N, zone 29 S (north hemisphere)

lat:  39.986684°
lon:  -8.781918°

Porto:
> lat:  41.218163°, lon:  -8.567008°

A3:
> lat:  38.743236°, lon:  -9.172996°

# WPS (namelist.wps)


```
&share
 wrf_core = 'ARW',
 max_dom = 3,
 start_date = '2017-09-01_00:00:00','2017-09-01_00:00:00', '2017-09-01_00:00:00',
 end_date   = '2017-10-01_00:00:00','2017-10-01_00:00:00', '2017-10-01_00:00:00',
 interval_seconds = 21600
 io_form_geogrid = 2,
/

&geogrid
 parent_id         =   1,   1,  1,         ! two diferent modeling domain areas
 parent_grid_ratio =   1,   5,  5,         ! 3 km of spatial resolution
 i_parent_start    =   1,  22, 20,
 j_parent_start    =   1,  46, 25,
 e_we              =  50,  51, 51,
 e_sn              =  80,  51, 51,
!
 !!!!!!!!!!!!!!!!!!!!!!!!!!!! IMPORTANT NOTE !!!!!!!!!!!!!!!!!!!!!!!!!!!!
 ! The default datasets used to produce the MAXSNOALB and ALBEDO12M
 ! fields have changed in WPS v4.0. These fields are now interpolated
 ! from MODIS-based datasets.
 !
 ! To match the output given by the default namelist.wps in WPS v3.9.1,
 ! the following setting for geog_data_res may be used:
 !
 ! geog_data_res = 'maxsnowalb_ncep+albedo_ncep+default', 'maxsnowalb_ncep+albedo_ncep+default',
 !
 !!!!!!!!!!!!!!!!!!!!!!!!!!!! IMPORTANT NOTE !!!!!!!!!!!!!!!!!!!!!!!!!!!!

 geog_data_res = 'maxsnowalb_ncep+albedo_ncep+default', 'maxsnowalb_ncep+albedo_ncep+default',
 dx = 15000,
 dy = 15000,
 map_proj = 'lambert',
 ref_lat   =  39.99,
 ref_lon   = -8.78,
 truelat1  =  45.0,
 truelat2  =  30.0,
 stand_lon = -8.78,
 geog_data_path = '/scr2/alejandro/WRF/DATA/GEOG/'
/

&ungrib
 out_format = 'WPS',
 prefix = 'FILE',
/

&metgrid
 fg_name = 'FILE'
 io_form_metgrid = 2,
/
```
* To see the area modeling domain, write `ncl util/plotgrids_new.ncl`.
* Link inside WPS directory `ln -sf ../../DATA/LBC/NCEP_GDAS/gdas1.fnl0p25.201709* .`
* Ungrib the Global files downloaded from the `ds083.03`:
  * `./links_grib.csh gdas1.fnl*`
  * `./ungrib.exe`
* Run `metgrid.exe`. This program will horizontally interpolate the WRF Intermediate format (FILE: 2012-09-06_00) data into the grid define in the experiment design. We will see files named as `met_em.d01.<date>.nc`, `met_em.d02.<date>.nc`, `met_em.d03.<date>.nc`.

In the directory WRF, write:
* `ln -sf ../WPS/met_em.* .`
* Edit dates in namelist.input
* run `real.exe`.
* Before running, verify if somebody is using the noh1, write in the terminal `ssh noh1` then `top`. If nobody is using it, so we can run the WRF with the following code: `mpirun -np 16 -machinefile host_jano ./wrf.exe &`
* To verify if the WRF is running adequately, write `tail -f rsl.out.0000`.




