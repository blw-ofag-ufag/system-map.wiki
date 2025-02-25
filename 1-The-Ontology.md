This document provides a concise overview of the core classes defined in the ontology, focusing on three key areas:

- **Organizations** (schema:Organization)
- **IT Systems** (schema:SoftwareApplication)
- **Information Units** (systemmap:Information)

All classes include multilingual labels and comments (German, English, French, and Italian) to ensure broad applicability and clarity.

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