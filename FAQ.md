### Q
What is the difference between Cohort's array of "bd" objects vs Cohort's "bdall" object? If 'all' is usually used as a prefix/suffix for a value summed across pfts, how does it make sense to have a 'gppall' value for each PFT?

### A
Turns out that the gppall for each PFT is the sum of gpp across the compartments (leaf, stem, root). Looking at `fluxes.h` and the dimensions of the members in `a2v` was helpful for remembering this.

So here is the GPP for leaf, stem and root of PFT 3

    cohort.bd[3].m_a2v.gppall



While here is the GPP for all PFTs, (presumably all compartments too):

    cohort.bdall.m_a2v.gppall