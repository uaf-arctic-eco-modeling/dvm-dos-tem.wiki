The bare requirements for running DDT from the AIEM coupler.  

```
Json::Value controldata = temutil::parse_control_file([filename])  
ModelData modeldata(controldata)  
std::vector< std::vector<int> > run_mask = temutil::read_run_mask(modeldata.runmask_file)  

Initialize output files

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
      if stage is to be run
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

