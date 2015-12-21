Extension Definition

Extension root element:
- Cardinality
- Short, Definition, Comments
- IsModifier (strictly defined on ExtensionDefinition root element)
- MustSupport
  Proposal: does not apply to ExtensionDefinition root element
- Conditions & Constraints
  Proposal: only valid on root element & extension elements - NEVER on url/value[x]
- Mappings
  NEVER on url/value[x]
  
- Extension.url
  Cardinality = 1...1 (fixed)
  value = canonical url (fixed)
  
- Extension.value[x]  
  - Type
  - Cardinality
    Simple => 1...1 per definition (!)
    Complex  => 0...0 (hidden)
    Note: actual ED cardinality defined by root element
  - Binding
  - MaxLength, DefaultValue, Pattern, Example, Min, Max
  Hidden properties (proposal: ignored by default; determined by parent element):
  - Name, 
  - Short, Definition, Comments, Requirements, MeaningWhenMissing
  - MustSupport, IsModifier
  - Element mappings
  - Name Reference
  - IsSummary
  - Conditions & Constraints (??? for now)
  
Complex extension sub-element: Extension.extension[.extension]
- Cardinality
- Short, Definition, Comments
- [ IsModifier (advanced change request by Lloyd) ]
- MustSupport
  Proposal: does not apply to ExtensionDefinition root element
- Conditions & Constraints
  Proposal: only valid on root element & extension elements - NEVER on url/value[x]
- Element Mappings
  NEVER on url/value[x]  

- Extension slice intro is fixed and implicit (discard from differential)
 <element>
   <path value="Extension.extension"/>
   <slicing>
     <discriminator value="url"/>
     <rules value="openAtEnd"/>
   </slicing>
  </element>
  
- Advanced
  Complex extension sub-element mapped to a (simple/complex) extension definition
  Ewout:
  - Commands "Add" => add complex sub-elements (extension.extension...)
  - Command "Extend" => extend (slice) value[x] element