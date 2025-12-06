
# PPC - Protein Pipeline Creator

## Breve Descrição

O **Prot Pipeline Creator (PPC)** é uma ferramenta de bioinformática desenvolvida em Python projetada para automatizar o processamento, filtragem e análise de datasets de proteínas obtidos do UniProt (formato `.tsv`).

-   **Principal Função:** Ingerir arquivos brutos do UniProtKB e gerar sub-datasets organizados e relatórios estatísticos baseados em taxonomia (Super Reinos), atividade enzimática (EC Number) e homologia estrutural (Superfamílias), entre outros.
    
-   **Funções Específicas:**
    
    -   **Filtragem Taxonômica:** Separação automática por Archaea, Bacteria, Eukaryota e Vírus.
        
    -   **Classificação Enzimática:** Agrupamento por classes (Oxidoreductases, Transferases, etc.) e validação de números EC.
        
    -   **Análise de Homologia:** Identificação de grupos HISE (Homólogas) e NISE (Análogas/Não-homólogas).
        
-   **Público-Alvo:** Pesquisadores em bioinformática, biólogos moleculares e estudantes de biotecnologia que necessitam curar grandes volumes de dados proteicos para estudos evolutivos ou funcionais.
    
-   **Natureza do Programa:** Biblioteca utilitária e framework de pipelines de análise.
    

## Visão de Projeto

### Cenário Positivo 1: Análise Taxonômica para Estudo Evolutivo

Alice, uma pesquisadora de evolução molecular, baixou um dataset massivo do UniProt contendo todas as proteínas revisadas (Swiss-Prot) de 2025. Ela precisa separar esses dados por grandes domínios da vida para comparar a frequência de certas enzimas entre Bactérias e Arqueas.

Alice utiliza o pipeline KingdomPipeline do PPC. O programa lê o arquivo .tsv bruto, identifica a linhagem taxonômica de cada entrada e gera automaticamente quatro arquivos separados (archaea.tsv, bacteria.tsv, eukaryota.tsv, viruses.tsv) em uma pasta de saída, além de um relatório (kingdom_info.txt) com a contagem de sequências. Alice economiza horas de filtragem manual no Excel.

### Cenário Positivo 2: Identificação de Enzimas Análogas (NISE)

Bernardo, um engenheiro de proteínas, está procurando por enzimas que realizam a mesma função química (mesmo número EC) mas que possuem estruturas completamente diferentes (Superfamílias diferentes), conhecidas como NISE (Non-homologous Iso-functional Enzymes). Isso é crucial para entender a convergência evolutiva.

Ele executa o AnalogousPipeline. O PPC processa os dados, filtra apenas enzimas com anotação completa e agrupa aquelas que compartilham o EC mas divergem na Superfamília. O sistema gera o arquivo nise_bnf.tsv, contendo um objeto JSON detalhando quais superfamílias realizam aquela função, permitindo que Bernardo foque sua análise apenas nos casos de interesse.

### Cenário Negativo 1: Arquivo de Entrada Incompatível

Carlos tenta executar o programa fornecendo um arquivo CSV genérico exportado de outro software, que não segue o padrão de colunas do UniProt (como Taxonomic lineage ou EC number).

Ao iniciar o pipeline, o PPC_Dataframe tenta localizar essas colunas específicas durante a inicialização. O programa lança um erro de KeyError ou falha silenciosa nas extrações, interrompendo o processo e alertando Carlos (via exceção ou log) que as colunas necessárias para a análise não foram encontradas, indicando que o formato de entrada está incorreto.

### Cenário Negativo 2: Filtragem Vazia

Diana está estudando um dataset específico de proteínas virais e tenta rodar o filtro de bactérias (`df.bacteria`).

Como o dataset de entrada contém apenas vírus, o filtro retorna um DataFrame vazio. Dessa forma, são gerados arquivos de saída vazios ou com cabeçalhos apenas, indicando corretamente que nenhuma proteína atendeu aos critérios de filtragem.

## Documentação Técnica do Projeto

### Requisitos

-   **Linguagem:** Python 3.8 ou superior.
    
-   **Dependências:** Biblioteca `pandas` para manipulação eficiente de dados tabulares.
    

### Arquitetura

O projeto segue uma arquitetura modular orientada a objetos:

1.  **Core (`src/protein_dataframe.py`):**
    
    -   A classe `PPC_Dataframe` atua como um _wrapper_ sobre o Pandas DataFrame.
        
    -   Encapsula lógica de limpeza de dados (conversão de strings para tuplas, tratamento de nulos).
        
    -   Expõe propriedades fluentes para filtragem (ex: `df.bacteria.oxidoreductases.ec_complete`).
        
