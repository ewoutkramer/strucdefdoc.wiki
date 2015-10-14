[Some intro text]

* Stuff about three types of ElementDefinitions
	* Root (or first)
	* Slice intro
	* Normal ElementDefinition

Todo:

verschil base/differential/snapshot/final result is not clear in table bewlo

<table>
<tr><td>representation</td><td>prohibited</td></tr>
<tr><td>name</td><td>?Can override a name, introduce a new name for each slice?</td></tr>
<tr><td>label</td><td>This element is overridden by the value in the differential</td></tr>
<tr><td>code</td><td>?Add any aliases that is present in the differential but not in the base?</td></tr> 
<tr><td>slicing</td><td>Discussed in the section on slicing below</td></tr>
<tr><td>short</td><td>This element is overridden by the value in the differential</td></tr>
<tr><td>definition</td><td>This element is overridden by the value in the differential, unless the text in the differential starts with three periods (`...`), in which case the text in the differential is added to the text in the base.</td></tr>
<tr><td>comments<td>This element is overridden by the value in the differential, unless the text in the differential starts with three periods (`...`), in which case the text in the differential is added to the text in the base.</td></tr>
<tr><td>requirements<td>This element is overridden by the value in the differential, unless the text in the differential starts with three periods (`...`), in which case the text in the differential is added to the text in the base.</td></tr>
<tr><td>alias</td><td>Only aliases that are present in the differential but not in the base.</td></tr>
<tr><td>min</td><td>The value in the differential will override the value in base, but it must be equal to or higher than the value in base.</td></tr> 
<tr><td>max</td><td>The value in the differential will override the value in base, but it must be equal to or lower than than the value in base.</td></tr> 
<tr><td>base</td><td></td></tr>
<tr><td>type</td><td>Discussed in the section on merging types below</td></tr>
<tr><td>defaultValue[x]</td><td>prohibited</td></tr>
<tr><td>meaningWhenMissing</td><td>prohibited</td></tr>
<tr><td>fixed</td><td>Overridden by the value in the differential</td></tr>
<tr><td>pattern</td><td>Overridden by the value in the differential</td></tr>
<tr><td>example</td><td>Overridden by the value in the differential</td></tr>
<tr><td>minValue[x]</td><td>Can only be used on ordered types, and must be larger than the minValue in base (if any)</td></tr>
<tr><td>maxValue[x]</td><td>Can only be used on ordered types, and must be smaller than the minValue in base (if any)</td></tr>
<tr><td>maxLength</td><td>Overridden by the value in the differential, but must be equal or smaller than the value in the base.</td></tr>
<tr><td>condition</td><td>TODO</td></tr>
<tr><td>constraint</td><td>Constraints from the differential will be added to the base</td></tr>
<tr><td>mustSupport</td><td>Will override base</td></tr>
<tr><td>isModifier</td><td>prohibited (only allowed in extension definitions)</td></tr>
<tr><td>isSummary</td><td>Will override base</td></tr>
<tr><td>binding</td><td>TODO</td></tr>
<tr><td>mapping</td><td>Only add mappings where the base has no mapping for the given mapping target (ElementDefinition.mapping.identity)</td></tr>
</table>


Note:
eld-11: Binding can only be present for coded elements, string, and uri (xpath: not(exists(f:binding)) or