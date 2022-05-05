# Coordinates of the center of the modeling domain area
Two modeling domain projects for Porto and Lisbon. Each project has the follow features:

Porto:
> lat:  41.218163°, lon:  -8.567008°
d01: 9 km
d02: 3 km  

A3 (Lisbon):
> lat:  38.743236°, lon:  -9.172996°
d01: 9 km
d02: 3 km  

# WPS (namelist.wps)
The `namelist.wps` for Porto is:

```
&share
 wrf_core = 'ARW',
 max_dom = 2,
 start_date = '2017-08-30_00:00:00', '2017-08-30_00:00:00', '2017-08-30_00:00:00', '2017-08-30_00:00:00',
 end_date   = '2017-09-10_00:00:00', '2017-09-10_00:00:00', '2017-09-10_00:00:00', '2017-09-10_00:00:00',
 interval_seconds = 21600
 io_form_geogrid = 2,
/

&geogrid
 parent_id         =     0,     1,     1,     2,
 parent_grid_ratio =     1,     3,     5,     5,
 i_parent_start    =     1,    23,    52,    60,
 j_parent_start    =     1,    20,    60,    70,
 e_we              =    70,    79,   151,   151,
 e_sn              =    70,    79,   151,   151,
 geog_data_res     = '30s', '30s', '30s', '30s',
 dx = 9000,
 dy = 9000,
 map_proj = 'lambert',
 ref_lat   =  41.22,    ! Porto
 ref_lon   =  -8.57,    ! Porto
 truelat1  =  39.99,
 truelat2  =  39.99,
 stand_lon =  -8.78,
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

The `namelist.wps` for Lisboa is:

```
&share
 wrf_core = 'ARW',
 max_dom = 2,
 start_date = '2017-08-30_00:00:00', '2017-08-30_00:00:00', '2017-08-30_00:00:00', '2017-08-30_00:00:00',
 end_date   = '2017-09-10_00:00:00', '2017-09-10_00:00:00', '2017-09-10_00:00:00', '2017-09-10_00:00:00',
 interval_seconds = 21600
 io_form_geogrid = 2,
/

&geogrid
 parent_id         =     0,     1,     1,     2,
 parent_grid_ratio =     1,     3,     5,     5,
 i_parent_start    =     1,    26,    52,    60,
 j_parent_start    =     1,    23,    60,    70,
 e_we              =    70,    79,   151,   151,
 e_sn              =    70,    79,   151,   151,
 geog_data_res     = '30s', '30s', '30s', '30s',
 dx = 9000,
 dy = 9000,
 map_proj = 'lambert',
 ref_lat   =  38.74,
 ref_lon   =  -9.17,
 truelat1  =  39.99,
 truelat2  =  39.99,
 stand_lon =  -8.78,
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
* Link inside WPS directory `ln -sf $LBC/NCEP_GDAS/sep/gdas1.fnl0p25* .`
* Ungrib the Global files downloaded from the `ds083.03`:
  * `./link_grib.csh $LBC/NCEP_GDAS/sep/gdas1*`
  * `./ungrib.exe`
* Run `metgrid.exe`. This program will horizontally interpolate the WRF Intermediate format (FILE: 2012-09-06_00) data into the grid define in the experiment design. We will see files named as `met_em.d01.<date>.nc`, `met_em.d02.<date>.nc`, `met_em.d03.<date>.nc`.

In the directory WRF, write:
* `ln -sf ../des_files/met_em.d0* .`
* Edit dates in namelist.input

# WRF (namelist.input) Porto
The first run

