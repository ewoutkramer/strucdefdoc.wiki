StructureDefinitions that define the content of core resources and datatypes can be recognized by the following elements in StructureDefinition:

* `StructureDefinition.url` takes the form `http://hl7.org/fhir/StructureDefinition/<typename>`
* `StructureDefinition.kind` is set to either `datatype` or `resource`.
* `StructureDefinition.constrainedType` is not present

### `base` element: Expressing the Resource and Datatype hierarchy 
Even though these SD's do not express constraints, the value of `StructureDefinition.base` is still significant and names the base class of the given core type. Examples are:

* "DomainResource" for all domain resources like Patient, Procedure, etcetera
* "Resource" for the non-domain resources Binary, Bundle and Parameters and the abstract "DomainResource" itself.
* "Resource" has no base (well it shouldn't, it has an invalid url currently).
* "Money" has a base "Quantity", while Quantity has Element as its base
* "Element" is an abstract type which acts as the base type for all datatypes

Resource, DomainResource and Element are abstract types and do not themselves occur in FHIR payload, and as such have their `StructureDefinition.abstract` set to `true`. Resource and Element are respectively the root of the resource and datatype hierarchy and have no `StructureDefinition.base` 

>Well, in fact the base for Resource is currently set to the incorrect value "http://hl7.org/fhir/StructureDefinition/".
 
These SD's have two sets of ElementDefinitions. One is the `snapshot` containing the full definition of the type, including inherited members (so DomainResource would for example repeat the definition of `meta` that is defined in Resource). There's also a `differential` which only lists the elements that are added to the base by that type and so would start out with `text` for DomainResource and `identifier` for Patient.

### The root ElementDefinition
In fact, both `snapshot` and `differential` contain a "root" ElementDefinition, always the first in the list, which contains definitional data for the whole type. Here's you'll find the short description of the type, it's definition and mapping to other standards. Notable details are:
* `ElementDefinition.path` is set to the name of the type
* `ElementDefinition.min` is 0 and `ElementDefinition.max` is unbounded ('*')
* `ElementDefinition.type` is a single type containing the code for the base type of the type defined (so mimics `StructureDefinition.base`, but is a code instead of an uri). The root elements for the types "Resource" and "Element" (having no base) have no `ElementDefinition.type`.

<table><tbody>
<tr><td>name</td><td>prohibited</td></tr>
<tr><td>slicing
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
label
</td>
<td>
optional
</td>
</tr>
<tr>
<td>
short/definition
</td>
<td>
required
</td>
</tr>
<tr>
<td>
requirements/<br /> comments/alias
</td>
<td>
optional
</td>
</tr>
<tr>
<td>
base
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
nameReference
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
defaultValue[x]
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
meaningWhenMissing
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
fixed[x]
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
pattern[x]
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
example[x]
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
minValue[x]
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
maxValue[x]
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
maxLength
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
mustSupport
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
isModifier
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
isSummary
</td>
<td>
prohibited
</td>inding
</td>
<td>
prohibited
</td>
</tr>
<tr>
<td>
constraint/mapping
</td>
<td>
prohibited
</td>
</tr>
</tbody>
</table>

### Defining the elements of the type
After this root ElementDefinition, there will be an ElementDefinition for each member of the type. Each will have an `ElementDefinition.path` that is rooted in the name of the type itself. Examples are:

* `Patient.identifier`
* `Patient.contact`
* `Patient.contact.name`

Each path will appear exactly once (phrased differently: there is no slicing in definitions). Since resources and datatypes are not flat structures, the paths will introduce and "travel into" complex components within the type (here: `Patient.contact`), but obviously not into the core datatypes themselves, so the definition of `Patient.identifier` is not repeated here.

### Complex elements
These complex components are themselves of type `BackboneElement`. The contents of these complex components are rendered differently in the snapshot and the differential: the snapshot repeats all members of the BackboneElement, whereas the differential just contains the relevant elements that make up the component. 

[One surprising fact here is that though the differential introduces the complex component, it does not state its type (BackboneElement), but since there is no real base definition (we're defining a new resource after all), it's impossible to deduct this when processing the differential, and this must be hard-coded. I think this is incorrect] 

Complex components do not introduce a new FHIR datatype, but do imply the introduction of a new local anonymous datastructure, which require naming by many programming languages (and UML). An example is the group of elements called "Contact" in "Patient.contact". This logical type is given using an extension:

    "extension": [{
        "url": "http://hl7.org/fhir/StructureDefinition/structuredefinition-explicit-type-name",
        "valueString": "Contact"
    }],

In the core spec UML diagrams, this type name is rendered on the Class that represents the complex component. Model generators for most programming languages can use this name to generate classes for the nested constructs.

> As an aside, the abstract `BackboneElement` comtains only one additional element compared to `Element`: `modifierExtension`. Because only DomainResources and BackboneElement allow a `modifierExtension`, modifier extensions cannot appear on datatypes and non-domain resources like Bundle. Normal extensions are defined on `DomainResource` and `Element` and so may appear in all DomainResources, all datatypes and all complex components.

### Primitive value elements
Finally, the definition of FHIR primitive types deserve mention as there are  SD's for primitives like `string` and `base64binary`. Remember that even FHIR primitive types can have extensions, so follow the same pattern as more complex types like `HumanName` (and are in fact, based on `Element`). The only noteworthy element in the definition of a primitive type is the introduction of the `value` element. This is the actual primitive, verbatim value and is rendered in XML as an attribute. Only a primitive type's `value` has its `ElementDefinition.attribute` set to `xmlAttribute`. It does *not* have a `ElementDefinition.type`, but this can easily be derived from the `path` of the first root ElementDefinition.

### Obtaining the definitions
All `StructureDefinitions` for the types can be found on the FHIR specification website (as a link under the representation for each type) or in the files `profiles-types` and `profiles-resources` in `validation.zip` that is distributed in the download of the specification. These files contain `Bundle` resources which contain a `StructureDefinition` for each and every type and resource.

