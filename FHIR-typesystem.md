FHIR's type system consists of two major hierarchies: Resources and datatypes. To fully understand how StructureDefinitions refer to and use types, it is essential to go into some more details that might not be evident by readering the FHIR specification. 

## Resource hierarchy
The base type for all resources is the type **Resource**. It is an abstract type and has no `base`. Resource introduces basic properties like `meta` and `id`. It will never appear in instances, but is used as a `type` for elements that allow any resource, currently just `DomainResource.contained`, `Parameter.parameter.resource` and `Bundle.entry.resource`.

Is has a few concrete descendants (Bundle, Binary and Parameters), and one abstract descendant, DomainResource. These resources reference back to "parent class" Resource using their `base` element.

**DomainResource** is the base class for most of FHIR's bread-and-butter resources like Patient, Procedure and Condition. It introduces new elements `text`, `contained`, `extensions` and `modifierExtension`.

> Note that this means Bundles -not being derived from DomainResource- cannot have extensions, nor narrative nor contained resources!

## Datatype hierarchy
The datatype hierarchy starts at the abstract type **Element**, with its main element `extension`. It has no `base`.

Element is the direct base for numerous other types, amongst which the **basic primitives** (like boolean, time and string), the **complex datatypes** (Address, HumanName, Quantity) and **BackboneElement**.

The basic primitives are complemented by a set of **constrained primitives** (example markdown, which constrains string and oid, which constraints uri). These constrained primitives refer to the base primitives using their `base` and also mention the constrained type in `constrainedType`.

Although the constrained primitives logically derive from the base primitives, they cannot be substituted in elements that allow a choice in which the base type is included, but the constrained type is not. For example, `Patient.multipleBirth[x]` allows for an integer, but not positiveInt, so an actual instance value for this element needs to use `multipleBirthInteger`, not `multipleBirthPositiveInt`. An element that allows all choices (e.g. Parameters.parameter.value[x]), will include these constrained primitives, so `valuePositiveInt` is allowed in an instance of this element.

One complex datatype deserves special mention: **Quantity**, which is complemented by six constrained Quantities: Age, Distance, SimpleQuantity, Duration, Count and Money. Just like the constrained primitives, these types mention Quantity as both their `base` and `constrainedType`. However, these types *exist only as profiled versions of Quantity* and `ElementDefinitions` using these types will refer to Quantity in their `type` elements, not the actual type names. These types will never appear in an instance, not even in an element like Parameters.parameter.value[x] which allows all types. In this case, the instance will just use `valueQuantity`.



