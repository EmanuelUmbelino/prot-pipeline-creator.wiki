
# API Technical Reference

This page serves as a reference manual for users wishing to use **PPC** to create custom analysis scripts utilizing its core classes.

## Class: `PPC_Dataframe`

**Path:** `ppc.protein_dataframe.PPC_Dataframe`

The system's main class. Acts as a wrapper over `pandas.DataFrame`, providing fluent methods for bioinformatics filtering and access to clustering analyses.

### Initialization

Loads a dataset. Can be initialized via a TSV file path.

```py
from src.protein_dataframe import PPC_Dataframe
df = PPC_Dataframe('data/uniprot_data.tsv')
```

-   **Parameters:**
    
    -   `file_path` (str): Absolute or relative path to the UniProt `.tsv` file.
        

### Export Methods

#### `to_tsv`

```py
to_tsv(path: str)
```

Saves the current state of the DataFrame (with filters applied) to a TSV file.

-   **Example:** `df.bacteria.to_tsv('output/bacteria_only.tsv')`
    

### Filtering Properties (Sub-datasets)

These properties return a **new instance** of `PPC_Dataframe` containing only the rows that satisfy the condition. They can be chained.

#### Taxonomy
| Property | Description | Usage Example |
|--|--|--|
| `archaea` | Filters proteins from the Archaea Super Kingdom. | `df.archaea` |
| `bacteria` | Filters proteins from the Bacteria Super Kingdom. | `df.bacteria` |
| `eukaryota` | Filters proteins from the Eukaryota Super Kingdom. | `df.eukaryota` |
| `viruses` | Filters proteins from the Viruses Super Kingdom. | `df.viruses` |

#### Enzymatic Activity (EC)
| Property | Description | Usage Example |
|--|--|--|
| `has_ec` | Filters proteins with at least one assigned EC number. | `df.has_ec` |
| `no_ec` | Filters proteins without an EC number. | `df.no_ec` |
| `ec_complete` | Filters proteins with a fully specified EC number (4 numeric levels). | `df.ec_complete` |
| `not_promiscuous` | Filters proteins with exactly 1 EC number (non-promiscuous). | `df.ec_complete.not_promiscuous` |
| `promiscuos` | Filters proteins with more than 1 EC number. | `df.promiscuos` |

#### Enzyme Classes
| Property | Description | Usage Example |
|--|--|--|
| `oxidoreductases` | EC starting with '1'. | `df.oxidoreductases` |
| `transferases` | EC starting with '2'. | `df.transferases` |
| `hydrolases` | EC starting with '3'. | `df.hydrolases` |
| `lyases` | EC starting with '4'. | `df.lyases` |
| `isomerases` | EC starting with '5'. | `df.isomerases` |
| `ligases` | EC starting with '6'. | `df.ligases` |
| `translocases` | EC starting with '7'. | `df.translocases` |

#### Structure and Family
| Property | Description | Usage Example |
|--|--|--|
| `has_pdb` | Only proteins with a PDB ID (resolved structure). | `df.has_pdb` |
| `has_supfam` | Proteins with Superfamily annotation. | `df.has_supfam` |
| `no_supfam` | Proteins without Superfamily annotation. | `df.no_supfam` |
| `single_supfam` | Proteins with exactly 1 annotated Superfamily. | `df.single_supfam` |
| `multi_supfam` | Proteins with more than 1 Superfamily. | `df.multi_supfam` |

### Clustering Properties (Analysis)

These properties return a `ClusterizedDataframe` object, which groups data by EC Number for HISE/NISE analyses.

| Property | Description | Usage Example |
|--|--|--|
| `single_enzymes_clusters` | Groups by EC, keeping only groups where there is a single protein entry. | `df.single_enzymes_clusters` |
| `multiple_enzymes_clusters` | Groups by EC, keeping only groups with more than one protein. | `df.multiple_enzymes_clusters` |
| `homologous_ec_clusters` | Groups by EC, keeping only groups where **all** proteins share the **same** Superfamily (SuperFamily count == 1). | `df.homologous_ec_clusters` |
| `non_homologous_ec_clusters` | Groups by EC, keeping only groups possessing **different** Superfamilies (SuperFamily count > 1). | `df.non_homologous_ec_clusters` |


----------

## Class: `ClusterizedDataframe`

**Path:** `ppc.clusterized_dataframe.ClusterizedDataframe`

Represents the result of a grouping operation. This structure is no longer a flat list of proteins, but a list of "EC Groups".

### Data Structure (Internal Columns)

When exporting or inspecting, this DataFrame has the following columns generated in `__initial_treatment`:

1.  **`EC number`**: The grouping key (e.g., `1.1.1.1`).
    
2.  **`SuperFamilyCount`**: Quantity of unique superfamilies in this EC group.
    
3.  **`ProteinCount`**: Total quantity of proteins in this EC group.
    
4.  **`Entries`**: A JSON object (string) containing the detailed mapping.
    
    -   **JSON Format:** `{"SuperFamily_Name": ["Protein_ID1", "Protein_ID2"], ...}`
        

### Properties and Methods

#### `count_proteins`

Returns the total count of proteins by summing all groups in this cluster. Useful for statistical reports.

-   **Example:** `cluster.count_proteins`
    
#### `to_tsv`

```py
to_tsv(path: str)
```

Saves the current state of the DataFrame (with filters applied) to a TSV file.

-   **Example:** `cluster.to_tsv('output/cluster.tsv')`
    
-   **Output Example (`file.tsv`):**
    ```
    EC number	SuperFamilyCount	ProteinCount	Detailed Entries
    1.1.1.1	2	3	{"FamA": ["P1", "P2"], "FamB": ["P3"]}
    ```

----------

## Integrated Usage Example

```py
from ppc import PPC_Dataframe

# 1. Load
df = PPC_Dataframe('uniprot_data.tsv')

# 2. Filter to get only NISE Enzymes in Bacteria
# (Bacteria -> EC Complete -> 1 Superfamily per Protein -> NISE Clustering)
nise_bacteria = df.bacteria.ec_complete.single_supfam.non_homologous_ec_clusters

# 3. Print statistics
print(f"Total NISE Proteins found: {nise_bacteria.count_proteins}")

# 4. Export result for manual analysis
nise_bacteria.to_tsv('nise_bacteria_analysis.tsv')
```
