# Commands

Defect Writer operates by executing a sequence of commands defined in the ``TASK`` file.

## Variable Commands

`SUBSTITUTION_ATTEMPTS <N>` - sets the number of times to attempt a random substitution.

`SUBSTITUTION_CONFIGS <N>` - sets the total number of configurations to generate when randomly substituting atoms.

`MAX_VACANCIES <N>` - generate only the first `<N>` vacancies when finding all possible vacancies.

`MAX_ATOMS <N>` - sets the maximum size of the supercell when generating a supercell.

## Cell Commands

`WORK <FILE>` - set the work cell to a given `<FILE>`, including directory relative to the directory that Defect Writer is run in and including file extension.

`BACK <N>` - sets the work cell to the `<N>`th file stored in the dump.

## Directory Commands

`MKDIR <PATH>` - create a directory with the given `PATH`, relative to the directory that Defect Writer is run in.

`TODIR <PATH>` - sends the current work cell to the given `PATH`.

`TRIMDIRS [EXCEPT] <TERM>` - removes all directories that contain `TERM` in their name. If 'EXCEPT' is specified, all directories will be removed unless they contain `TERM` in their name.

`SENDTO [OWN|<PATH>]` - sends the work file to either its `OWN` directory, or to the directory at `PATH`.

## Cell Commands

`UNITCELL <CRYSTAL> <A> <B> <C> <ELEMENT>` - creates a unit cell with the specified lattice parameters, crystal structure (bcc, fcc, _etc._) and element. _Sets the current work cell and adds the new work cell to the dump._

`SUPERCELL [UNITCELL|WORK|<FILE>] <A> <B> <C> [CELLS|ANGSTROM]` - creates a supercell from either the current unit cell, the current working file, or the file at the given path. In `CELLS` mode, the supercell will be constructed of `<A>` unit cells in the [100] direction, `<B>` unit cells in the [010] direction, and `C` unit cells in the [001] direction. In `ANGSTROM` mode, Defect Writer will aim to fit the supercell within a `<A>Å x <B>Å x <C>Å` box. _Sets the current work cell and adds the new work cell to the dump._

`ORIENT [UNITCELL|WORK|<FILE>] <PLANE>` - orients the given cell's x-axis along the lattice direction specified by `<PLANE>`. Do not include brackets in the arguments of this command. _Sets the current work cell and adds the new work cell to the dump._

`ORIENT [UNITCELL|WORK|<FILE>] <hklX> <hklY> <hklZ>` - orients the default lattice vectors along the new, specified directions, _i.e., [100] becomes `<hklx>` and so on. Do not include brackets in the arguments of this command. _Sets the current work cell and adds the new work cell to the dump._

`ORIENT [UNITCELL|WORK|<FILE>] <hklX> <hklY> <hklZ> <hkl'X> <hkl'Y> <hkl'Z>` - orients the selected lattice vector along the new, specified direction, _i.e.,_ `<hklX>` becomes `<hkl'X>` and so on. Do not include brackets in the arguments of this command. _Sets the current work cell and adds the new work cell to the dump._

`VACUUM` [UNITCELL|WORK|<FILE>] [X|Y|Z] <D>]` - creates empty space along the given direction. The size of this empty space is `<D>`Å.

`ROTATE`

`MIRROR`

`STACK`

## Defect Commands

## Routine Commands

## File Type Commands
 
