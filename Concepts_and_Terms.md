Key Terms and Concepts
======================

There are several key terms used within the dvmdostem model/framework.
These are:

* Run Stage
* Loop Order
* Run Mode
* Parameters
* Inputs/Outputs
* Cohort/Grid/Regional

There is more information bout the terms in the sections below.

Run Stages
------------
dvmdostem has the concept of different "run stages". These stages are:

* equlibrium (eq)
* spinup (sp)
* transient (tr)
* scenario (sc)

A complete simulation will run all stages in sequence, starting with the 
equlibrium stage, and ending with the scenario stage.

The primary difference between the run stages is the nature of the input 
climate dataset, and specifically whether there is variability in the
climate data that the model uses from year to year.

In the **`equlibrium`** stage, the climate is fixed. That is, the climate does 
not vary from year to year. There will be intra-annual variability to represent
the seasons, but from year to year the calculations will be carried out using
the same annual cycles. Equlibrium run stage is used in the calibration mode
and as the initial stage to a complete simulation. Equilibrium stage brings 
the model to a stable position before introducing more complexity. There are 
constants set in the model's source code that define the minimum and maximun
number of years to run in `eq` stage. The actual year numbers are arbitrary in
a historical context.

In the **`spinup`** stage, the climate is also fixed, just as in the the 
equlibrium stage. The difference between `eq` and `sp` stages is that the
`sp` stage is set to run for a fixed number of years, regardless of the
internal state that the model reaches. 

In the **`transient`** stage, the climate varies from year to year. The `tr`
stage is used to run the model over the period of historical record. The 
input climate data for the `tr` stage should be the historic climate.
This is typically the climate data for the 20th century.

In the **`scenario`** stage, the climate also varies from year to year,
but rather than observed variability, a predicted climate scenario is
used.











* `eq` stage: the 


The different stages have to do with how different ways that climate (and
other 



Calibration Interface
=====================


Extrapolation Interface
=