2.  **Agrupamento (`src/clusterized_dataframe.py`):**
    
    -   A classe `ClusterizedDataframe` lida com a lógica complexa de agrupar proteínas por função enzimática (EC).
        
    -   Gera estruturas de dados aninhadas (JSON) mapeando Superfamílias -> Listas de Proteínas.
        
3.  **Exmplos de Pipelines (`example/*.py`):**
    
    -   Scripts de alto nível que orquestram o fluxo de dados, aplicando filtros sequenciais e salvando resultados.
        

### Modelo de Dados

O PPC foi projetado para operar estritamente sobre arquivos de texto no formato **TSV (Tab-Separated Values)**. Este formato é o padrão de exportação do banco de dados UniProtKB e é essencial para o correto funcionamento do _parser_.

#### Estrutura do Arquivo de Entrada

O arquivo deve conter um cabeçalho na primeira linha e utilizar o caractere de tabulação (`\t`) como separador. As colunas essenciais mapeadas e utilizadas pelo sistema são:

-   **Entry:** Identificador único da proteína (ex: `P12345`).
    
-   **Entry Name:** Nome mnemônico da entrada (ex: `PROT_HUMAN`).
    
-   **EC number:** Números da _Enzyme Commission_ que descrevem a atividade catalítica. O PPC converte este campo (separado por ponto e vírgula) em uma tupla de strings, e usa para diversas questões como detectar promiscuidade ou detectar o grupo enzimático.
    
-   **Taxonomic lineage:** A linhagem taxonômica completa. O sistema processa esta coluna para extrair automaticamente o **Super Reino** (Archaea, Bacteria, Eukaryota, Viruses).
    
-   **SUPFAM:** Anotação de Superfamílias (normalmente do banco de dados InterPro/Superfamily). Essencial para as análises de homologia e analogia (HISE/NISE).
    
-   **PDB:** Códigos de identificação do _Protein Data Bank_. Usado para filtrar proteínas que possuem estrutura cristalográfica resolvida.
    
-   **Outras colunas mapeadas:** `Protein names`, `Gene names`, `Organism`, `Date of last modification`, `Entry version`, `AlphaFold DB`.
    

Durante a ingestão, o PPC aplica transformações automáticas em colunas multivaloradas (listas separadas por `;`), convertendo-as em estruturas imutáveis (tuplas) para garantir a integridade das análises subsequentes.

## Manual de Utilização

### Instalação

Clone o repositório e instale as dependências:

Bash

```
git clone https://github.com/emanuelumbelino/prot-pipeline-creator.git
cd prot-pipeline-creator
pip install pandas
```

### Tarefa A: Rodar os Pipelines Demonstrativos

Para executar todos os pipelines demonstrativos (Reino, Enzimas e Análogas) em um arquivo de exemplo:

1.  Execute o `main.py`, passando o caminho para seu arquivo `.tsv`:
    
    Bash
    
    ```
    python main.py data/file/path.tsv
    ```
    
2.  Quando terminar de rodar, os resultados estarão na pasta `example/output/`.
    

### Tarefa B: Criar um Pipeline Customizado

Se você deseja filtrar, por exemplo, apenas **Oxidoredutases de Bactérias que possuem estrutura PDB**:

1.  Crie um novo script Python na raiz.
    
2.  Importe a classe principal:
    
    Python
    
    ```
    from src.protein_dataframe import PPC_Dataframe
    ```
    
3.  Carregue e filtre os dados encadeando as propriedades:
    
    Python
    
    ```
    # Carregar
    df = PPC_Dataframe('caminho/para/seu_arquivo.tsv')
    
    # Filtrar: Bacteria -> Oxidoreductases -> Tem PDB
    resultado = df.bacteria.oxidoreductases.has_pdb
    
    # Salvar
    resultado.to_tsv('minha_analise_customizada.tsv')
    ```
    

### Resolução de Problemas Comuns

-   **Erro `FileNotFoundError`:** Verifique se o caminho do arquivo `.tsv` está correto e se o arquivo possui permissão de leitura.
    
-   **Colunas Faltantes:** Certifique-se de que o download do UniProt incluiu as colunas: `Entry`, `Entry Name`, `EC number`, `Taxonomic lineage`, `PDB` e `SUPFAM` (InterPro).