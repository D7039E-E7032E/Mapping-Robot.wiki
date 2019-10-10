\<launch>\
&nbsp; &nbsp;    \<node type="laser_scan_assembler" pkg="laser_assembler" name="my_assembler">\
&nbsp; &nbsp; &nbsp; &nbsp;    \<remap from="scan" to="laser_scan"/>\
&nbsp; &nbsp; &nbsp; &nbsp;    \<param name="max_scans" type="int" value="400" />\
&nbsp; &nbsp; &nbsp; &nbsp;    \<param name="fixed_frame" type="string" value="iri_wam_link_base" />\
&nbsp; &nbsp;    \</node>\
\
&nbsp; &nbsp;    \<node type="laser2pc.py" pkg="laser_to_pcl" name="laser2pc"/> // This one is own package

[source](https://www.youtube.com/watch?v=6O3QKhkg8zo)

The `<launch> </launch>` tag\
Necessary to know it is a launch file\
Above launches two nodes hence two node tags 

The `<node> </node>` tag\
The program type
`type="laser_scan_assembler"`\
What package used
`pkg="laser_assembler"`\
Naming the node
`name="my_assembler"`

The `<remap/>` tag\
Refers to the scan port
`from="scan"`\
To the choice of topic
`to="laser_scan"`

The `<param/>` tag\
Name of the parameter
`name="max_scans"`\
Type of parameter
`type="int"`\
Value of the parameter
`value="400"`




















