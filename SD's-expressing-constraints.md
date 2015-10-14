[Some intro text]

* Stuff about three types of ElementDefinitions
	* Root (or first)
	* Slice intro
	* Normal ElementDefinition

<table>
<tr><td>representation</td><td>prohibited (in both snapshot and differentials)</td></tr>
<tr><td>name</td><td>
<tr><td>short</td><td>This element is overridden by the value in the differential</td></tr>
<tr><td>definition</td><td>This element is overridden by the value in the differential, unless the text in the differential starts with three periods (`...`), in which case the text in the differential is added to the text in the base.</td></tr>
<tr><td>comments<td>This element is overridden by the value in the differential, unless the text in the differential starts with three periods (`...`), in which case the text in the differential is added to the text in the base.</td></tr>
<tr><td>requirements<td>This element is overridden by the value in the differential, unless the text in the differential starts with three periods (`...`), in which case the text in the differential is added to the text in the base.</td></tr>
<tr><td>alias</td><td>Add any aliases that is present in the differential but not in the base.</td></tr>
<tr><td>min</td><td>The value in the differential will override the value in base, but it must be equal to or higher than the value in base.</td></tr> 
<tr><td>max</td><td>The value in the differential will override the value in base, but it must be equal to or lower than than the value in base.</td></tr> 
<tr><td>fixed</td><td>Overridden by the value in the differential</td></tr>
<tr><td>pattern</td><td>Overridden by the value in the differential</td></tr>
<tr><td>example</td><td>Overridden by the value in the differential</td></tr>
<tr><td>maxLength</td><td>Overridden by the value in the differential, but must be equal or smaller than the value in the base.</td></tr>
</table>


Note:
eld-11: Binding can only be present for coded elements, string, and uri (xpath: not(exists(f:binding)) or