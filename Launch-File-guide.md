\<launch>\
   \<node type="laser_scan_assembler" pkg="laser_assembler" name="my_assembler">\
   \<remap from="scan" to="laser_scan"/>\
 


   \</node>\


\
\
\
Necessary launch tag\
`<launch>` 

Information about the node\
The program type\
`type="laser_scan_assembler"`
What package used\
`pkg="laser_assembler"`
Naming the node\
`name="my_assembler"`