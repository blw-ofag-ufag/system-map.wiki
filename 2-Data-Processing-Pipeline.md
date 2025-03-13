This document outlines the workflow for managing RDF data in the **DigiAgriFoodCH system map**. It describes the steps required to **edit ontology and instance data**, **run a reasoning script to apply logical inferences**, and **upload the final enriched graph to LINDAS**.  

The process consists of three main stages:  

1. **[Editing RDF Files](#entering-information)** – Modify `ontology.ttl` to update the ontology structure and `data.ttl` to modify instance data.  
2. **[Running the Reasoning Script](#running-the-reasoning-script)** – Process, merge, and enrich RDF data using subclass and inverse property reasoning.  
3. **[Uploading to LINDAS](#working-with-lindas)** – Clear outdated data and upload the newly processed graph to LINDAS.  

The following diagram illustrates the complete workflow.

```mermaid
sequenceDiagram
    autonumber
    participant User as User
    participant LocalFS as Local Filesystem
    participant ReasoningScript as Reasoning Script
    participant LINDAS as LINDAS Endpoint
    User->>LocalFS: Edit ontology.ttl & data.ttl
    %% User runs the script
    User->>ReasoningScript: Run reason.py
    ReasoningScript->>LocalFS: Load ontology.ttl & data.ttl
    ReasoningScript->>ReasoningScript: Merge ontology & data graphs
    loop Iterative Reasoning
        ReasoningScript->>ReasoningScript: Apply Subclass Reasoning
        ReasoningScript->>ReasoningScript: Apply Inverse Property Reasoning
    end
    ReasoningScript->>ReasoningScript: Sort triples (consistent order)
    ReasoningScript->>LocalFS: Save final graph.ttl (merged, sorted & enriched)
    User->>LINDAS: DELETE existing data
    User->>LINDAS: POST final graph.ttl
```

# Entering information

There are only two RDF files in the system map repository that should be directly edited, `data.ttl` and `ontology.ttl`. As their names suggest, `ontology.ttl` contains information about the ontology of the DigiAgriFoodCH system map (i.e., the classes and properties as well as metadata about them), while `data.ttl` contains information about the *instances* of said classes and properties.

Hence, edit `ontology.ttl` to make changes to the ontology and `data.ttl` to make changes in the actual data.

# Running the reasoning script

The DigiAgriFoodCH system map repository includes a Python script `scripts/reason.py` that processes the two Turtle files (`data.ttl` and `ontology.ttl`) by first sorting them and then applying custom reasoning before producing the final output (`graph.ttl`). Here's how it works:

1. **Sorting the turtle files:** Before any reasoning is applied, both `ontology.ttl` and `data.ttl` are loaded and sorted using a custom serializer (based on [otsrdflib](https://pypi.org/project/otsrdflib/)). This ensures that:
   
   - The triple order is consistent for easier human reading and debugging.
   - The versioning of the files in GitHub stays more consistent.
   - The syntax stays consistent (e.g., new line for each triple etc.)

2. **Merging and custom reasoning:** The script then merges the ontology and data graphs into a single RDF graph and performs iterative reasoning based on two primary rules:
   
   - Subclass reasoning: If an instance is declared as being of a certain class `A`, and the ontology specifies that `A` is a subclass of another class `B` (using `rdfs:subClassOf`), the script infers that the instance is also of type `B`.   
   - Inverse Property Reasoning: If a property `p` is defined to have an inverse `q` (using `owl:inverseOf`), then for every triple `(s, p, o)`, the script adds the inverse triple `(o, q, s)` to the graph.

   This reasoning is applied iteratively—repeating the process until no new triples are added—so that all valid inferences are captured in the final graph.

3. **Final output:** Once reasoning is complete, the enriched graph is saved to `graph.ttl`. The output file is sorted as well, ensuring consistency and readability. This final sorted and reasoned graph is the one that is pushed to LINDAS.

This processing pipeline enhances the raw data with logical inferences based on the ontology and hence improves the consistency of the produced graph.

# Validating the final graph shape

The OWL-based reasonings purpose is inferring the existence of triples not specifically stated in the `data.ttl` file. It is however not built to check whether the data actually fits some desired shape. This is where SHACL (shape constraint language) comes in.

> [!WARNING]  
> This section is yet to be completed.

# Working with LINDAS

## Uploading data as an RDF file

In order to upload a graph (as a turtle `.ttl` file) to the linked data service LINDAS, use the following cURL command:

```curl
curl \
  --user lindas-foag:mySuperStrongPassword \
  -X POST \
  -H "Content-Type: text/turtle" \
  --data-binary @graph/plant-protection.ttl \
  "https://stardog-test.cluster.ldbar.ch/lindas?graph=https://lindas.admin.ch/foag/system-map"
```

Replace `mySuperStrongPassword` with the actual password. Of course, `graph/plant-protection.ttl` could be set to another turtle file and `https://lindas.admin.ch/foag/ontologies` to another target graph.

## Clearing an existing graph

*If* data that was already uploaded was changed, clear the existing graph before posting. (Otherwise, stardog creates duplicate nodes for the changes.) To clear the graph, run:

```curl
curl \
  --user lindas-foag:mySuperStrongPassword \
  -X DELETE \
  "https://stardog-test.cluster.ldbar.ch/lindas?graph=https://lindas.admin.ch/foag/system-map"
```

# Running all necessary steps at once

It is advisable to first clear the graph before uploading any changes in the data to prevent duplicates.

```bash
# Run the Python script
echo "Running Python reasoning script..."
python3 scripts/reason.py

# Execute the first curl command (replace with actual command)
echo "Clear graph on LINDAS TEST..."
curl \
  --user lindas-foag:<TEST-PASSWORD> \
  -X DELETE \
  "https://stardog-test.cluster.ldbar.ch/lindas?graph=https://lindas.admin.ch/foag/system-map"

# Execute the second curl command (replace with actual command)
echo "Upload new turtle file to LINDAS TEST..."
curl \
  --user lindas-foag:<TEST-PASSWORD> \
  -X POST \
  -H "Content-Type: text/turtle" \
  --data-binary @graph.ttl \
  "https://stardog-test.cluster.ldbar.ch/lindas?graph=https://lindas.admin.ch/foag/system-map"

echo "All commands executed."

# Execute the first curl command (replace with actual command)
echo "Clear graph on LINDAS PROD..."
curl \
  --user lindas-foag:<PROD-PASSWORD> \
  -X DELETE \
  "https://stardog.cluster.ldbar.ch/lindas?graph=https://lindas.admin.ch/foag/system-map"

# Execute the second curl command (replace with actual command)
echo "Upload new turtle file to LINDAS PROD..."
curl \
  --user lindas-foag:<PROD-PASSWORD> \
  -X POST \
  -H "Content-Type: text/turtle" \
  --data-binary @graph.ttl \
  "https://stardog.cluster.ldbar.ch/lindas?graph=https://lindas.admin.ch/foag/system-map"

echo "All commands executed."
```

You can save these commands to a file `upload.sh` and run them via:

```bash
sh upload.sh
```