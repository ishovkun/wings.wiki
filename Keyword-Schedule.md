**Schedule** keywords defines time-dependent wellbore control data. All wellbores by default are producers with zero-rate. \
0 - pressure control (fixed bottom-hole pressure), \
1 - total rate control (fixed total production rate). Metric: m3/day, Field: ft3/day \
2 - phase 1 injector rate control (fixed phase injection rate). Metric: m3/day, Field: bbl/day \
3 - phase 2 injector rate control (fixed phase injection rate). Metric: m3/day, Field: (bbl/day for fluid, ft3/day for gas). \
4 - phase 3 injector rate control (fixed phase injection rate). Phase 3 is always gas -- not implemented \
Gas injectors not implemented yet!

## Examples
The following example tells well A to produce with the rate 15 from the beginning of simulation.
At time 1 well A is inactive. At time 1 well B is in BHP control with pressure = 10. 
```
Schedule
0, A, 1, 15, 0;
1, A, 1, 0, 0;
1, B, 0, 10, 0;
/
```