# Referência Técnica da API

Esta página serve como manual de referência para usuário que desejam usar o **PPC** para criar scripts de análise personalizados utilizando suas classes principais.

----------

## Classe: `PPC_Dataframe`

**Caminho:** `src.protein_dataframe.PPC_Dataframe`

A classe principal do sistema. Atua como um _wrapper_ sobre o `pandas.DataFrame`, fornecendo métodos fluentes para filtragem bioinformática e acesso a análises de clusterização.

### Inicialização

Carrega um dataset. Pode ser inicializado via caminho de arquivo TSV.
   ```py
    from src.protein_dataframe import PPC_Dataframe
    df = PPC_Dataframe('data/uniprot_data.tsv')
  ```

-   **Parâmetros:**
    -   `file_path` (str): Caminho absoluto ou relativo para o arquivo `.tsv` do UniProt.
        
    

### Métodos de Exportação

#### `to_tsv`

```py
to_tsv(path: str)
```

Salva o estado atual do DataFrame (com filtros aplicados) em um arquivo TSV.

-   **Exemplo:** `df.bacteria.to_tsv('output/bacteria_only.tsv')`
    
----------

### Propriedades de Filtragem (Sub-datasets)

Estas propriedades retornam uma **nova instância** de `PPC_Dataframe` contendo apenas as linhas que satisfazem a condição. Podem ser encadeadas.

#### Taxonomia
| Propriedade | Descrição | Exemplo de uso |
|--|--|--|
| `archaea` | Filtra proteínas do Super Reino Archaea. | `df.archaea` |
| `bacteria` | Filtra proteínas do Super Reino Bacteria. | `df.bacteria` |
| `eukaryota` | Filtra proteínas do Super Reino Eukaryota. | `df.eukaryota` |
| `viruses` | Filtra proteínas do Super Reino Viruses. | `df.viruses` |

#### Atividade Enzimática (EC)
| Propriedade | Descrição | Exemplo de uso |
|--|--|--|
| `has_ec` | Apenas proteínas com pelo menos um número EC atribuído. | `df.has_ec` |
| `no_ec` | Apenas proteínas sem número EC. | `df.no_ec` |
| `ec_complete` | Apenas proteínas onde todos os ECs são completos (4 dígitos). | `df.ec_complete` |
| `not_promiscuous` | Proteínas com exatamente 1 número EC (não promíscuas). | `df.ec_complete.not_promiscuous` |
| `promiscuos` | Proteínas com mais de 1 número EC. | `df.promiscuos` |

#### Classes Enzimáticas
| Propriedade | Descrição | Exemplo de uso |
|--|--|--|
| `oxidoreductases` | EC começando com '1'. | `df.oxidoreductases` |
| `transferases` | EC começando com '2'. | `df.transferases` |
| `hydrolases` | EC começando com '3'. | `df.hydrolases` |
| `lyases` | EC começando com '4'. | `df.lyases` |
| `isomerases` | EC começando com '5'. | `df.isomerases` |
| `ligases` | EC começando com '6'. | `df.ligases` |
| `translocases` | EC começando com '7'. | `df.translocases` |

#### Estrutura e Família
| Propriedade | Descrição | Exemplo de uso |
|--|--|--|
| `has_pdb` | Apenas proteínas com ID PDB (estrutura resolvida). | `df.has_pdb` |
| `has_supfam` | Proteínas com anotação de Superfamília. | `df.has_supfam` |
| `no_supfam` | Proteínas sem anotação de Superfamília. | `df.no_supfam` |
| `single_supfam` | Proteínas com exatamente 1 Superfamília anotada. | `df.single_supfam` |
| `multi_supfam` | Proteínas com mais de 1 Superfamília. | `df.multi_supfam` |

----------

### Propriedades de Clusterização (Análise)

Estas propriedades retornam um objeto `ClusterizedDataframe`, que agrupa os dados por Número EC para análises de HISE/NISE.

| Propriedade | Descrição | Exemplo de uso |
|--|--|--|
| `single_enzymes_clusters` | Agrupa por EC, mantendo apenas grupos onde há uma única entrada de proteína. | `df.single_enzymes_clusters` |
| `multiple_enzymes_clusters` | Agrupa por EC, mantendo apenas grupos com mais de uma proteína. | `df.multiple_enzymes_clusters` |
| `homologous_ec_clusters` | Agrupa por EC, mantendo apenas os grupos onde **todas** as proteínas compartilham a **mesma** Superfamília (SuperFamily count == 1). | `df.homologous_ec_clusters` |
| `non_homologous_ec_clusters` | Agrupa por EC, mantendo apenas os grupos que possuam **diferentes** Superfamílias (SuperFamily count > 1). | `df.non_homologous_ec_clusters` |
   

----------

## Classe: `ClusterizedDataframe`

**Caminho:** `src.clusterized_dataframe.ClusterizedDataframe`

Representa o resultado de uma operação de agrupamento. Esta estrutura não é mais uma lista plana de proteínas, mas sim uma lista de "Grupos de EC".

### Estrutura de Dados (Colunas Internas)

Ao exportar ou inspecionar, este DataFrame possui as seguintes colunas geradas no `__initial_treatment`:

1.  **`EC number`**: A chave do agrupamento (ex: `1.1.1.1`).
    
2.  **`SuperFamilyCount`**: Quantidade de superfamílias únicas neste grupo EC.
    
3.  **`ProteinCount`**: Quantidade total de proteínas neste grupo EC.
    
4.  **`Entries`**: Um objeto JSON (string) contendo o mapeamento detalhado.
    
    -   **Formato JSON:** `{"Nome_SuperFamilia": ["ID_Proteina1", "ID_Proteina2"], ...}`
        

### Propriedades e Métodos

#### `count_proteins`

Retorna a contagem total de proteínas somando todos os grupos deste cluster. Útil para relatórios estatísticos.

-   **Exemplo:** `cluster.count_proteins`

#### `to_tsv`

```py
to_tsv(path: str)
```

Salva o estado atual do DataFrame (com filtros aplicados) em um arquivo TSV.

-   **Exemplo:** `cluster.to_tsv('output/cluster.tsv')`

-   **Exemplo de Saída (`arquivo.tsv`):**
    
    Snippet de código
    
    ```
    EC number	SuperFamilyCount	ProteinCount	Detailed Entries
    1.1.1.1	2	3	{"FamA": ["P1", "P2"], "FamB": ["P3"]}
    ```
    

----------

## Exemplo de Uso Integrado (Snippet)

Python

```py
from src.protein_dataframe import PPC_Dataframe

# 1. Carregar
df = PPC_Dataframe('uniprot_data.tsv')

# 2. Filtrar para obter apenas Enzimas NISE em Bactérias
# (Bacterias -> EC Completo -> 1 Superfamília por Proteína -> Agrupamento NISE)
nise_bacteria = df.bacteria.ec_complete.single_supfam.non_homologous_ec_clusters

# 3. Imprimir estatísticas
print(f"Total de Proteínas NISE encontradas: {nise_bacteria.count_proteins}")

# 4. Exportar resultado para análise manual
nise_bacteria.to_tsv('analise_nise_bacteria.tsv')

```