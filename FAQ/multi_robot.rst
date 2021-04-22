How to disable Multi Robot:

* in planner_node/include/planner_node/config.h:
    set "USING_MR_FACTORS" to false
* in the scenario folder find "da_laser_csm_icp.yaml":
    set "multi_robot - perform" to false
