Undulator/Lattice
=================

- lattice_name, "Name of the lattice to be used. See in available lattices in infos/Lattices.py"
- undulator_name, "Name of the undulator to be used. See in available undulators in infos/Undulators.py"
- **syned_lightsource**, "syned lightsource file. If not empty use this and ignore lattice_name and undulator_name"

Sampling and windowing
======================

- **sampling_factor**, "Sampling point density. Higher is more accurate. Memory scales with N^4 of this parameter. It is one of the primary convergence parameters."
- beam_energies, "Number of energies to sample energy spread. 0 means no energy spread."
- **number_modes**, "The number of coherent modes requested to calculated. They will be in descending order according to their eigenvalues/intensity. For convergence the sum of eigenvalues should sum up to the total intensity."
- **resonance_detuning**, "Determine at which energy to calculate the modes. 1.0 means first harmonic. 3.0 third harmonic and 0.999 would be 0.001 below the first harmonic."
- exit_slit_wavefront/minimal_size_horizontal, "Minimal horizontal size [m] of the wavefront as close as possible to the undulator exit slit. Minimal means the wavefront will have at least this size."
- **exit_slit_wavefront/maximal_size_horizontal**, "Maximal horizontal size [m] of the wavefront as close as possible to the undulator exit slit. Maximal means the wavefront will have at most this size and may have been cut down."
- exit_slit_wavefront/minimal_size_vertical, "Minimal vertical size [m] of the wavefront at the virtual source position. Minimal means the wavefront will have at least this size."
- **exit_slit_wavefront/maximal_size_vertical**, "Maximal vertical size [m] of the wavefront at the virtual source position. Maximal means the wavefront will have at most this size and may have been cut down."

These are not used?
- source_wavefront/minimal_size_horizontal, "Minimal horizontal size [m] of the wavefront at the virtual source position. Minimal means the wavefront will have at least this size."
- source_wavefront/maximal_size_horizontal, "Maximal horizontal size [m] of the wavefront at the virtual source position. Maximal means the wavefront will have at most this size and may have been cut down."
- source_wavefront/minimal_size_vertical, "Minimal vertical size [m] of the wavefront at the virtual source position. Minimal means the wavefront will have at least this size."
- source_wavefront/maximal_size_vertical", "Maximal vertical size [m] of the wavefront at the virtual source position. Maximal means the wavefront will have at most this size and may have been cut down."

Optional parameters
===================

- optional/tag, "Tag to be added/saved"
- optional/filename, "Specific filename. If left blank a default filename will be created."
- optional/filename_suffix, "Adds the suffix to the filename."
- optional/eigensolver_accuracy_schur, "Convergence accuracy for the Arnoldi iteration (Schur vectors)"
- optional/eigensolver_accuracy_projection, "Convergence accuracy for the Arnoldi iteration (Subspace projection)"
- optional/sampling_factor_divisor_horizontal, "Divide sampling factor for horizontal direction by this number."
- optional/sampling_factor_divisor_vertical, "Divide sampling factor for vertical direction by this number."
- optional/do_not_use_convolutions, "Do direct integration even if convolutions would be possible.")
- optional/use_two_step_method, "If set two step method is used. Mind to converge first step total intensity > 0.99."
- optional/use_gaussian_wavefront, "Will replace the wavefront by a Gaussian wavefront. Only for test purposes."
- optional/do_convergence_series, "A series of calculations with increasing sampling_factor starting from convergence_start will be performed."
- optional/convergence_series_start, "The starting sampling_factor for the convergence series."
- optional/convergence_series_length, "The length of the convergence series."
- optional/number_modes_first_step, "Specifies number of modes used in the first step. If absent, number_of_modes is applied."
- **optional/virtual_source_position**, "The virtual source position: entrance or center. By default entrance is used for alpha nonzero and center for alpha equal zero". "center" is not implemented?. "entrance" uses for trajectory initial_z = undulator.period_length() x 3 + undulator.length() / 2.0, for propagation the minimum distance in SRW (~undulator length), and for back-propagation -1.5 x undulator length. 
- optional/two_step_divergence_method, "Sets the divergence method to be used in two step calculation. May be quick or accurate(default)"
- optional/independent_dimensions, "Create decomposition from independent horizontal and vertical cut."
- patch/source, "Name of a template configuration file whose settings will patched according to the patch section."

