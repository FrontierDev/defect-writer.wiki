**Defect Writer** automates and expediates the generation of defect cells/supercells for DFT and MD simulations. It works by reading a ``TASK`` file containing a list of commands which are executed sequentially. These commands are highly configurable and offer a wide range of applications:

* Substitutional defects: randomised, on specific atoms, or at the centre of the supercell.
* Octahedral and tetrahedral interstitial sites in BCC lattices.
* Vacancies: find all vacancies of a given element in a supercell.
* Grain boundary /twin boundary generation.
* Generate surfaces by including vacuum space to cells.

Groups of commands can be combined to form a `ROUTINE`, enabling repeated procedures to be executed in series.

The program stores most cells in an array referred to as the **dump**. Moving, clearing and modifying files in the dump is a key part of running the program.