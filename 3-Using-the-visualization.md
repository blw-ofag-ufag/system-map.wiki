The system map visualization is a frontend application driven entirely by the data in LINDAS. You can customize the view using URL parameters to filter content or change the interface language.

**Base URL:** <https://blw-ofag-ufag.github.io/system-map/index.html>

# Configuration Parameters

Append these parameters to the URL (starting with `?` and separating multiple parameters with `&`).

| Parameter | Values | Default | Description |
| :--- | :--- | :--- | :--- |
| **`lang`** | `de`, `fr`, `it`, `en` | `de` | Sets the UI language. Falls back to *en* → *de* → *fr* → *it* if a label is missing. |
| **`organization`** | `true` \| `false` | `true` | Toggles the visibility of **organizations** (`schema:Organization`). |
| **`system`** | `true` \| `false` | `true` | Toggles the visibility of **IT systems** (`schema:SoftwareApplication`). |
| **`information`** | `true` \| `false` | `true` | Toggles the visibility of **information units** (`dcat:Dataset`). |
| **`predicates`** | List of keys (e.g., `isPartOf;provides`) | *(all)* | Filters the **types of connections** (edges) shown. See below for keys. |
| **`subgraph`** | IRI Slug | *(none)* | Filters the map to show only nodes belonging to a specific subgraph collection. |

## Predicate Keys

Use these keys for the `predicates` parameter (separated by semicolon, comma, or plus):

- `isPartOf` (Hierarchy)
- `parentOrg` (Organization hierarchy)
- `provides` (Service provision)
- `operates`, `owns`, `contains`, `usesMasterData` (System map specific relations)
- `memberOf`
- `wasDerivedFrom`

# Examples

## French interface, systems only

View the map in French, hiding organizations to focus on technical systems.

```
.../index.html?lang=fr&organization=false
```

## Data flow view

View in German, showing only "is part of" hierarchy and "provides" relationships.

```
.../index.html?lang=de&predicates=isPartOf;provides
```

## Specific subgraph

View a specific context (e.g., strict subgraph filtering).
```
.../index.html?lang=en&subgraph=Si8UnIQkj02jgbLE
```