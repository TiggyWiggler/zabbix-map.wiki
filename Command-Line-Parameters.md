## Usage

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

<h3 id="cache">Cache File Name</h3>
This is the name of the cache file that will either be written to (when parameter src is set to 'api') or read from (when parameter src is set to 'file'). If parameter src is set to 'api' and the file is already existing, the target file will be overwritten. if parameter src is set to 'file' and the file does not exist the code will silently fail. Example:  

```zabbix-map -cache "dev.jarray"```

[[/images/DevJarray.png|Cache file output]]  
_Cache file output_

If you are experiencing unexpected behaviour with zabbix map and the generated map sent to Zabbix is not as expected, be sure to take a copy of the last cache file and send it to the development team as this is a crucial piece of diagnostic data.

<h3 id="orderby">Order By</h3>
This parameter allows you to define the order of nodes within all individual trees. This does not affect the order of the trees within the forest itself, which is the result of a 2D rectangle packing algorithm.