```
 &time_control
 run_days                            = 0,
 run_hours                           = 0,
 run_minutes                         = 0,
 run_seconds                         = 0,
 start_year                          = 2017, 2017, 2017,
 start_month                         = 08,   08,   08,
 start_day                           = 30,   30,   30,
 start_hour                          = 00,   00,   00,
 end_year                            = 2017, 2017, 2017,
 end_month                           = 09,   09,   09,
 end_day                             = 06,   06,   06,
 end_hour                            = 00,   00,   00,
 interval_seconds                    = 21600
 input_from_file                     = .true.,.true.,.true.,
 history_interval                    = 60,  60,   60,
 frames_per_outfile                  = 24, 24, 24,
 history_outname                     = "/scr2/alejandro/WRF/sopro/wrfout_met/wrfout_d<domain>_<date>"
 restart                             = .false.,
 restart_interval                    = 8640,
 io_form_history                     = 2
 io_form_restart                     = 2
 io_form_input                       = 2
 io_form_boundary                    = 2
 /

 &domains
 time_step                           = 40,
 time_step_fract_num                 = 0,
 time_step_fract_den                 = 1,
 max_dom                             = 3,
 e_we                                = 50,    51,   51,
 e_sn                                = 80,    51,   51,
 e_vert                              = 35,    35,   35,
 p_top_requested                     = 5000,
 num_metgrid_levels                  = 32,
 num_metgrid_soil_levels             = 4,
 dx                                  = 15000, 3000,  3000,
 dy                                  = 15000, 3000,  3000,
 grid_id                             = 1,     2,     3,
 parent_id                           = 0,     1,     1,
 i_parent_start                      = 1,     22,    20,
 j_parent_start                      = 1,     46,    25,
 parent_grid_ratio                   = 1,     5,     5,
 parent_time_step_ratio              = 1,     5,     5,
 feedback                            = 0,
 smooth_option                       = 0
 /


 &physics
! physics_suite                       = 'CONUS'
 mp_physics                          =  3,     3,     3,     ! Hong, Dudhia and Chen
 cu_physics                          =  5,     0,     0,     ! Grell freitas only for D01
 ra_lw_physics                       =  1,     1,     1,
 ra_sw_physics                       =  4,     4,     4,
 bl_pbl_physics                      =  1,     1,     1,     ! Yonsei University
 sf_sfclay_physics                   =  1,     1,     1,
 sf_surface_physics                  =  2,     2,     2,     ! Noah
 radt                                = 15,     3,     3,     ! based on dx
 bldt                                = 0,     0,     0,
 cudt                                = 0,     0,     0,
 icloud                              = 1,
 num_land_cat                        = 21,
 num_soil_layers                     = 4,
 sf_urban_physics                    = 1,     1,     1,      ! Urban canopy model 3-category UCM = 1
 /

 &fdda
 /

 &dynamics
 rk_ord                              = 3,
 hybrid_opt                          = 2,
 w_damping                           = 1,
 diff_opt                            = 1,      1,      1,
 km_opt                              = 4,      4,      4,
 diff_6th_opt                        = 0,      0,      0,
 diff_6th_factor                     = 0.12,   0.12,   0.12,
 base_temp                           = 290.
 damp_opt                            = 0,
 zdamp                               = 5000.,  5000.,  5000.,
 dampcoef                            = 0.01,    0.01,    0.01,
 khdif                               = 0,      0,      0,
 kvdif                               = 0,      0,      0,
 non_hydrostatic                     = .true., .true., .true.,
 moist_adv_opt                       = 2,      2,      2,
 scalar_adv_opt                      = 2,      2,      2,
 chem_adv_opt                        = 2,      2,      2,
 tke_adv_opt                         = 2,      2,      2,
 gwd_opt                             = 1,
 /

 &bdy_control
 spec_bdy_width                      = 5,
 specified                           = .true., .false., .false.,
 relax_zone                          = 4,
 spec_zone                           = 1,
 nested                              = .false., .true., .true.,
 /

 &grib2
 /

 &namelist_quilt
 nio_tasks_per_group = 0,
 nio_groups = 1,
 /
```
* run `real.exe`.
* Before running, verify if somebody is using the noh1, write in the terminal `ssh noh1` then `top`. If nobody is using it, so we can run the WRF with the following code: `mpirun -np 16 -machinefile host_jano ./wrf.exe &`
* To verify if the WRF is running adequately, write `tail -f rsl.out.0000`.




