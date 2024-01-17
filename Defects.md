## Substitution

`SUBSTITUTE [UNITCELL|WORK|DUMP|<FILE>] <ELEMENT_A> <ELEMENT_B> <PERCENTAGE> PERCENT` - substitutes a percentage of `ELEMENT_A` for `ELEMENT_B`

`SUBSTITUTE [UNITCELL|WORK|DUMP|<FILE>] <ELEMENT_A> <ELEMENT_B> <NUMBER> TOTAL` - substitutes `<NUMBER>` atoms of `ELEMENT_A` for `ELEMENT_B`

`SUBSTITUTE [UNITCELL|WORK|DUMP|<FILE>] <ELEMENT_A> <ELEMENT_B> CENTER` - substitutes the `ELEMENT_A` atom which is closest to the centre of the cell for `ELEMENT_B`

`SUBSTITUTE [UNITCELL|WORK|DUMP|<FILE>] <ELEMENT_A> <ELEMENT_B> ALL <ITERATIONS>` - substitutes one atom of `ELEMENT_A` for `ELEMENT_B`, then repeats this for all atoms of `ELEMENT_A` in the cell. If `<ITERATIONS>` is greater than 1, it then takes all of the substituted cells and repeats the process, up to a maximum of `<ITERATIONS>` substitutions in the cell. _e.g._, if `<ITERATIONS>` = 3, then all possible configurations of 1, 2 and 3-atom substitutions will be generated.

## Octahedral Interstitial Site (OIS)

**Only implemented for bcc lattices.**

`OIS [UNITCELL|WORK|<FILE>] <ELEMENT>` - creates an octahedral interstitial defect of type `ELEMENT`.

## Tetrahedral Interstitial Site (TIS)

`TIS [UNITCELL|WORK|<FILE>] <ELEMENT>` - creates a tetrahedral interstitial defect of type `ELEMENT`.

## Dumbbell/Self-Interstitial

`DUMBBELL [UNITCELL|WORK|<FILE>] <ELEMENT> [100|110|111] <DISTANCE>` - creates a dumbbell orientated along the <100>, <110> or <111> axis, with a length of `<DISTANCE>`, at the centre of the given cell.

`DUMBBELL [UNITCELL|WORK|<FILE>] <ELEMENT> <h> <j> <k> <DISTANCE>` - creates a dumbbell orientated along the given axis, <_hjk_>, with a length of `<DISTANCE>`, at the centre of the given cell.

## Vacancy

`VACANCY [UNITCELL|WORK|<FILE>]` - creates a vacancy at the centre of the given cell.

`VACANCY [UNITCELL|WORK|<FILE>] <ELEMENT> ALL` - generates all single vacancies from atoms of type `<ELEMENT>` in the given cell.