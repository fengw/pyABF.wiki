##Notes

### Ideas to implement new CyberShake model
Things to check for using new CyberShake models [rup_scenario_id = 6 or ERF_ID = 36], each initialization points is a hypocenter and only one slip distribution is assigned to each nucleation point. Before is that several hypocenters and for each hypocenter there are several slip distributions, but now everything becomes one realization of the rupture process. 

*In utils.py* 

Check function ExtractRups(), ExtractListGen (optional for now), rup_gen(), im_gen() where the program/SQL read database 'Rupture_Variations' to get the rupture variation information. 
Idea is to treat one rupture variation as one hypocenter, and only one slip distribution is assigned to that hypocenter, then later you can still do the traditional ABF analysis, but you cannot compare with previous CyberShake for slip and hypocenter differences, but you can compute the improve of the aleatory uncertainty in NGA14 by presenting the (sigma_m, and sigma_b, and sigma_a).

**Question:**
 
 - Why the run takes more time of NGA14 models with new CyberShake model but normal for old CyberShake model?
 - How the hypocenter depth in each rupture variation is taken care of?

###Thing To Do in January

  * Run old CyberShake Models with NGA14 to produce sigmas (tables) and factor figures 
  * speed up the calculation of new CyberShake with NGA14 and NGA08
