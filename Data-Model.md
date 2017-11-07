# Data Model

The data model is being developed in the neo4j database server:
* To view, go to http://hackday.silver.arjuna.com:7474/browser/, and enter `MATCH (n) RETURN n` as a query then view the graph.

## Structural and Naming Conventions

* Node types are named in the singular, in camel case - `Action`, `Decision`, `LocalAuthority`.
* Fieldnames are named in lower case
* Relationships are lowercase with underscores, named directionally as a progressive ("ing") verb so as not to imply whether past or present (the dates should be specified on the object)
* Dates are generally stored as a property of the node - `Benefit` for example, rather than the relationship. The exception to this is where the node with which there is a relationship has only one instance - e.g. an `Address`. In this case the date goes on the relationship.

## Standardised Data Model

Here are some notes on how we map actual data to our abstracted API constructs, which will evolve towards actual API spec/documentation.

### Individual

This is the construct we use to refer to a member of the public, a family member, patient, victim, benefit recipient, suspect, resident, parent, child, or relative. We do NOT store professionals, professional carers, police officers, council workers, social workers, GPs, medics etc as `Individual`s. 

Fields (required):
* `name` - The full name of the individual
* `dob` - the date of birth in DD/MM/YYYY format
* `birth_gender` - the birth gender of the individual
* `legal_gender` - the current legal gender of the individual, typically the same as `birth_gender`.

Fields (optional):
* `dod` - if deceased, the date of death in DD/MM/YYYY format

### Action

This is used to store a dated occurrence relating to an Individual. This includes admission or discharge from hospital, arrest or release from custody, serving of a court order, issuing of a prescription, and other occurrences (to be added here).

Fields (required):
* `type` - The type of action - `Arrest`,`HospitalAdmission`,`Prescription`,`...`The full name of the individual
* `date` - the date of the action in DD/MM/YYYY format
* `category` - the category of this type of action - e.g. what offence arrested for.
* `subtype` - the sub type, e.g. charged/summons/TIC etc

### Outcome

This is used to store anything that could be considered a result or determination of an examination, test or trial. This includes a medical diagnosis, a test result. It is different from an `Action` because it is about the actual data/details of what has been uncovered or determined about the `Individual` rather than events that happen to them through their interactions with the state systems.

Fields (required):
* `description` - A description of the outcome
* `date` - the date of the outcome in DD/MM/YYYY format
* `type` - the type of outcome (we need to enumerate these): `GP Test`,`...`

Fields (optional):
* `snomed` - the [SNOMED](https://en.wikipedia.org/wiki/SNOMED_CT) medical code for the diagnosis.

### Decision

This is a representation of a decision affecting an `Individual`, issued by a `Professional` or `Authority`. This could be a conviction, court decision, release from custody, medical referral, etc. To be defined in more detail. Should have a `date` and `type`.

### Address

This is an address, which could be a place an `Individual` currently (or has previously lived), or the location for an `Encounter` or `Incident`, or a council house about which a `Housing` record exists. 

Fields (required):
* `address` - The full address, excluding town and postcode
* `town` - the post town
* `postcode` - the postcode
* `uprn` - The Unique Property Reference Number (UPRN)

### Relationship

This is an object that represents a personal relationship or involvement between two `Individual`s. It will always have a start date, and if in the past, may have an end date. Typically this would be used to encode the relationship with a new partner of a child's parent, or an ex that is involved in the home situation, also boyfriends/girlfriends/etc of family members. There is no requirement for shared parentage or marriage or civil partnership for a relationship to exist. This is modelled as its own object to make it easier to query relationships. Also this allows for more than two people to be involved in a relationship (polygamy etc).

Fields (required):
* `type` - The type of relationship. We need to determine possible values for this - `partner`,`spouse`,`affair`,`boyfriend-or-girlfriend`, `marriage`,`civil-partnership` perhaps
* `start_date` - the date the relationship started in DD/MM/YYYY format (or maybe this is too specific?)

Fields (optional):
* `end_date` - the date the relationship ended in DD/MM/YYYY format (or maybe this is too specific?)

### Encounter

This is to keep track of meetings between `Individual`s and `Professional`s (e.g. social worker home visit, interview at police station, visit to GP, ...). To be defined.

### Message

This is any kind of communication sent by a `Professional` to an `Individual`. Typically this might be a letter.

### Note

This is to keep track of notes made by professionals about an `Individual`. e.g. a social worker's notes. To be defined.

### Benefit

This is a representation of a specific record of an Individual receiving a benefit. It will always have a start date. If current, there will be no end date. If in the past, end date will be set. Type will be one of `Jobseeker's Allowance`, `Child Benefit`, `Universal Credit`, `Income Support`, `Carer's Allowance`, `Employment and Support Allowance`, `Incapacity Benefit`, `Severe Disablement Allowance`, `...` (do we need to enumerate [more here](https://www.gov.uk/browse/benefits/entitlement)?)

### Allegation

This is to keep track of allegations made against an `Individual`. To be defined.

### Concern

This is to incorporate both records of `Individual` victims of crime, but also matters of concern about an `Individual`, for example a missing children report or a child safeguarding concern.

### Housing

This is to keep track of a council housing or right to buy record. It relates to both an `Individual` and an `Address`. To be defined.

### Incident

This is a record of a specific incident such as a reported crime, d.v. etc. Typically this will relate to an `Address` but also to an `Allegation` against one or more `Individual`s. To be defined. 

### ID

This is any unique identifier for an `Individual`, which uniquely identifies them. It exists separately from the individual to account for the fact that records may not always perfectly match up with reality. Valid types are `NHS Number`, `National Insurance Number`, `...` (Add others here!)

### Professional

This is any person that is an actor in the family's civic life, that is not an Individual. So it could be a doctor, a care worker, a police officer, etc. Typically the professional will have an `acts_on_behalf_of` relationship with an `Authority`.

### Authority

This is an object that represents any authority with a role in an individual's civic life - For example: Police, DWP, School, Education Authority, Council Housing Authority, Social Welfare Team, etc. etc. We probably need to refine this with some types/subtypes or hierarchy.

### LocalAuthority

This is a specific type of `Authority` used for geographic ownership of data rather than functional relationship to Individual (eg. all addresses exist within a `LocalAuthority`)

## Relationships

* `acts_on_behalf_of` - A `Professional` has this relationship to the `Authority` they act for.
* `diagnosed`- the relationship between an `Individual` and an `Outcome` (which can be diagnosis, test result etc). We can probably find a better name for this.
* `has_biological_father` - A parental relationship between an `Individual`s and their mother that is a direct child-parent blood relationship
* `has_biological_mother` - A parental relationship between an `Individual`s and their mother that is a direct child-parent blood relationship
* `has_non_biological_parent` - A parental relationship between two `Individual`s that is not a direct parent-child blood relationship. Includes adoption, step parents, foster parents, guardians, registered individual with parental responsibility etc.
* `involved_in_action` - An `Individual`'s relationship to an `Action`.
* `located_within` - An `Address`'s relationship to a `LocalAuthority`.
* `notified` - An `Individual`'s relationship to a `Message` directed at them (does not imply receipt).
* `provides_services_within` - An `Authority` has this relationship to the geographical `LocalAuthority` it operates within
* `receiving_benefit` - A relationship between an `Individual` and a record of a `Benefit` they receive/used to receive.
* `sent_by` - A relationship between a `Message` and the `Professional` who sent it.
* `involved_in_relationship` - A relationship between an `Individual` and a `Relationship` with one or more other `Individual`s. 


