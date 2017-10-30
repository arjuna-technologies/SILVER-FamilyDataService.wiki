# Data Model

The data model is being developed in the neo4j database server:
* To view, go to http://hackday.silver.arjuna.com:7474/browser/, and enter `MATCH (n) RETURN n` as a query then view the graph.

## Mappings

Here are some notes on how we map actual data to our abstracted API constructs, as a precursor to actual API spec/documentation.

### Individual

This is the construct we use to refer to a member of the public, a family member, patient, victim, benefit recipient, suspect, resident, parent, child, or relative. We do NOT store professionals, professional carers, police officers, council workers, social workers, GPs, medics etc as Individuals.

### Action

This is used to store a dated occurrence relating to an Individual. This includes admission or discharge from hospital, Arrest or release from custody, serving of a court order, issuing of a prescription, and other occurrences (to be added here).

### Outcome

This is used to store anything that could be considered a result or determination of an examination, test or trial. This includes a medical diagnosis, a test result. It is different from an Action because it is about the actual data/details of what has been uncovered or determined about the individual, rather than events that happen to them through their interactions with the state systems.

### Decision

This is ...

### Address

This is an address, which could be a place an Individual currently (or has previously lived), or the location for an Encounter or Incident, or a council house about which a Housing record exists. 

### Relationship

This is ...

### Encounter

This is ....

### Message

This is ...

### Note

This is ....

### Benefit

This is ...

### Allegation

This is ....

### Concern

This is ...

### Housing

This is ...

### Incident

This is ... 

### ID

This is ...

### Professional

This is ...

### Authority

This is an object that represents any authority with a role in an individual's civic life - For example: Police, DWP, School, Education Authority, Council Housing Authority, Social Welfare Team, etc. etc. We probably need to refine this with some types/subtypes or hierarchy.

### LocalAuthority

This is a specific type of Authority used for Geographic ownership of data rather than functional relationship to Individual (eg. all addresses exist within a LocalAuthority)



