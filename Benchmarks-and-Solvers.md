## Benchmarks
[Downloads](https://baldur.iti.kit.edu/sat-competition-2017/benchmarks/)
* Main track from the SAT Competition 2017 Benchmarks
    * Used by solvers in the Main, Parallel, and NoLimit tracks
* Also see the [UBC SATLIB](https://www.cs.ubc.ca/~hoos/SATLIB/benchm.html) page for some smaller benchmark sets

## Solvers
[Downloads](https://baldur.iti.kit.edu/sat-competition-2017/solvers/)
* Main Track [should trim down to 1 or 2 version(s) of Maple]
    * Maple LCM Dist
    * Maple LCM
    * MapleLRB LCMOccRestart
    * MapleLRB LCM
* Parallel Track
    * Syrup24 [or 48?]
        * A parallel version of Glucose, which itself is an upgraded MiniSAT
* No-Limit Track
    * COMiniSATPS Pulsar 
        * A further updated version of Glucose/MiniSAT
* Not Competing
    * Z3
    * ManySAT
    * MiniSAT
        * Though older and generally slower, could perform better on certain cases because it doesn't use modern techniques/heuristics, e.g. automatically restarting after a specified amount of time