## usage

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
			<td>-ep</td>
			<td>API End Point. Default http://localhost/api_jsonrpc.php</td>
		</tr>
		<tr>
			<td>-map</td>
			<td>name of the map in Zabbix. Will overwrite if existing.</td>
		</tr>
		<tr>	
			<td>-ip</td>
			<td>Can take multiple address or ranges. Must be comma seperated.<br/>
			Can have single addresses (E.g. 192.168.4.1)<br/>
			or hyphenated ranges (E.g. 192.168.4.0-.128 or 192.168.4.0-5.0)<br/>
			or CIDR ranges (E.g. 192.168.4.0/24)</td>
		</tr>
		<tr>	
			<td>-src</td>
			<td>Data source for the map {api,file}.</br>
			if taken from file then cache file is source.<br/>
			if api then data comes from live data and cache file is used to store results.</td>
		</tr>
		<tr>
			<td>-out</td>
			<td>Where the resulting map should be outputted {api, bmp}.<br/>
			If api then resultant map is sent to Zabbix.<br/>
			If bmp then resultant map is output as a bitmap file in the local folder.<br/>
			Bitmap renderer is entirely internal to this code so do not expect it to be comparible<br/>
			to the Zabbix rendered map.</td>
		</tr>
		<tr>	
			<td>-cache</td>
			<td>name of the cache file.</td>
		</tr>
		<tr>	
			<td>-orderby</td>
			<td>One or more order by values. Used to order host nodes.<br/>
			descendants: order by number of descendants at all levels below subject node.<br/>
			children: order by number of children at one level below subject node.<br/>
			generations: order by number levels (generations) below subject node.<br/>
			For any order value suffix 'Desc' to reverse order. <br/>
			Chain multiple orders with spaces. <br/>
			example: <code>-orderby "descendants childrenDesc"</code></td>
		</tr>
		<tr>	
			<td>-padding</td>
			<td>padding of each tree. Applied to sides counter clockwise from north position. Four values required if given. Comma separated.<br/> example: <code>-padding "100.0, 50.0, 100.0, 50.0"</code></td>
		</tr>
		<tr>	
			<td>-nodespace</td>
			<td>Spacing between nodes within the map. Assumes nodes have zero size themselves. Two values required if given. X axis first, Y axis second.<br/>example: <code>-nodespace "100.0, 50.0"</code></td>
		</tr>
		<tr>	
			<td>-u</td>
			<td>Username to be used for the connection to Zabbix server. Plaintext.</td>
		</tr>
		<tr>	
			<td>-p</td>
			<td>Password to be used for the given Zabbix server user. Plaintext.</td>
		</tr>
	</tbody>
</table>

 -ep 			API End Point. default http://localhost/api_jsonrpc.php
 -map 			name of the map in Zabbix. Will overwrite if existing.
 -ip			IP address(es) of hosts to be included in the map.
			Can take multiple address or ranges. Must be comma seperated.
			Can have single addresses (E.g. 192.168.4.1)
			or hyphenated ranges (E.g. 192.168.4.0-.128 or 192.168.4.0-5.0)
			or CIDR ranges (E.g. 192.168.4.0/24)
 -src			Data source for the map {api,file}.
			if taken from file then cache file is source.
			if api then data comes from live data and cache file is used to store results.
 -out			Where the resulting map should be outputted {api, bmp}.
			if api then resultant map is sent to Zabbix
			if bmp then resultant map is output as a bitmap file in the local folder
			bitmap renderer is entirely internal to this code so do not expect it to be comparible
			to the Zabbix rendered map. NOT IMPLEMENTED IN THIS CLONE! See zabbix-map-with-render
 -cache			name of the cache file.
 -orderby		One or more order by values. Used to order host nodes.
			descendants: order by number of descendants at all levels below subject node.
			children: order by number of children at one level below subject node.
			generations: order by number levels (generations) below subject node.
			For any order value suffix 'Desc' to reverse order. 
			Chain multiple orders with spaces. 
			example: -orderby "descendants childrenDesc"
 -padding		padding of each tree. Applied to sides counter clockwise from north position.
			Four values required if given. comma separated example: -padding "100.0, 50.0, 100.0, 50.0"
 -nodespace		Spacing between nodes within the map. Assumes nodes have zero size themselves.
			Two values required if given. X axis first, Y axis second.
			example: -nodespace "100.0, 50.0"
 -u			Username to be used for the connection to Zabbix server.
 -p			Password to be used for the given Zabbix server user.
