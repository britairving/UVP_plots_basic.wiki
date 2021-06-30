### _plot_uvp_multipanel.m_
Plot multipanel figure with all profiles of fields.

``plot_uvp_multipanel(par,par_info,{'tot_par_abundance' 'tot_par_biovolume' 'slope_b'},options);``
![](https://github.com/britairving/UVP_plots_basic/blob/master/wiki/plot_uvp_multipanel_p16n_2015_overview_of_particle_profiles.jpg)

### _plot_uvp_NSD.m_
Plot vertical profiles of different sizes at each station

``plot_uvp_NSD(par,par_info,options);``
![](https://github.com/britairving/UVP_plots_basic/blob/master/wiki/plot_uvp_NSD_p16n_2015_NSD_p16n_009.jpg)

### _plot_data_vs_depth.m_
Waterfall plot of data that is intended to highlight vertical evolution of each profile.

### _UVP_griddata.m_
Grid input Nx1 data into NxM data matricies using Matlab's _griddata.m_ function.
Allows more control of how data is gridded. See script documentation for more.
```
cfg.stophere = 1;         % 1 = stops at the end of the script and plots the gridded data so the user can see how the configuration options influence the visualization
cfg.y_step   = 100;       % [meters] UVP data output in 5m bins from Ecotaxa
cfg.y_start  = 0;         % [meters] depth of first vertical bin
cfg.method   = 'natural'; % interpolation method 'natural','linear' or 'nearest'
cfg.maskXbyZ = 1;         % 1 = masks interpolation over vast horizontal distances, 0 = no mask applied - will interpolate over everything
cfg.scalexy  = 1;         % 1 = rescale axes so the x and y dimensions span a comparable range of values (useful for fixing horizontal streaking issues)
cfg.finite   = 1;         % 1 = ignores all NaNs - may help solve poor gridding coverage
```
### _plot_gridded_data_vs_depth_waterfall.m_
![](https://github.com/britairving/UVP_plots_basic/blob/master/wiki/plot_data_vs_depth_waterfall_p16n_2015_profile_evolution_of_Abundance_102-203um.jpg)

### _plot_2d_gridded_transect.m_
Shown below is the 2d transect and is an example of how inaccurate bathymetry data can lead to poor visualizations. 
![](https://github.com/britairving/UVP_plots_basic/blob/master/wiki/plot_2d_gridded_transect_p16n_2015_2D_transect_Abundance_102-203um.jpg)

### _plot_3d_gridded_transect.m_
![](https://github.com/britairving/UVP_plots_basic/blob/master/wiki/plot_3d_gridded_transect_p16n_2015_3D_transect_Abundance_102-203um.jpg)

%    evolution of each profile.