Cartogrpher's map (occupancy grid) is different from traditional ROS SLAM (e.g. gmapping) in that cartographer does not immediately assign free space as free.

gmapping has 3 options only
0 as free
100 is occupied
-1 is unknown

Cartographer will start a free space around 44 and occupied around 55
then as more info is gathered the free space number will drop from 44 to 0
And the occupied number can increase to 70-80 
-1 is still unkown

