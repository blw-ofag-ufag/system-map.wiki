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