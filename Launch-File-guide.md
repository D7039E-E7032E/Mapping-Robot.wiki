\<launch>\
   \<node type="laser_scan_assembler" pkg="laser_assembler" name="my_assembler">\
   \<remap from="scan" to="laser_scan"/>\
 


   \</node>\


\
\
\
The `<launch>` tag\
Necessary to know it is a launch file\

The `<node> </node>` tag\
The program type
`type="laser_scan_assembler"`\
What package used
`pkg="laser_assembler"`\
Naming the node
`name="my_assembler"`\

























