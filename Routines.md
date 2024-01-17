Routines are a list of tasks that can be executed repeatedly, without the need for the main `TASKS` file to be cluttered with the same, repeated commands. Commands can be executed in a routine with their ordinary arguments set as variables, which are defined in list of arguments specified in the `ROUTINE` command in `TASKS`.

**A simple example: creating a bcc tungsten unit cell and send it to its own directory.**

In the routine file (let's call it `UNIT_CELL`), we make a new directory with `MKDIR`, create a unit cell with the `UNITCELL` command, then send it to the new directory with `SENDTO`. Ordinarily, we would specify the name of the directory manually, as well as the crystal parameters. However, in the `UNIT_CELL` routine file, we put:

![image](https://github.com/FrontierDev/defect-writer/assets/20729370/99adca71-e2fb-4108-a999-27e209b958ab)

`$0` will be the name of the directory, and `$1` `$2` `$3` will be the lattice parameters of the cell (although, in this case, `$2` and `$3` will be unused as the cell is of course cubic). Therefore, in our `TASKS` file, we can run this routine with the command:

> ROUTINE UNIT_CELL bcc-W 3.165 3.165 3.165

which will create our bcc tungsten cell with a lattice parameter of _a_ = 3.165 Å and send it to the directory 'bcc-W'. 

Listed below are a number of example routines.

## ALLOY

![image](https://github.com/FrontierDev/defect-writer/assets/20729370/7860f001-0ebe-4851-99ef-761df7158a52)

Makes a directory called 'CR-ALLOY-ALL'. From the current unit cell, create a supercell which is 2x2x2 unit cells in size. Substitute the centremost atom in the cell for an atom of Cr, then set the work cell to the new, substituted cell in the dump with `BACK 0`. In the new work cell, substitute all non-Cr atoms for Cr. Repeat this until all 1-, 2-, 3- and 4-atom configurations are obtained. Generate `.cif` files for all cells in the dump. Send all `.cif` and `.xsf` files that are in the dump to the new directory, `CR-ALLOY-ALL`. Generate LAMMPS `.lmp` files for all cells in the new directory, automatically placing them in their own subfolders.

## ALLOY_VACANCIES

![image](https://github.com/FrontierDev/defect-writer/assets/20729370/b8d3e743-5a51-416a-968e-25f530d23673)

Makes a new directory specified by variable `$0` and sets the work cell to the file `$1`. From the work cell, create a supercell which is 2x2x2 cells in size. Generate all possible tungsten vacancies from this supercell, convert the `.xsf` files to `.cif` and send them to the directory specified by `$0`. Finally, convert all cells in `$0` to VASP POSCAR and place them in their own subfolders.

## GRAIN

![image](https://github.com/FrontierDev/defect-writer/assets/20729370/cda5f797-7587-4b9b-b427-c617b503b804)

Makes a new directory specified by variable `$0`. From the current work cell, generate a supercell which is approximately 8Å x 20Å x 8Å in size. Substitute `$4`% of all W atoms in this supercell for Cr. This substituted cell becomes the final cell in the dump, so go back 1 cell to return to the non-substituted supercell with `BACK 1`. Mirror this cell along the Y-axis, with no space between the mirror images. Stack the mirror image and the substituted cell together on the Y axis and automatically convert it to `.cfg` format. Finally, convert all cells in the dump to `.cif` format, send them to their own subfolders in `$0` and convert to VASP POSCAR.

_Usage:_ `ROUTINE GRAIN directory 75`
_Outcome: Creates an interface between a pure bcc-W lattice and a bcc-W lattice wherein 75% of the W atoms have been substituted for Cr._

## SUPERCELL_SUB

![image](https://github.com/FrontierDev/defect-writer/assets/20729370/ed218da4-bb72-4ef3-991d-96054f254cfe)

Makes a new directory specified by variable `$0`, which is also the variable that will describe the lattice direction along which the cell's x-axis is defined. Create a supercell which is 5x5x5 unit cells in size. The step which would create a 10Å vacuum space has been commented out and will be ignored. Substitute `$1`% of W atoms in the supercell for Cr. Finally, convert all files in the dump to `.cif`, send to the directory `$0` and convert to VASP POSCAR format.

_Usage: `ROUTINE SUPERCELL_SUB 110 35_`
_Outcome: Orients the cell so that the x-axis points along the <110> direction and substitutes 35% of the W atoms in the cell for Cr. Sends all files to a folder called 110._