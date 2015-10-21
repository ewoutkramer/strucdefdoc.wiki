StructureDefinitions that define the content of core resources and datatypes can be recognized by the fact that the `StructureDefinition.constrainedType` is not present and kind is either 'datatype' or 'resource'. This is how the elements from StructureDefinition are used in the context of defining types and resources:

<table>
<tr><td>url</td><td>required, takes the form `http://hl7.org/fhir/StructureDefinition/<typename>`</td></tr> 
<tr><td>kind</td><td>required, and set to either `datatype` or `resource`</td></tr>
<tr><td>constrainedType</td><td>prohibited&dagger;</td>
<tr><td>abstract</td><td>optional (see section about `base` below)</td>
<tr><td>contextType</td><td>prohibited</td>
<tr><td>context</td><td>prohibited</td>
<tr><td>base</td><td>optional (see section about `base` below)</td></tr>
</table>

&dagger;Note that some core datatypes (for example markdown, oid and Age) are in fact constraints, and do have their `constrainedType` set. See also the section on FHIR types in [[FHIR-typesystem]] 

### `base` element: Expressing the Resource and Datatype hierarchy 
Even though these SD's do not express constraints, the value of `StructureDefinition.base` is still significant and names the base class of the given core type. Examples are:

* "DomainResource" for all domain resources like Patient, Procedure, etcetera
* "Resource" for the non-domain resources Binary, Bundle and Parameters and the abstract "DomainResource" itself.
* "Resource" has no base (well it shouldn't, it has an invalid url currently).
* "Money" has a base "Quantity", while Quantity has Element as its base
* "Element" is an abstract type which acts as the base type for all datatypes

Resource, DomainResource and Element are abstract types and do not themselves occur in FHIR payload, and as such have their `StructureDefinition.abstract` set to `true`. Resource and Element are respectively the root of the resource and datatype hierarchy and have no `StructureDefinition.base` 

>Well, in fact the base for Resource is currently set to the incorrect value "http://hl7.org/fhir/StructureDefinition/". See gForge tracker item #8852.
 
These SD's have two sets of ElementDefinitions. One is the `snapshot` containing the full definition of the type, including inherited members (so DomainResource would for example repeat the definition of `meta` that is defined in Resource). There's also a `differential` which only lists the elements that are added to the base by that type and so would start out with `text` for DomainResource and `identifier` for Patient.

### First ElementDefinition
Both `snapshot` and `differential` contain a "root" ElementDefinition, always the first in the list, which contains data elements describing the whole type. Here's you'll find the short description of the type, it's definition and mapping to other standards. Notable details are:

<table>
<tr><td>path</td><td>required, and set to the name of the type</td></tr>
<tr><td>name</td><td>prohibited</td></tr>
<tr><td>label</td><td>optional</td></tr>
<tr><td>code</td><td>optional</td></tr>
<tr><td>slicing</td><td>prohibited</td></tr>
<tr><td>short/definition</td><td>required</td></tr>
<tr><td>requirements/<br /> comments/alias</td><td>optional</td></tr>
<tr><td>min/max</td><td>required and fixed to 0..* (unbounded)</td></tr>
<tr><td>base</td><td>prohibited</td></tr>
<tr><td>type</td><td>required, a single type containing the code for the base type of the type defined (so mimics `StructureDefinition.base`, but is a code instead of an uri). The root elements for the types "Resource" and "Element" (having no base) have no `ElementDefinition.type`.</td></tr>
<tr><td>nameReference</td><td>prohibited</td></tr>
<tr><td>defaultValue[x]</td><td>prohibited</td></tr>
<tr><td>meaningWhenMissing</td><td>prohibited</td></tr>
<tr><td>fixed[x]/<br>pattern[x]</td><td>prohibited</td></tr>
<tr><td>example[x]</td><td>prohibited</td></tr>
<tr><td>minValue[x]/<br>maxValue[x]</td><td>prohibited</td></tr>
<tr><td>maxLength</td><td>prohibited</td></tr>
<tr><td>condition</td><td>prohibited</td></tr>
<tr><td>constraint</td><td>optional</td></tr>
<tr><td>mustSupport</td><td>prohibited</td></tr>
<tr><td>isModifier</td><td>prohibited</td></tr>
<tr><td>isSummary</td><td>prohibited</td></tr>
<tr><td>binding</td><td>prohibited</td></tr>
<tr><td>mapping</td><td>prohibited</td></tr>
</table>

### Following elements
After this root ElementDefinition, there will be an ElementDefinition for each member of the type. Each will have an `ElementDefinition.path` that is rooted in the name of the type itself. Examples are:

* `Patient.identifier`
* `Patient.contact`
* `Patient.contact.name`

Each path will appear exactly once (phrased differently: there is no notion if 'slicing' in base definitions).

The meaning of each element in these ElementDefinitions are:

<table>
<tr><td>path</td><td>required, and is the full path of the element, including the root (which is the type as given in the first ElementDefinition)</td></tr>
<tr><td>name</td><td>optional</td></tr>
<tr><td>label</td><td>optional</td></tr>
<tr><td>code</td><td>optional</td></tr>
<tr><td>slicing</td><td>prohibited</td></tr>
<tr><td>short/definition</td><td>required</td></tr>
<tr><td>requirements/<br /> comments/alias</td><td>optional</td></tr>
<tr><td>min/max</td><td>required</td></tr>
<tr><td>base</td><td>prohibited</td></tr>
<tr><td>type</td><td>required, type of the element or set to `BackboneElement` for complex elements (see below)</td></tr>
<tr><td>nameReference</td><td>optional</td></tr>
<tr><td>defaultValue[x]</td><td>optional</td></tr>
<tr><td>meaningWhenMissing</td><td>optional</td></tr>
<tr><td>fixed[x]/<br>pattern[x]</td><td>prohibited</td></tr>
<tr><td>example[x]</td><td>prohibited</td></tr>
<tr><td>minValue[x]/<br>maxValue[x]</td><td>prohibited</td></tr>
<tr><td>maxLength</td><td>prohibited</td></tr>
<tr><td>condition</td><td>optional</td></tr>
<tr><td>constraint</td><td>optional</td></tr>
<tr><td>mustSupport</td><td>prohibited</td></tr>
<tr><td>isModifier</td><td>optional</td></tr>
<tr><td>isSummary</td><td>optional</td></tr>
<tr><td>binding</td><td>optional. Note: Binding can only be present for coded elements, string, and uri</td></tr>
<tr><td>mapping</td><td>optional</td></tr>
</table>
 
### Complex elements
Since resources and datatypes are not flat structures, sometimes the paths will introduce and "travel into" complex components within the type (here: `Patient.contact`). These complex components are themselves of type `BackboneElement`. The contents of these complex components are rendered differently in the snapshot and the differential: the snapshot repeats all members of the BackboneElement, whereas the differential just contains the relevant elements that make up the component. 

>One surprising fact here is that though the differential introduces the complex component, it does not state its type (BackboneElement), but since there is no real base definition (we're defining a new resource after all), it's impossible to deduct this when processing the differential, and this must be hard-coded. I think this is incorrect. See gForge tracker item #8828. 

Complex components do not introduce a new FHIR datatype, but do imply the introduction of a new local anonymous datastructure, which require naming by many programming languages (and UML). An example is the group of elements called "Contact" in "Patient.contact". This logical type is given using an extension:

    "extension": [{
        "url": "http://hl7.org/fhir/StructureDefinition/structuredefinition-explicit-type-name",
        "valueString": "Contact"
    }],

In the core spec UML diagrams, this type name is rendered on the Class that represents the complex component. Model generators for most programming languages can use this name to generate classes for the nested constructs.

> As an aside, the abstract `BackboneElement` comtains only one additional element compared to `Element`: `modifierExtension`. Because only DomainResources and BackboneElement allow a `modifierExtension`, modifier extensions cannot appear on datatypes and non-domain resources like Bundle. Normal extensions are defined on `DomainResource` and `Element` and so may appear in all DomainResources, all datatypes and all complex components.

### value[x] of type "*"
Most choice elements have a limited set of possible choices, e.g. Observation.value[x]. However in a few special cases (for example Parameters.parameter.value[x]) *any* datatype is acceptable as a choice. In the specification an asterix ("*") is shown as the type for such elements and the ElementDefinition will contain a list of `type` elements, one for each allowed datatype.

### Reference(X|Y|Z) and Reference(Any)
Much like choice types, an element that is a reference to another resource can specify the type of resource that can be referenced. In many cases this is a limited list (e.g. Observation.performer), but in a few cases a generic reference is needed, for example in List.entry.item.

In the definition of a reference element, such a list is defined by giving the canonical urls for the allowed resource types in the <profile> element, like so:

	<type>
		<code value="Reference"/>
        <profile value="http://hl7.org/fhir/StructureDefinition/Practitioner"/>
    </type>
    <type>
        <code value="Reference"/>
        <profile value="http://hl7.org/fhir/StructureDefinition/Organization"/>
    </type>

Notice that this is the only case where the profile is not actually as profile, but a base definition of a core resource. But these could turn into real constraint profiles when the reference is supposed to be to a constrained version of a resource (e.g. PatientUsLab).

For references pointing to "any" resource, the common base type for all resources is used:

	<type>
		<code value="Reference" />
		<profile value="http://hl7.org/fhir/StructureDefinition/Resource" />
	</type>

### Elements that are Resources
Although normally Resources reference each other, there are a few cases where one resource *contains* another Resource. Most obviously this is the case for DomainResource.contained, but there are others, like Parameters.parameter.resource.

In this case, the type is not a Reference, but the resource itself:

	<element>
		<path value="Parameters.parameter.resource"/>
		<type>
			<code value="Resource"/>
		</type>
	</element>

### Constrained datatypes
There is a set of constrained datatypes

[TODO: describe the way all types are rendered as <type> + <code>/<profile>, there are many permutations. Then refer to this from the constrained SD page because the same logic holds. Then describe the algorithm to match diff.type to base.type and see whether it is legal]


 
### Primitive value elements
Finally, the definition of FHIR primitive types deserve mention as there are  SD's for primitives like `string` and `base64binary`. Remember that even FHIR primitive types can have extensions, so follow the same pattern as more complex types like `HumanName` (and are in fact, based on `Element`). The only noteworthy element in the definition of a primitive type is the introduction of the `value` element. This is the actual primitive, verbatim value and is rendered in XML as an attribute. Only a primitive type's `value` has its `ElementDefinition.attribute` set to `xmlAttribute`. It does *not* have a `ElementDefinition.type`, but this can easily be derived from the `path` of the first root ElementDefinition.

>Note: this behaviour is going to change in an update of the spec, where primitives *will* have a `type` element, which has an extension stating the json and xml type to be used to represent the primitive. See gForge tracker item #8639.

## Obtaining the definitions
All `StructureDefinitions` for the types can be found on the FHIR specification website (as a link under the representation for each type) or in the files `profiles-types` and `profiles-resources` in `validation.zip` that is distributed in the download of the specification. These files contain `Bundle` resources which contain a `StructureDefinition` for each and every type and resource.

