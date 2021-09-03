# Introduction
zabbix map is a network topology mapping add in for [Zabbix](https://www.zabbix.com/).

zabbix map uses the native map rendering capability of zabbix and works by positioning existing hosts along with their links onto the zabbix map canvas at the appropriate place. 

[[/images/ZabbixMapExample.png|zabbix map example output]]  
_Sample section of a larger example output map_

zabbix-map uses hierarchical tree structure layout algorithms to position the nodes of the map as an n-ary tree with the root at the top of the respective tree and the leaves at the bottom. Each map may contain multiple distinct (unconnected) trees in a forest.

[[/images/SimpleMap.png|Simple example with 4 forests]]  
_simple example showing a forest of four trees, one of which has three nodes_

Please select from the side bar to see one of the additional topics within this Wiki. 
