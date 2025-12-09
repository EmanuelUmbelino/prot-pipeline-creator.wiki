# PPC - Protein Pipeline Creator

## Brief Description

**Prot Pipeline Creator (PPC)** is a Python-based bioinformatics tool designed to automate the processing, filtering, and analysis of protein datasets obtained from UniProt (`.tsv` format).

-   **Main Function:** Ingest raw files from UniProtKB and generate organized sub-datasets and statistical reports based on taxonomy (Super Kingdoms), enzymatic activity (EC Numbers), and structural homology (Superfamilies), among others.
    
-   **Specific Functions:**
    
    -   **Taxonomic Filtering:** Automatic separation by Archaea, Bacteria, Eukaryota, and Viruses.
        
    -   **Enzymatic Classification:** Grouping by classes (Oxidoreductases, Transferases, etc.) and validation of EC numbers.
        
    -   **Homology Analysis:** Identification of HISE (Homologous) and NISE (Analogous/Non-homologous) groups.
        
-   **Target Audience:** Bioinformatics researchers, molecular biologists, and biotechnology students who need to curate large volumes of protein data for evolutionary or functional studies.
    
-   **Nature of the Program:** Utility library and analysis pipeline framework.
    

## Project Vision

### Positive Scenario 1: Taxonomic Analysis for Evolutionary Study

Alice, a molecular evolution researcher, downloaded a massive dataset from UniProt containing all reviewed proteins (Swiss-Prot) from 2025. She needs to separate this data by major domains of life to compare the frequency of certain enzymes between Bacteria and Archaea.

Alice uses the PPC `KingdomPipeline`. The program reads the raw `.tsv` file, identifies the taxonomic lineage of each entry, and automatically generates four separate files (`archaea.tsv`, `bacteria.tsv`, `eukaryota.tsv`, `viruses.tsv`) in an output folder, along with a report (`kingdom_info.txt`) containing sequence counts. Alice saves hours of manual filtering in Excel.

### Positive Scenario 2: Identification of Analogous Enzymes (NISE)

Bernardo, a protein engineer, is looking for enzymes that perform the same chemical function (same EC number) but have completely different structures (different Superfamilies), known as NISE (Non-homologous Iso-functional Enzymes). This is crucial for understanding evolutionary convergence.

He runs the `AnalogousPipeline`. PPC processes the data, filters only for enzymes with complete annotation, and groups those that share the EC but diverge in Superfamily. The system generates the `nise_bnf.tsv` file, containing a JSON object detailing which superfamilies perform that function, allowing Bernardo to focus his analysis only on the cases of interest.

### Negative Scenario 1: Incompatible Input File

Carlos attempts to run the program by providing a generic CSV file exported from other software, which does not follow the UniProt column standard (such as Taxonomic lineage or EC number).

Upon starting the pipeline, `PPC_Dataframe` attempts to locate these specific columns during initialization. The program raises a `KeyError` or fails silently during extraction, stopping the process and alerting Carlos (via exception or log) that the columns required for analysis were not found, indicating that the input format is incorrect.

### Negative Scenario 2: Empty Filtering

Diana is studying a specific viral protein dataset and tries to run the bacteria filter (`df.bacteria`).

Since the input dataset contains only viruses, the filter returns an empty DataFrame. Consequently, empty output files or files containing only headers are generated, correctly indicating that no proteins met the filtering criteria.

## Technical Documentation

### Requirements

-   **Language:** Python 3.8 or higher.
    
-   **Dependencies:** `pandas` library for efficient tabular data manipulation.
    

### Architecture

The project follows a modular object-oriented architecture:

1.  **Core (`ppc/protein_dataframe.py`):**
    
    -   The `PPC_Dataframe` class acts as a wrapper over the Pandas DataFrame.
        
    -   Encapsulates data cleaning logic (string to tuple conversion, null handling).
        
    -   Exposes fluent properties for filtering (e.g., `df.bacteria.oxidoreductases.ec_complete`).
        
2.  **Clustering (`ppc/clusterized_dataframe.py`):**
    
    -   The `ClusterizedDataframe` class handles the complex logic of grouping proteins by enzymatic function (EC).
        
    -   Generates nested data structures (JSON) mapping Superfamilies -> Protein Lists.
        
3.  **Example Pipelines (`example/*.py`):**
    
    -   High-level scripts that orchestrate data flow, applying sequential filters and saving results.
        

### Data Model

PPC was designed to operate strictly on text files in **TSV (Tab-Separated Values)** format. This format is the export standard for the UniProtKB database and is essential for the correct functioning of the parser.

#### Input File Structure

The file must contain a header on the first line and use the tab character (\t) as a separator. The essential columns mapped and used by the system are:

-   **Entry:** Unique protein identifier (e.g., `P12345`).
    
-   **Entry Name:** Mnemonic name of the entry (e.g., `PROT_HUMAN`).
    
-   **EC number:** Enzyme Commission numbers describing catalytic activity. PPC converts this field (semicolon-separated) into a tuple of strings, used for various tasks like detecting promiscuity or enzyme groups.
    
-   **Taxonomic lineage:** The complete taxonomic lineage. The system processes this column to automatically extract the **Super Kingdom** (Archaea, Bacteria, Eukaryota, Viruses).
    
-   **SUPFAM:** Superfamily annotation (usually from the InterPro/Superfamily database). Essential for homology and analogy analysis (HISE/NISE).
    
-   **PDB:** Protein Data Bank identification codes. Used to filter proteins that have resolved crystallographic structures.
    
-   **Other mapped columns:** `Protein names`, `Gene names`, `Organism`, `Date of last modification`, `Entry version`, `AlphaFold DB`.
    

During ingestion, PPC applies automatic transformations on multi-valued columns (lists separated by `;`), converting them into immutable structures (tuples) to ensure the integrity of subsequent analyses.

## User Manual

### Installation
```bash
pip install prot-pipeline-creator
```

### Task A: Run Demo Pipelines

To run all demo pipelines (Kingdom, Enzymes, and Analogous) on an example file:

1.  Run `main.py`, passing the path to your `.tsv` file:
    
    ```bash
    python main.py data/file/path.tsv
    ```
    
2.  When finished, the results will be in the `example/output/` folder.
    

### Task B: Create a Custom Pipeline

If you want to filter, for example, only **Bacteria Oxidoreductases that have a PDB structure**:

1.  Create a new Python script in the root.
    
2.  Import the main class:
    ```py
    from ppc import PPC_Dataframe
    ```
    
3.  Load and filter the data by chaining properties:
    
    ```py
    # Load
    df = PPC_Dataframe('path/to/your_file.tsv')
    
    # Filter: Bacteria -> Oxidoreductases -> Has PDB
    result = df.bacteria.oxidoreductases.has_pdb
    
    # Save
    result.to_tsv('my_custom_analysis.tsv')
    ```
    
### Common Troubleshooting

-   **`FileNotFoundError`:** Check if the `.tsv` file path is correct and if the file has read permissions.
    
-   **Missing Columns:** Ensure that the UniProt download included the columns: `Entry`, `Entry Name`, `EC number`, `Taxonomic lineage`, `PDB`, and `SUPFAM` (InterPro).
