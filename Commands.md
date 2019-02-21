Command			|	Parameters										
:---			|	:---										
<a id="KnxTx_Cmnd">	</a>	KnxTx_Cmnd\<x\>	|	`0` or `1` = send command using slot \<x\> set in KNX Menu at KNX_TX										
<a id="KnxTx_Val">	</a>	KnxTx_Val\<x\>	|	`<value>` = send float value using slot \<x\> set in KNX Menu at KNX_TX										
<a id="KNX_ENABLED">	</a>	KNX_ENABLED	|	Status of KNX Communications<BR>`0` = set to Disable<BR>`1` = set to Enable										
<a id="KNX_ENHANCED">	</a>	KNX_ENHANCED	|	Status of Enhanced mode for KNX Communications<BR>`0` = set to Disable<BR>`1` = set to Enable										
<a id="KNX_PA">	</a>	KNX_PA	|	KNX Physical Address<BR>`0.0.0` = address not set<BR>`x.x.x` = set the device address (example `1.1.0`)										
<a id="KNX_GA">	</a>	KNX_GA	|	Return the amount of Group Address to Send Data/Commands configured										
<a id="KNX_GA">	</a>	KNX_GA\<x\>	|	Setup Group Address to Send Data/Commands (\<x\> = KNX Group Address number)<BR>`1` = return configuration of GA\<x\><BR>`<option>, <area>, <line>, <member>` to set configuration of GA\<x\><BR>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- `<option>` = see table below for OPTION list<BR>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- `<area>, <line>, <member>` = KNX Address to Send Data/Commands<BR>										
<a id="KNX_CB">	</a>	KNX_CB	|	Return the amount of Group Address to Receive Data/Commands configured										
<a id="KNX_CB">	</a>	KNX_CB\<x\>	|	Setup Group Address to Receive Data/Commands <BR>`1` = return configuration of CB\<x\><BR>`<option>, <area>, <line>, <member>` to set configuration of CB\<x\><BR>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- `<option>` = see table below for OPTION list<BR>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- `<area>, <line>, <member>` = KNX Address to Receive Data/Commands										
														
OPTION	|	Value	|	OPTION	|	Value	|	OPTION	|	Value	|	OPTION	|	Value
:---	|	---	|	:---	|	---	|	:---	|	:---	|	:---	|	---
1	|	Relay 1	|	9	|	Button 1	|	17	|	TEMPERATURE	|	25	|	ENERGY_TOTAL
2	|	Relay 2	|	10	|	Button 2	|	18	|	HUMIDITY	|	26	|	KNX_SLOT1
3	|	Relay 3	|	11	|	Button 3	|	19	|	ENERGY_VOLTAGE	|	27	|	KNX_SLOT2
4	|	Relay 4	|	12	|	Button 4	|	4	|	ENERGY_CURRENT	|	28	|	KNX_SLOT3
5	|	Relay 5	|	13	|	Button 5	|	21	|	ENERGY_POWER	|	29	|	KNX_SLOT4
6	|	Relay 6	|	14	|	Button 6	|	22	|	ENERGY_POWERFACTOR	|	30	|	KNX_SLOT5
7	|	Relay 7	|	15	|	Button 7	|	23	|	ENERGY_DAILY	|	255	|	EMPTY
8	|	Relay 8	|	16	|	Button 8	|	24	|	ENERGY_START	|			