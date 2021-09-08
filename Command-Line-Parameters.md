<h3 id="usage">Usage</h3>  

You can view this information at the command line by typing ```zabbix-map -?```  

usage: zabbix-map [OPTION]...  
option should be followed by option value if applicable. Use double quotes if value includes spaces.  
example: ```zabbix-map -map "test map" -ip "192.168.4.0\24, 192.168.4.101" -u admin -p password1```  

<table>
	<thead>
		<tr>
			<th>Option</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><a href="#ep">-ep</a></td>
			<td>API Endpoint. Default http://localhost/api_jsonrpc.php</td>
		</tr>
		<tr>
			<td><a href="#map">-map</a></td>
			<td>name of the map in Zabbix. Will overwrite if existing.</td>
		</tr>
		<tr>	
			<td><a href="#ip">-ip</a></td>
			<td>Can take multiple address or ranges. Must be comma seperated.<br/>
			Can have single addresses (E.g. 192.168.4.1)<br/>
			or hyphenated ranges (E.g. 192.168.4.0-.128 or 192.168.4.0-5.0)<br/>
			or CIDR ranges (E.g. 192.168.4.0/24)</td>
		</tr>
		<tr>	
			<td><a href="#src">-src</a></td>
			<td>Data source for the map {api,file}.</br>
			if taken from file then cache file is source.<br/>
			if api then data comes from live data and cache file is used to store results.</td>
		</tr>
		<tr>
			<td><a href="#out">-out</a></td>
			<td>Where the resulting map should be outputted {api, bmp}.<br/>
			If api then resultant map is sent to Zabbix.<br/>
			If bmp then resultant map is output as a bitmap file in the local folder.<br/>
			Bitmap renderer is entirely internal to this code so do not expect it to be comparible<br/>
			to the Zabbix rendered map.</td>
		</tr>
		<tr>	
			<td><a href="#cache">-cache</a></td>
			<td>name of the cache file.</td>
		</tr>
		<tr>	
			<td><a href="#orderby">-orderby</a></td>
			<td>One or more order by values. Used to order host nodes.<br/>
			descendants: order by number of descendants at all levels below subject node.<br/>
			children: order by number of children at one level below subject node.<br/>
			generations: order by number levels (generations) below subject node.<br/>
			For any order value suffix 'Desc' to reverse order. <br/>
			Chain multiple orders with commas. <br/>
			example: <code>-orderby "descendants,childrenDesc"</code></td>
		</tr>
		<tr>	
			<td><a href="#padding">-padding</a></td>
			<td>padding of each tree. Applied to sides counter clockwise from north position. Four values required if given. Comma separated.<br/> example: <code>-padding "100.0, 50.0, 100.0, 50.0"</code></td>
		</tr>
		<tr>	
			<td><a href="#nodespace">-nodespace</a></td>
			<td>Spacing between nodes within the map. Assumes nodes have zero size themselves. Two values required if given. X axis first, Y axis second.<br/>example: <code>-nodespace "100.0, 50.0"</code></td>
		</tr>
		<tr>
			<td><a href="#phosts">-phosts</a></td>
			<td>Pseudo Hosts. Pseudo hosts are devices found via the LLDP record of a given device, but not present in the Zabbix dataset. Default value is 1. If 1 is set then pseudo hosts are included in the generated map, if 0 then pseudo hosts are not included.</td>
		</tr>
		<tr>
			<td><a href="#phubs">-phubs</a></td>
			<td>Pseudo Hubs. Pseudo hubs are used to represent multiple links to a single port or unspecified port. Default value is 1. If 1 is set then pseudo hubs are included in the generated map, if 0 then pseudo hubs are not included.</td>
		</tr>
		<tr>
			<td><a href="#ll">-ll</a></td>
			<td>Link Labels. Default value is 0, where value is set to 1 all links between hosts will be populated with labels that show the port allocations on either side of the link. The order of 
			text in the label is guaranteed to be correct in relation to the position of the connected hosts.</td>
		</tr>
		<tr>	
			<td><a href="#username">-u</a></td>
			<td>Username to be used for the connection to Zabbix server. Plaintext.</td>
		</tr>
		<tr>	
			<td><a href="'password">-p</a></td>
			<td>Password to be used for the given Zabbix server user. Plaintext.</td>
		</tr>
	</tbody>
