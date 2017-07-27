**1. Global Variables Handling**
* set global variable value from input arguments
  * 00_set_env.csh
  * 01_set_svn.csh
  * 02_set_version.csh
* get global variable value from .dvc/env/ file
  * 10_get_env.csh
  * 11_get_svn.csh
  * 12_get_version.csh
  * 13_get_container.csh

**2. Handle Design Project Directory **
* Create design directory in central DB
  * 20_create_project.csh
  * 21_create_phase.csh
  * 22_create_block.csh
  * 23_create_stage.csh
  * 24_create_version.csh
* Checkout design directory to local directory
  * 30_checkout_project.csh
  * 31_checkout_phase.csh
  * 32_checkout_block.csh
  * 33_checkout_stage.csh
  * 34_checkout_version.csh
* Delete design directory from DB repository
  * x0_remove_project.csh
  * x1_remove_phase.csh
  * x2_remove_block.csh
  * x3_remove_stage.csh
  * x4_remove_version.csh

**3. Query Design Folder**  
  * 41_query_phase.csh    <DESIGN_PROJT>
  * 42_query_block.csh    <DESIGN_PHASE>
  * 43_query_stage.csh    <DESIGN_BLOCK>
  * 44_query_version.csh  <DESIGN_STAGE>
  * 45_query_container.csh <DESIGN_VERSN>
  * 46_query_object.csh    <CONTAINER>

**4. Design Object Container Handling**
* Design Container Folder
  * 25_create_container.csh
  * 35_checkout_container.csh
  * 50_clean_container.csh
  * 58_update_container.csh
  * 59_commit_container.csh
  * x5_remove_container.csh

* Check object in container
  * 51_add_object.csh <FILE>
  * 52_copy_object.csh <SRC_FILE> <DEST_FILE>
  * 53_link_object.csh <SRC_FILE> <LINK_NAME>
  * 54_move_object.csh <ORIG_FILE> <NEW_FLE>
  * 55_remove_object.csh <FILE>

