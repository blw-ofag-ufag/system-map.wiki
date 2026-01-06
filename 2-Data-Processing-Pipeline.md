This document outlines the technical workflow for managing, processing, and deploying RDF data for the DigiAgriFoodCH system map. It details how to edit ontology and instance data, how the reasoning pipeline functions, how to validate data integrity, and finally, how to upload the enriched graph to LINDAS.

# Workflow Overview

The data pipeline ensures that raw data is syntactically correct, logically enriched, and compliant with defined shapes before publication.

1.  **Editing:** Modify `ontology.ttl` (structure) and `data.ttl` (instances).
2.  **Validation (Syntax):** Ensure files are valid Turtle format.
3.  **Reasoning:** Apply SPARQL rules to infer new connections and merge graphs.
4.  **Validation (Shape):** Ensure the resulting graph complies with SHACL constraints.
5.  **Deployment:** Upload the final `graph.ttl` to the LINDAS Linked Data Store.

```mermaid
sequenceDiagram
    autonumber
    participant User as Data Steward
    participant Scripts as Python Scripts
    participant LINDAS as LINDAS Endpoint

    User->>User: Edits `rdf/data.ttl` or `rdf/ontology.ttl`
    User->>Scripts: Run `validate-syntax.py`
    Note right of Scripts: Checks for Turtle syntax errors
    User->>Scripts: Run `reason.py`
    Note right of Scripts: Merges files, applies SPARQL rules,<br>generates `graph.ttl`
    User->>Scripts: Run `validate-shape.py` (or pyshacl)
    Note right of Scripts: Validates `graph.ttl` against `shape.ttl`
    User->>Scripts: Run `upload.sh`
    Scripts->>LINDAS: DELETE existing named graph
    Scripts->>LINDAS: POST new `graph.ttl`
```

# Entering and Editing Information

The repository separates the data structure from the actual data content.

## File Structure
- **`rdf/ontology.ttl`**: Defines the classes, properties, and relationships (the schema). Edit this when the data model changes.
- **`rdf/data.ttl`**: Contains the instances (Organizations, Systems, Datasets). **This is the primary file for daily updates.**

### Helper: Sorting Data (`sort.py`)
To maintain a clean Git history and ensure files are readable, a helper script is provided.
- **Script:** `scripts/sort.py`
- **Function:** Loads a Turtle file and rewrites it using `OrderedTurtleSerializer`. This enforces a consistent order of triples and standardizes syntax (e.g., indentation).
- **Usage:** Run this before committing changes to minimize "noise" in `git diff`.

---

# The Reasoning Pipeline

Unlike previous versions which used hardcoded Python logic, the current pipeline uses a **SPARQL-based reasoning engine**. This allows for more flexible and complex inference rules without modifying the Python code.

### How `reason.py` works
The script `scripts/reason.py` performs the following operations:

1.  **Loading:** Parses `rdf/ontology.ttl` and `rdf/data.ttl`.
2.  **Rule Application:** It looks for `.sparql` files located in `sparql/rules/`.
    *   It iterates through every SPARQL CONSTRUCT query found in that directory.
    *   It applies these queries to the graph, adding the resulting triples back into the graph.
    *   *Note:* This effectively materializes inferences (e.g., if a rule states "If A is part of B, then B contains A", the triple "B contains A" is physically added to the graph).
3.  **Serialization:** The final, enriched graph is saved as **`rdf/graph.ttl`**. This is the file intended for LINDAS, not the source files.

## Why this matters
By editing the SPARQL files in `sparql/rules`, you can define complex logic, such as transitive relationships, inverse properties, or automatic categorization, which are then "baked into" the data uploaded to the server.

# Quality Assurance and Validation

The system employs two levels of validation to ensure data quality.

## Syntax validation

Before attempting complex logic, we ensure the Turtle files are valid RDF.

- **Script:** `scripts/validate-syntax.py`
- **Action:** Iterates through all `.ttl` files in the `rdf/` folder.
- **Output:** Reports syntax errors immediately. This is useful for catching missing semicolons or typos in URIs before the reasoning script runs.

## Shape validation

Once the graph is reasoned and generated (`graph.ttl`), we verify it against a set of constraints defined in `rdf/shape.ttl` using **SHACL** (Shapes Constraint Language).

- **Script:** `scripts/validate-shape.py` (or `pyshacl` via CLI).
- **Action:** Checks if instances comply with required rules.
    - *Example:* "Every `schema:SoftwareApplication` must have a `schema:name`."
    - *Example:* "An `Organization` cannot be `partOf` itself."
- **Failure:** If validation fails, the script returns a non-zero exit code and prints the violation report. This prevents invalid data from reaching LINDAS.

# Deployment to LINDAS

Deployment is handled by the `upload.sh` shell script. This script orchestrates the final reasoning, validation, and HTTP requests to the database.

## Prerequisites

You must define the following environment variables (e.g., in a `.env` file):

```bash
USER=lindas-foag
PASSWORD=********
GRAPH=https://lindas.admin.ch/foag/crops
ENDPOINT=https://stardog.cluster.ldbar.ch/lindas
```

## The upload process

Running `sh upload.sh` performs these specific steps:

1.  **Reasoning:** Runs `python3 scripts/reason.py` to generate the fresh `rdf/graph.ttl`.
2.  **Safety Check:** Runs `pyshacl` to validate `rdf/graph.ttl` against `rdf/shape.ttl`. If this fails, review the output and fix the data; the script might proceed depending on configuration, so pay attention to logs.
3.  **Clean Slate:** Sends a `curl DELETE` request to remove the **entire** existing graph at the specific IRI.
4.  **Upload:** Sends a `curl POST` request to upload the new `rdf/graph.ttl`.
5.  **Cleanup:** Removes the temporary `rdf/graph.ttl` file.