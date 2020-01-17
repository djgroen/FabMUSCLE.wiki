This is a workspace for design and implementation ideas concerning the MUSCLE launcher.

# FabMUSCLE design concepts

* Launcher: is on the user machine, makes it easy to start everything up on a remote cluster or supercomputer.
* Runner: is in the allocation, gets a workflow recipe and executes it using a pilot job framework (evolved muscle_manager).

What we want in this plugin:
* install submodels on remote machines (`fabsim <machine> install_submodel:<submodel_name>`)
* `fabsim <machine> install_muscle`
* `fabsim <machine> run_example:<example_name>`
* `fabsim <machine> list_examples` - list examples that can be run.
* Generate YMMSL files for specific cases (using PYthon + yatiml)
  * Generate optimal mapping of executions and core counts (currently not in the YMMSL file).
  * Note that this needs performance data as well.
  * This could (and therefore should) be a separate Python package that has as its sole responsibility to plan execution of MMSL model descriptions. FabMUSCLE would then depend on it and use it when running stuff.
* Work towards 3-4 easily accessible example applications.

Other functionalities of interest:
* Automated addition of (non-intrusive) uncertainty quantification? 
* Extract and curate performance information from libmuscle diagnostics?
