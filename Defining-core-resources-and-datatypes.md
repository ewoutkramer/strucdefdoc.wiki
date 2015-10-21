StructureDefinitions can be used to describe the definitions of (core) Resources and datatypes. The StructureDefinition contains a list of ElementDefinitions, one for each element in the type. Each such ElementDefinition will have an `ElementDefinition.path` that is rooted in the name of the type itself. Examples are:

* `Patient.identifier`
* `Patient.contact`
* `Patient.contact.name`

Each path will appear exactly once (phrased differently: there is no notion if 'slicing' in base definitions).

StructureDefinitions published with the specification have two sets of ElementDefinitions. One is the `snapshot` containing the full definition of the type, including inherited members (so DomainResource would for example repeat the definition of `meta` that is defined in Resource). There's also a `differential` which only lists the elements that are added to the base by that type and so would start out with `text` for DomainResource and `identifier` for Patient.

## StructureDefinition metadata
The metadata fields for StructureDefinition are described [here](http://hl7.org/fhir/structuredefinition.html#6.17.3.1), but a few of them deserve special attention and are listed below:

<table>
<tr><td>url</td><td>always present, takes the form `http://hl7.org/fhir/StructureDefinition/<typename>`</td></tr> 
<tr><td>kind</td><td>always present, and is set to either `datatype` or `resource`</td></tr>
<tr><td>constrainedType</td><td>not applicable&dagger;</td>
<tr><td>abstract</td><td>always present, set to `true` or `false`&Dagger;</td>
<tr><td>contextType</td><td>prohibited, used for defining extensions, so not applicable here</td>
<tr><td>context</td><td>prohibited, used for defining extensions, so not applicable here</td>
<tr><td>base</td><td>set to the base, not present on root types `Resource` and `Element`&Dagger;</td></tr>
</table>

&dagger;Note that some core datatypes (for example markdown, oid and Age) are in fact constraints, and *do* have their `constrainedType` set. See also the [section on FHIR types](FHIR-typesystem).

&Dagger;FHIR Resources and datatypes are part of a hierarchy, expressed by `base`. See the [section on FHIR types](FHIR-typesystem) for more information.


## First ElementDefinition
Both `snapshot` and `differential` contain a "root" ElementDefinition, always the first in the list, which contains data elements describing the whole type. Here's you'll find the short description of the type, it's definition and mapping to other standards. These are the relevant elements for the first ElementDefinition:

<table>
<tr><td>path</td><td>required</td></tr>
<tr><td>label</td><td>optional</td></tr>
<tr><td>code</td><td>optional</td></tr>
<tr><td>short/definition</td><td>required</td></tr>
<tr><td>requirements/<br /> comments/alias</td><td>optional</td></tr>
<tr><td>min/max</td><td>required and fixed to 0..* (unbounded)</td></tr>
<tr><td>type</td><td>required (except for base type Resource)</td></tr>
<tr><td>constraint</td><td>optional</td></tr>
<tr><td>isSummary</td><td>optional. [Why? EK]</td></tr>
<tr><td>mapping</td><td>optional</td></tr>

<tr><td><em>other elements</em></td><td>prohibited</td></tr>
</table>

For **resources**, and **non-constrained core datatypes**,  `path` contains the name of the type that is being defined and `type` the type it is based on (which is `Element` for the datatypes), e.g.

``` xml
	 <element>
            <path value="ValueSet"/>
			<!-- stuff left out -->
            <type>
              <code value="DomainResource"/>
            </type>
			<!-- stuff left out -->
	 </element>
```

For **constrained primitive datatypes**, like `markdown` (based on string) and `oid` (based on uri), the `path` contains the name of the type that is being constrained and `type` is always `Element'. For example this is taken from the StructureDefinition for oid (a constraint on uri):

```xml
	<element>
		<path value="uri"/>
        <short value="Primitive Type oid"/>
		<!-- stuff left out -->
        <type>
        	<code value="Element"/>
        </type>
		<base>...</base>
		<!-- stuff left out -->
    </element>
```

For the **constrained datatypes based on Quantity** both the `path` and `type` contains the name of the type that is being constrained (in this case Quantity). In addition, `name` is set to the name of the constrained datatype.

```xml
	<element>
    	<path value="Quantity"/>
        <name value="Age"/>
		<!-- stuff left out -->
        <type>
        	<code value="Quantity"/>
        </type>
		<base>...</base>
		<!-- stuff left out -->
	</element>
```

Note that since these two last definitions are actually constraints, the `element` will also have its `base` set.

### Following elements
The first ElementDefinition is followed by one ElementDefinition for each member of the type. The meaning of each element in these ElementDefinitions are:

<table>
<tr><td>path</td><td>required, and is the full path of the element, including the root (which is the type as given in the first ElementDefinition)</td></tr>
<tr><td>name</td><td>optional</td></tr>
<tr><td>label</td><td>optional</td></tr>
<tr><td>code</td><td>optional</td></tr>
<tr><td>short/definition</td><td>required</td></tr>
<tr><td>requirements/<br /> comments/alias</td><td>optional</td></tr>
<tr><td>min/max</td><td>required</td></tr>
<tr><td>type</td><td>required, type of the element or set to `BackboneElement` for complex elements (see below)</td></tr>
<tr><td>nameReference</td><td>optional</td></tr>
<tr><td>defaultValue[x]</td><td>optional</td></tr>
<tr><td>meaningWhenMissing</td><td>optional</td></tr>
<tr><td>condition</td><td>optional</td></tr>
<tr><td>constraint</td><td>optional</td></tr>
<tr><td>mustSupport</td><td>prohibited</td></tr>
<tr><td>isModifier</td><td>optional</td></tr>
<tr><td>isSummary</td><td>optional</td></tr>
<tr><td>binding</td><td>optional. Note: Binding can only be present for coded elements, string, and uri</td></tr>
<tr><td>mapping</td><td>optional</td></tr>
<tr><td><em>other elements</em></td><td>prohibited</td></tr>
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

[TODO: describe the way all types are rendered as `type` + `code`/`profile`, there are many permutations. Then refer to this from the constrained SD page because the same logic holds. Then describe the algorithm to match diff.type to base.type and see whether it is legal]

 
### Primitive value elements
Finally, the definition of FHIR primitive types deserve mention as there are  SD's for primitives like `string` and `base64binary`. Remember that even FHIR primitive types can have extensions, so follow the same pattern as more complex types like `HumanName` (and are in fact, based on `Element`). The only noteworthy element in the definition of a primitive type is the introduction of the `value` element. This is the actual primitive, verbatim value and is rendered in XML as an attribute. Only a primitive type's `value` has its `ElementDefinition.attribute` set to `xmlAttribute`. It does *not* have a `ElementDefinition.type`, but this can easily be derived from the `path` of the first root ElementDefinition.

>Note: this behaviour is going to change in an update of the spec, where primitives *will* have a `type` element, which has an extension stating the json and xml type to be used to represent the primitive. See gForge tracker item #8639.




## Obtaining the definitions
All `StructureDefinitions` for the types can be found on the FHIR specification website (as a link under the representation for each type) or in the files `profiles-types` and `profiles-resources` in `validation.zip` that is distributed in the download of the specification. These files contain `Bundle` resources which contain a `StructureDefinition` for each and every type and resource.

