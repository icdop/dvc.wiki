# Design Version Control


URL: https://github.com/VirtaulChip/dvc.git
- This package is intended to manage the IC design data in a systematic directory structure.
- Each project has one repository associated
- There are 4 levels of directories underneath:
  * design phase : trial , stable, final
  * design block : chip, block
  * design stage : INIT_DATA, CIRCUIT, SIMULATION, SYNTHESIS, APR, SIGNOFF
  * design version : 2017_0610-xxxx

***
**Project Design Database Directory Structure<br>**
***
*  $SVN_ROOT/ (SVN Database Root Path)
*       + $DESIGN_PROJT/conf (Project Repository Root)
*               + $DESIGN_PHASE/
*                       + $DESIGN_BLOCK/
*                               + $DESIGN_STAGE/
*                                       + $DESIGN_VERSN/.dvc
