# Project Development
This page provides some of the important details regarding the design and development of the project. It will be periodically updated as the project progresses.  

The figure below outlines the general analysis steps utilized by the proposed approach  

<img src="https://github.com/callahantiff/ignorenet/blob/master/images/approach.png" width="800"> 


## Processing Steps  
  **STEP 1: Identify GEO Studies**
  * Keyword search: "preeclampsia" + "Human"  (n=68 studies)
  * Inclusion Criteria:
    - Gene expression data
    - Multiple platforms
    - Placental biopsy (i.e. chorionic villi, basal plate, placenta)
    - Final differential expressed genes provided or re-analysis possible from provided data
  * Resulted in 12 studies or 14 comparisons (excluded FGR and IUGR) 
  

  **STEP 2: Pre-Processing + Differential Expression Analysis**  
  * Verified data had been normalized and log^2-transformed
  * Filtered out genes with expression values below the first quantile
  * Kept significantly differentially expressed genes (p< 0.05)
    - Resulted in 23,738 genes
    - Kept all genes that were significant in at least 4 studies (n=3,245 genes). Wanted to have at least 1/3 vote when selecting genes to account for variability in:  
      * Array platform and year  
      * Preeclampsia subject disease variability  
      * Population sampled  
      * Sampling and processing of tissue and RNA  
  
**STEP 3: Identifying the Preeclampsia 'Knowome'**  
  * PubTator (*IN PROGRESS*)  
    - Data extracted on 10/23/2017
    - Keyword search: 'preeclampsia', 'pre-eclampsia'
    - 22,557 abstracts returned, of which, 7,894 PMIDs with title and abstract  
  * Malacards + DisGeNET (Knowledge-Driven Approach)  
    - Data extracted on 11/24/2017
    - 1,138 disease-gene annotations from 643 unique articles for a total of 486 unique genes 
  * PubAnnotation (Gene-Driven Approach)  
    - Annotations generated on 11/21/2017  
    - Annotations are identified in PubMed articles using sentences and syntactic dependency relations
    - Created a PubDictionary using 18 Orphanet ids related to preeclampsia  
      * HELLP Syndrome; gestational hypertension; hypertensive disorders of pregnancy; pre-eclampsia; pre-eclamptic patient; pre-eclamptic toxaemia; pre-eclamptic toxemia; preeclampsia; preeclamptic toxaemia; preeclamptic toxemia; pregnancy hypertension; pregnancy-related hypertensive disorder; toxaemia of pregnancy; toxaemic mother; toxaemic pregnancy; toxemia of pregnancy; toxemic mother; toxemic pregnancy
    - 17,322 of the 23,783 genes from meta-analysis had valid HGNC symbols and Entrez ids. Genes used to create an annotation dictionary via PubDictionaries
    - 3,487 disease-gene annotations from 1,692 unique articles for a total of 417 unique genes
  
**STEP 4: Creating the Ignorome**  
  * Retrieve HGNC symbols, aliases, and Entrez gene IDs for each of the 3,245 meta-analysis genes  
  * . 
  
**STEP 5: Construct Knowledge Graph**  
  * See XXXX repo for more information  
  * .

**TO DO LIST**  
  * Generate plots to show the distribution of PMIDs by gene for the knowledge- and gene-driven approaches  
  * Generate a plot to show the frequency of each gene by study  
  * Create plot to cluster results


## Resources: Data, Software, and Tools
### SPARQL Endpoints and RDF Code/Repositories
  * PubAnnotation [5]
  * DisGeNET [6]
  * Orphanet [7]
  * The Knowledge Base of Biomedicine [8]
  * Human Variant Database [9]

### Software and Tools
  * PubTator

### Public Data and Repositories
  * NCBI Gene Expression Omnibus

## Software Dependencies
### SPARQL Endpoint APIs
  * R Shiny
  * Python
  * Network Generation, Inference, and Visualization
  * Python - Networkx
### Bioinformatic Analyses
  * R + Bioconductor . 


## Collaborators
  * University of Colorado Denver Anschutz Medical Campus
  * Database Center for Life Science
  * University of Maryland, Baltimore County

### References
  1. Pandey AK et al. PLoS One. 2014:PMC3921226 
  2. Riba et al. Sci Rep. 2016:PMC4838989 
  3. Anderson et al. Placenta. 2012:PMID22197626 
  4. [Preeclampsia Foundation](https://www.preeclampsia.org/)
  5. [PubAnnotation](http://pubannotation.org/)
  6. [DisGeNET](http://www.disgenet.org/web/DisGeNET/menu)
  7. [Orphanet](http://www.orpha.net/consor/cgi-bin/index.php)
  8. Livingston et al. BMC Bioinformatics. 2015:PMC4448321
  9. Peterson et al. J Mol Biol. 2013:PMC3807015