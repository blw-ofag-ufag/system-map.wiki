# Working with LINDAS

## Guide to upload an RDF file to LINDAS

### Uploading data on LINDAS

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

### Clearing the graph

*If* data that was already uploaded was changed, clear the existing graph before posting. (Otherwise, stardog creates duplicate nodes for the changes.) To clear the graph, run:

```curl
curl \
  --user lindas-foag:mySuperStrongPassword \
  -X DELETE \
  "https://stardog-test.cluster.ldbar.ch/lindas?graph=https://lindas.admin.ch/foag/system-map"
```

### Running all necessary steps at once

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