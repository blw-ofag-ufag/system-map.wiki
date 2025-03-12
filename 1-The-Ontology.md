This document provides an overview of the core classes defined in the ontology, focusing on three core classes:

- **Organizations** (`schema:Organization`)
- **IT Systems** (`schema:SoftwareApplication`)
- **Information Units** (`systemmap:Information`)

In addition, there are more subclasses and also additional, more flexible classes such as `schema:Legislation`. All classes include labels (`rdfs:label`) and comments (`rdfs:comment`) in German, French, Italian and English.

The basic interactions between the main classes are very simple: organizations operate IT systems, IT systems contain information units (used to model any sort of information, from databases to individual tables, documents, etc.), and organizations may have access to specific information units. This comes in handy if one wants to make explicit that a *foreign* organization -- not the one operating the system -- has access to some specific information. In addition, there is the class `schema:Legislation`, where anything (hence `owl:Thing`) can have a legal basis in a legislation -- an organization, a IT system or some piece of information.

```mermaid
%%{ init: { 'theme': 'neutral' } }%%
erDiagram
    "schema:Organization" }|--|{ "schema:SoftwareApplication" : "systemmap:operates"
    "schema:Organization" }|--|{ "schema:Organization" : "systemmap:subOrganization"
    "schema:SoftwareApplication" }|--|{ "systemmap:Information" : "systemmap:contains"
    "schema:Organization" }|--|{ "systemmap:Information" : "systemmap:access"
    "systemmap:Information" }|--|{ "systemmap:Information" : "systemmap:informs"
    "owl:Thing" }|--|{ "schema:Legislation" : "systemmap:hasLegalBasis"
```

Note that most relationships have inverse relationships as well. For example, `systemmap:operates` has the inverse relationship `systemmap:operatedBy`. This makes it much easier placing the information where it is easier to maintain (e.g. it's easier stating by which organization a specific system is operated than listing all systems that a specific organization operates), while the inverse relationship is inferred later by a reasoner.

For a more detailed description of the ontology, it might be best to use the browser-based tool WebVOWL to [explore the ontology interactively](https://service.tib.eu/webvowl/#iri=https://raw.githubusercontent.com/blw-ofag-ufag/system-map/refs/heads/main/rdf/ontology.ttl). Said tool offers features to simplify the view, select a language, and drag around nodes.

# Organizations

The **schema:Organization** class serves as the foundational entity for all organizational types. It represents any legal entity, including but not limited to:

- **Public-sector organizations** (e.g., government bodies, educational institutions)
- **Private-sector organizations** (e.g., companies, NGOs)
- **Other institutional forms** (associations, cooperatives)

Subclasses further specify organizations based on legal and functional attributes, but the central idea remains that an organization is a legally recognized entity or a subunit thereof.

```mermaid
%%{ init: { 'theme': 'neutral' } }%%
mindmap
    root((Organization))
        Private-sector organization
        Public-sector organization
            Federal organization
            Cantonal organization
                Cantonal agricultural office
                Cantonal veterinary service
                Cantonal advice center
```

# IT Systems

The **schema:SoftwareApplication** class describes any IT system, typically referring to systems that may include one or more associated databases. This class is used to model:

- **Abstract IT systems** that provide digital functionality.
- **Concrete software implementations** supporting various organizational tasks.

This abstraction allows for a flexible representation of systems in different domains, ensuring they can be linked to organizational and informational resources.

# Information Units

The **systemmap:Information** class represents discrete units of information within IT systems. These units can encompass:

- **Databases and tables**
- **Documents or parts of documents**
- **Other structured data components**

Subclasses of this class refine the concept by specifying types of information, such as personal data (systemmap:PersonInformation) or particularly sensitive data (systemmap:SensitivePersonInformation). These extensions ensure that data is classified in a manner that complies with legal and operational requirements.