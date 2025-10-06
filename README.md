formerly:
https://gitlab.cern.ch/pkicsiny/input_files.git

__config.py__

Contains the machine parameters with various parameter sets in python dictionaries.

__bhabha_config.py__

Contains data used for calculating simulated radiative Bhabha lifetimes for the FCCee.
These were obtained either from GUINEA-PIG or Xsuite simulations.

__dynap_limit.py__

Contains dynamic aperture contour data extracted from dynamic aperture simulations with Xsuite using the full lattice.
These contours are used to simulate transverse DA in a linear simulation with the one turn map.
This approach overall is not realistic bc in the full lattice simulation the particle can leave the DA then come back
so this approach gives a very conservative estimate of the DA and results in a lower lifetime than with the full lattice.
It was used to estimate where particles are lost due to beamstrahlung or bhabha, whether on DA or MA.

__khoi_scan.py__

Contains equilibrium sigma_z values with asymmetric bunch intensity setup calculated from Khoi's formula.

__strong_slice_moments.py__

This was used for debugging the beambeam model by saving the strong beam slice moments with different binning algorithms.
