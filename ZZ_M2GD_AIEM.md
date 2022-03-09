The bare requirements for running DDT from the AIEM coupler. INCOMPLETE  

```
Json::Value controldata = temutil::parse_control_file([filename])  
ModelData modeldata(controldata)  
std::vector< std::vector<int> > run_mask = temutil::read_run_mask(modeldata.runmask_file)  
```
Initialize output files. This may or may not quite be necessary, depending on how we want to run the stages.
```
num_rows = run_mask.size();
num_cols = run_mask[0].size();

std::string eq_restart_fname = modeldata.output_dir + "restart-eq.nc";
std::string sp_restart_fname = modeldata.output_dir + "restart-sp.nc";
std::string tr_restart_fname = modeldata.output_dir + "restart-tr.nc";
std::string sc_restart_fname = modeldata.output_dir + "restart-sc.nc";

RestartData::create_empty_file(eq_restart_fname, num_rows, num_cols);
RestartData::create_empty_file(sp_restart_fname, num_rows, num_cols);
RestartData::create_empty_file(tr_restart_fname, num_rows, num_cols);
RestartData::create_empty_file(sc_restart_fname, num_rows, num_cols);

if(modeldata.eq_yrs > 0 && modeldata.nc_eq)
  modeldata.create_netCDF_output_files(num_rows, num_cols, "eq");
  if(modeldata.eq_yrs > 100 && modeldata.daily_netcdf_outputs.size() > 0)
    Don't let this happen

if(modeldata.sp_yrs > 0 && modeldata.nc_sp)
  modeldata.create_netCDF_output_files(num_rows, num_cols, "sp");
if(modeldata.tr_yrs > 0 && modeldata.nc_tr)
  modeldata.create_netCDF_output_files(num_rows, num_cols, "tr");
if(modeldata.sc_yrs > 0 && modeldata.nc_sc)
  modeldata.create_netCDF_output_files(num_rows, num_cols, "sc");
```
Possibly run the output size estimator?  
```
Iterate through run_mask  
  If run mask value is true  
    Runner runner(modeldata, args->get_cal_mode(), rowidx, colidx)  
    runner.cohort.climate.prepare_daily_driving_data(0, “eq”)  
    runner.cohort.initialize_internal_pointers()  
    runner.cohort.initialize_state_parameters()  
```

From here, running should be controlled by what stages are enabled. Pre-run should probably always be run.  
```
    for each stage,
      if stage is to be run (for example, modeldata.eq_yrs>0 )
        set modules (runner.cohort.md->set_envmodule(true), for example)
```
We can't really call run_years, so need to replicate the setup at the beginning of the year with
```
        runner.cohort.climate.prepare_daily_driving_data(yearindex, stage)
```
That works for all stages but Spinup. From there, use the coupler's month loop
```
          runner.cohort.updateMonthly(yearindex, monthindex DINM(monthindex), stage);
          runner.monthly_output(yearindex, monthindex, stage);
```
And then at the end of the year
```
        runner.yearly_output(yearindex, stage, startyear, endyear);
```

