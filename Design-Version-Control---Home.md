# Design Version Control

URL: https://github.com/VirtaulChip/dvc.git
- This package is intended to manage the IC design data in a systematic directory structure.
- Each project has one repository associated
- There are 4 levels of directories underneath:
  * design phase : 
      Ex. trial , stable, final
  * design block : 
      Ex. chip, block
  * design stage : 
      Ex. 000-INIT_DATA, 100-CIRCUIT, 200-SIMULATION, 300-SYNTHESIS, 400-APR, 500-SIGNOFF
  * design version : 
      Ex. 2017_0610-xxxx, 2017_0702-xxxx

***
**Project Design Database Directory Structure<br>**
***
*  $SVN_ROOT/ (SVN Database Root Path)
*       + $DESIGN_PROJT/conf (Project Repository Root)
*               + $DESIGN_PHASE/
*                       + $DESIGN_BLOCK/
*                               + $DESIGN_STAGE/
*                                       + $DESIGN_VERSN/