</table>

<h3 id="ep">API Endpoint (-ep)</h3>  
This is the URL of the [zabbix API](https://www.zabbix.com/documentation/current/manual/api) that we wish to query. This is a web API using JSON-RPC 2.0 as explained in the linked page. This endpoint may be on the local machine or a remote server. The default value is "http://localhost/api_jsonrpc.php".

<h3 id="map">Map Name (-map)</h3>  
The name of the generated map within Zabbix if output mode is set to 'API' (which is the default value). If the map is already existing then it will be overwritten.

<h3 id="ip">IP Addresses (-ip)</h3>
IP address range filter. Only hosts whose IP address that matches the range or ranges defined here will be added to the generated map. Single IP address or address range, or a list containing a mixture of 0 or more elements of either type.  

If no IP address filter is supplied the all hosts currently within the database are populated onto the generated map.  
Example: ```zabbix-map```

[[/images/SimpleMap.png|Example output with no IP filter]]  
_Example output with no IP filter_ 

When a single IP address is given then only one host (if one is matched) will be added to the map canvas, plus any pseudo hosts or hubs depending on the other settings (see later).  
Example: ```zabbix-map -ip "10.16.161.53"```  

[[/images/SingleDeviceMap.png|Single Device Map]]  
_Map containing a single device_  

It is possible to provide a range of IP addresses in one of two ways, firstly you can use a [CIDR range](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) such as ```192.168.4.0/24``` which would include all hosts with IP addresses in the range of 192.168.4.0 to 192.168.4.255. From our example that we have been using in this Wiki page we could use ```10.16.161.48/29``` which would include all hosts with IP address in the range of 10.16.161.48 to 10.16.161.55.  

[[/images/CIDR1.png|CIDR Output 1]]  
_The result of a simple CIDR IP query_

You can set the base IP address as anywhere within the resulting CIDR range and zabbix map will identify the correct base IP address automatically. For example, if you had mistakenly typed ```10.16.161.50/29``` where 10.16.161.50 is within the resultant CIDR range coming from 10.16.161.48/29, zabbix map will calculate 10.16.161.48 as the correct base address and use that instead.

It is important to remember that the CIDR range defines the IP addresses of the hosts that will be included in the resultant map, and not the CIDR range for the NIC or other interface that the IP address is defined within. For example, if we have a PC with a network adapter configured with IP address 192.168.4.20 and subnet mask 255.255.255.0, we could also write that as 192.168.4.20/24. Now, if we were to run the zabbix topology mapper with an IP filter of 192.168.4.0/24 we would include that PC in the resultant map. The point here is that if we then adjusted the IP filter to 192.168.4.0/23 (changing the CIDR component from 24 to 23) we would still capture the PC because its host IP address (192.168.4.20) is within the range covered by the query 192.168.4.0/23. We ignore the configured subnet mask of the PC when we set the CIDR range of zabbix map's IP filter.

The second way to calculate IP ranges is by providing the start and end address separated with a hyphen such as ```10.16.161.49-10.16.161.55```. You only need to provide the complete IP address for the 'from' address of the range, and then provide the significant part of the 'to' address and IP parser will fill in the rest. For example, if you could provide the aforementioned from and to address range in the simpler format of ```10.16.161.49-.55``` and the result would be the same.  

Finally, groups of IP address or ranges can be separated by commas and a host will be included in the output file if it matches any of the terms supplied. From the previous CIDR IP query we see that we included the hosts 10.16.161.49 and 10.16.161.53 from the complete host collection, but it would be nice to also get the host 10.16.161.46 which is a host in the same tree. This can be achieved quite simply with the following command:  
```zabbix-map -ip "10.16.161.48/29, 10.16.161.46"```  

[[/images/CIDRPlusSingleIP.png|CIDR Output with an additional single IP]]  
_The result of a CIDR query plus a single IP address_

We could even exclude the host 10.16.161.48 which is included in the output by just listing the exact hosts we wanted.  
```zabbix-map -ip "10.16.161.46, 10.16.161.49, 10.16.161.53"```  

<h3 id="src">Source (-src)</h3>  
The data source that zabbix map will use to generate the map. 

api  
If taking the data directly from Zabbix then you will want to connect to the Zabbix API, therefore the value here should be 'api' which is the default value. Whenever we pull data from Zabbix using the API as the source, we store the response from Zabbix in a cache file (see the section on cache file name later). 

file  
You can use the data stored in the cache file as the source for zabbix map instead of pulling directly from the API, which is achieve by setting the source (-src) to 'file'. This approach is particularly useful when you want to run zabbix map with the Zabbix server disconnected from the target network such as during debugging or development. When someone reports a problem with zabbix map the development team will ask for the cache file so that we can run the map generation process in our lab away from the target Zabbix installation.  

<h3 id="out">Output Destination (-out)</h3>
To where should zabbix map push the generated map. At the moment the only two options are 'api' or 'bmp', however the 'bmp' option is only implemented in a development version of zabbix map which produces a network topology map in bitmap format. Due to this development being incomplete, I have chosen to leave the code out of this published version until I am happy to integrate it. This option switch is foreseen for when such development is complete.  

For now only use 'api' for this parameter (default value).

<h3 id="cache">Cache File Name (-cache)</h3>
This is the name of the cache file that will either be written to (when parameter src is set to 'api') or read from (when parameter src is set to 'file'). If parameter src is set to 'api' and the file is already existing, the target file will be overwritten. if parameter src is set to 'file' and the file does not exist the code will silently fail. Example:  

```zabbix-map -cache "dev.jarray"```

[[/images/DevJarray.png|Cache file output]]  
_Cache file output_

If you are experiencing unexpected behaviour with zabbix map and the generated map sent to Zabbix is not as expected, be sure to take a copy of the last cache file and send it to the development team as this is a crucial piece of diagnostic data.

<h3 id="orderby">Order By (-orderby)</h3>
This parameter allows you to define the order of nodes within all individual trees. This does not affect the order of the trees within the forest itself, which is the result of a 2D rectangle packing algorithm.

At the time of writing there are six options, comprised of three order types ascending and the same three order types descending. Each type will be discussed along with an example output in Zabbix for that order by clause.

Order by clauses can be chained so that multiple clauses can be given. e.g. ```zabbix-map -orderby "children, descendantsDesc```. In the previous example the nodes will be ordered according to the number of children under each node and where two or mode nodes have the same number of children they will then be ordered within their group according to the number of descendants they each have in descending order.

<h4>Order By Blank</h4>
If the order by clause is not set then the trees are presented in the order that they are output from the Zabbix API. The image below shows a selected sample of data with no order by clause applied.

[[/images/OrderByBlank.png|Example map with no order by clause applied]]  
_Example map with no order by clause applied_

<h4>Order By Children</h4>
This orders each tree and each sub tree according to the number of nodes immediately below the parent node. As with all order by clauses, this clause is applied at all levels of all sub trees and not just at the root level of each tree. Our selected example map is shown below with this order by clause applied.

[[/images/OrderByChildren.png|Example map with Children order by clause applied]]  
_Example map with order by children applied_

While it is difficult to see the host details at this magnification factor, the host 10.17.104.87 which has three children nodes below it is on the furthest right. Where two or more subtrees have identical order by results (e.g. the nodes with zero children, or the two psuedo hubs with two children each) the order of the nodes should remain the same as if there was no order by clause applied between them, unless there are additional order by clauses as they can be chained (see later).

You should also note that the order of the nodes line1-packaging and 10.17.104.102 respective to their shared parent follows the requirement of the order by clause thereby demonstrating that the order by clause is applied at all levels of all trees.

<h4>Order By ChildrenDesc</h4>
This is the same as order by children but in descending order.

[[/images/OrderByChildrenDesc.png|Example map with Children descending order by clause applied]]  
_Example map with order by children descending applied_

Now you will note that host 10.17.104.87 which has three children nodes below it is on the furthest left position. You should also note that the other two sub trees with two children each at the level below them are to the right of host 10.17.104.87 but their respective order to each other is unchanged compared to order by children. This is an important distinction because it means that it is not true to say that order by children and order by children descending are the reverse of each other.

You should also note that just as with order by children, the order of the nodes line1-packaging and 10.17.104.102 respective to their shared parent follows the requirement of the order by clause thereby reinforcing that the order by clause is applied at all levels of all trees.

<h4>Order By Descendants</h4>
This orders each tree and each sub tree according to the total number of descendant nodes that exist regardless of how many levels (how deep) those nodes appear. Whereas order by children only looks at the number of nodes immediately below a node, order by descedants looks at the total number of nodes including children, grandchildren, great grandchildren, etc.

[[/images/OrderByDescendants.png|Example map with Descendants order by clause applied]]  
_Example map with norder by descendants applied_

In the example image above you see multiple nodes below the root node which each have zero children, and by extension zero descendants. Then we have three sub trees on the right of the image starting left to right with node (host) 10.17.104.87 which has a total of three children, and by extension a total of three descendants. Next we have the first pseudo hub which has two children and a total of six descendants, and finally we have the next pseudo hub with two children and a total of seven descendants. 

Because in this example the two subtrees rooted on pseudo hubs have different numbers of descendants to each other, their order is set by the order by clause and not the order in which they were exported from the Zabbix API.

<h4>Order By DescendantsDesc</h4>
This is the same as order by descendants except in descending order.

[[/images/OrderByDescendantsDesc.png|Example map with Descendants descending order by clause applied]]  
_Example map with norder by descendants descending applied_

<h4>Order By Generations</h4>
Order the trees and sub trees according the number of generations below each node. This orders the trees according to their vertical depth and can produce more aesthetically pleasing designs. This clause ignores the total number of nodes in each sub tree and only considers how deep each sub tree happens to be.

[[/images/OrderByGenerations.png|Example map with generations order by clause applied]]  
_Example map with norder by generations applied_

In this example we see that the two subtrees rooted by pseudo hubs each have the same number of generations and so their order is not affected in respect of each other. Note also that the sub tree 10.17.104.102 is to the left of the sub tree line1-packaging

<h4>Order By GenerationsDesc</h4>
The same as order by generations except in descending order.

[[/images/OrderByGenerationsDesc.png|Example map with generations order by clause applied]]  
_Example map with norder by generations applied_

Note that the sub tree 10.17.104.102 is to the right of the sub tree line1-packaging.

<h4>Clause Chaining</h4>
It is possible to chain multiple clauses together so that we can define the order of our subtrees much more clearly. An example of a chained clause is shown here:  

```zabbix-map -orderby "children,descendants"```

In this example zabbix map will order all of the sub trees according to the number of children below each node. Once this process is complete it will then check for any groups of sub trees where the number of children does not affect the order (for example where multiple sub trees have the same number of children) and then attempt to order them by descendants.  

As an example lets look again at this image from earlier where we applied the children order by clause to our data sample.  

[[/images/OrderByChildren.png|Example map with Children order by clause applied]]  
_Example map with order by children applied_

You will note that all of the sub trees are ordered according to the number of children immediately below them, however two nodes called "Pseudo hub" below the root node 10.17.97.11 which each have two children. These two subtrees are not ordered against each other. Let's update our example to filter by children and then descendants.

[[/images/OrderByChildrenDescendants.png|Example map with Children and Descendants order by clauses applied]]  
_Example map with order by children, descendants applied_

While the output looks no different, the order is now set according to both filters in the given sequence. We will not change the descendants clause to descendants descending to demonstrate this.

[[/images/OrderByChildrenDescendantsDesc.png|Example map with Children and Descendants descending order by clauses applied]]  
_Example map with order by children, descendants descending applied_

Here we now see that the two nodes called "Pseudo hub" below the root node 10.17.97.11 have changed their respective positions so that they follow the order for descendants descending respective to each other. Note that this will not affect the order that was set previously respective to other nodes as a result of the children order by clause.

<h3 id="padding">Padding (-padding)</h3>
This is the spacing between each tree within the forest, it has not impact on the spacing between hosts within a tree (see Node Spacing). Remembering that a tree is and one or more interconnected hosts then we can see from the image below that we have three trees in our forest. The top tree has four hosts and the remaining two trees have one host each. The image shows paddings at their default value (50.0 on all four faces).

[[/images/PaddingDefault.png|Default Padding]]  
_Default padding_

The previous image shows a padding value of 50.0 in all four directions. This could be explicitly set at the command line in the following way:

```zabbix-map -padding "50.0, 50.0, 50.0, 50.0"```

The four terms refer to the top padding, right padding, bottom padding, left padding in that order. If we set the top padding to zero with the command ```zabbix-map -padding "0.0, 50.0, 50.0, 50.0"``` then the map would appear as follows.

[[/images/PaddingZeroTop.png|Padding zero at the top]]  
_Padding is zero at the top_

You can see that the top of the top tree is against the border of the map, however there is space between that tree and the trees below as a product of the bottom padding.

<h3 id="nodespace">Node Spacing (-nodespace)</h3>
This is the spacing between nodes (hosts) within a tree, it has no impact on the spacing between trees (see Padding). Remembering that a tree is and one or more interconnected hosts then we can see from the image below that we have three trees in our forest. The top tree has four hosts and the remaining two trees have one host each. The image shows node spacing set to its default values (100.0 on both axis).

[[/images/NodeSpaceDefault.png|Default Node Spacing]]  
_Default node spacing_

The previous image shows a node spacing value of 100.0 on both axis. This could be explicitly set at the command line in the following way:

```zabbix-map -nodespace "100.0, 100.0"```

The two terms refer to the x axis space, y axis space in that order. If we reduce the node space to zero on the x axis with the command ```zabbix-map -nodespace "0.0, 100.0"``` then the map would appear as follows.

[[/images/NodeSpace_0_100.png|Node Spacing is zero on the X axis]]  
_Node space zero on the X axis_

If we now set teh node space to zero on both axis with the command ```zabbix-map -nodespace "0.0, 0.0"``` then the map would appear as follows.

[[/images/NodeSpace_0_0.png|Node Spacing is zero on both axis]]  
_Node space zero on both axis_

<h3 id="phosts">Pseudo Hosts (-phosts)</h3>
Zabbix has multiple ways to identify and find host devices. Once a host is identified it is then stored in the internal database. zabbix-map uses the data from LLDP (Link Layer Discovery Protocol) to discover what devices a given host is connected to, and then attempts to connect the hosts that are in the zabbix database with each other using this LLDP data. The LLDP data usually includes devices not currentl identified within Zabbix, be that because they are in a different subnet or VLAN than is currently being scanned, or because they are out of scope of the discovery filters. 

if phosts is set to zero (0) then these additional hosts are ignored and only the ones that are within Zabbix will be shown on the map. If phosts is set to 1 (default value) then the additional devices discovered via LLDP will be shown on the map as pseudo hosts.

[[/images/phosts_1.png|Pseudo hosts are enabled]]  
_Pseudo hosts are enabled_

In the previous image the pseudo hosts function is enabled. All of the hosts shown on the map exist in the Zabbix database with the exception of the furthest right child of the first tree. You can see in this case that the IP address is not known and instead the chassis Id (in this case the device MAC address) is shown instead.

<h3 id="phubs">Pseudo Hubs (-phubs)</h3>
Pseudo hubs can be used to show connections when more than two devices are shown connected together. This can be because the devices are connected through a hub (rather than a switch) or because the switch to which the devices are connected does not report LLDP information (e.g. VMWare vSwitches do not report LLDP data). 

In the image below you can see that two pseudo hubs have been inserted into the map to show the connections between three different devices (the third device is off screen in both cases but the connecting link is visible).

[[/images/pseudohubs.png|Pseudo hubs]]  
_Example pseudo hubs_

<h3 id="ll">Link Labels (-ll)</h3>
Link Labels. Default value is 0, where value is set to 1 all links between hosts will be populated with labels that show the port allocations on either side of the link. The order of text in the label is guaranteed to be correct in relation to the position of the connected hosts.

[[/images/LinkLabels.png|Link Labels]]  
_Example link labels_

<h3 id="username">Username (-u)</h3>
This is the username for the Zabbix server account which has the ability to read and write data to the JSON API, and has authority to create and delete maps. The default Admin username could be supplied by the command: 

```zabbix-map -u Admin``` or ```zabbix-map -u "Admin"```.

<h3 id="password">Password (-p)</h3>
This is the password for the Zabbix server account which has the ability to read and write data to the JSON API, and has authority to create and delete maps. The password is supplied in clear text and could be provided with the following command:

```zabbix-map -p P@$$word1``` or ```zabbix-map -p P@$$word1"```. 

Providing both the username and password would look like this:

```zabbix-map -u "Admin" -p "P@$$word1"```