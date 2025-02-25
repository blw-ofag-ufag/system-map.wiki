This document provides an overview of the core classes defined in the ontology, focusing on three core classes

- **Organizations** (`schema:Organization`)
- **IT Systems** (`schema:SoftwareApplication`)
- **Information Units** (`systemmap:Information`)

All classes include labels (`rdfs:label`) and comments (`rdfs:comment`) in German, French, Italian and English.

It might be best to use the browser-based tool WebVOWL to [explore the ontology interactively](https://service.tib.eu/webvowl/#iri=https://raw.githubusercontent.com/blw-ofag-ufag/system-map/refs/heads/main/ontology.ttl). Said tool offers features to simplify the view, select a language, and drag around nodes.

# Organizations

The **schema:Organization** class serves as the foundational entity for all organizational types. It represents any legal entity, including but not limited to:

- **Public-sector organizations** (e.g., government bodies, educational institutions)
- **Private-sector organizations** (e.g., companies, NGOs)
- **Other institutional forms** (associations, cooperatives)

Subclasses further specify organizations based on legal and functional attributes, but the central idea remains that an organization is a legally recognized entity or a subunit thereof.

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