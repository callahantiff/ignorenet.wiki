This page documents the project progress over the course of the 2017 BioHackathon.  

Group: Tiffany Callahan, Adrianne Stefanski, Bill Baumgartner, Jin-Dong Kim, and Toyofumi Fujiwara  


## Monday, September 11th, 2017
### Goal: Discuss Hackathon goals, define project scope, and outline project steps
Today we met as a group to discuss the proposed project and goals for the hackathon. The initial project plan changed slightly in that we decided to focus on developing a tool that leverages open source software, data, and linked open data resources for a biologist. When meeting as a team we outlined the following steps that need to be completed in order to create a successful proof-of-concept:
  * Investigate Rocker - an Docker container for an R Shiny project
  * Review R Shiny documentation
  * Verify existing R code used to analyze the different types of data that are available on GEO
    * Identify aspects that still need to be automated so they can be incorporated into the R Shiny workflow
  * Provide Jin-Dong with a set of genes to run against [PubAnnotation](http://www.pubannotation.org/)
  * Discuss the potential for incorporating [LODQA](http://lodqa.org/) into workflow
  * Add code to run federated SPARQL queries from R Shiny workflow    
    * Work with existing OWL-NETS code to accommodate template queries to fun against KaBOB and PubAnnotation

#### Unresolved Issues: None yet (:D)

## Tuesday, September 12th, 2017
### Goals:
  1. Stand up Ignorenet Docker container
  2. Fully automate and integrate GEO workflow into R Shiny workflow
  3. Verify PubAnnotation coverage of preeclampsia sample gene list
The primary goals for today are to get the Rocker container set-up and to completely automate and integrate the R code necessary to run the GEO analysis portion of the workflow into the Shiny workflow. Specific steps needed to complete the second part of today's goals are described below.

Steps to Create ignorenet Docker Container:
 > 1. Install Docker on your machine -- https://www.docker.com/
 > 1. Next, build the `ignorenet` Docker image using the following command:
     `docker build -t callahantiff/ignorenet:0.1 .`
 > 1. Once built, the image can be run using:
     `docker run --rm -p 3838:3838 --name ignorenet callahantiff/ignorenet:0.1`

Steps to Automate GEO Data Analysis Portion of Workflow:
  1. Create an R Shiny Dashboard app
  2. Add code that returns details about GSE Accession identifiers given a disease and organism as search terms
    * Output should be a table that has checkboxes a biologist can use to select GSEs that should be carried forward for downstream analysis  
  3. Verify existing code and outline areas that still need automation
    * Run through each step of pipeline and confirm which figures to use in Shiny app
    * Check gene annotation across Illumina, Affymetrix, Agilent, NimbleGen, and Applied Biosystems platforms . 

#### Unresolved Issues: 
Need to complete the GEO pipeline, but am having difficulty with identifying a robust way to automate the selection of sample groups due to inconsistencies in the GEO data repository.

## Wednesday, September 13th - Friday, September 15th, 2017
### Goals: 
  1. GEO analysis pipeline either needs to be complete or needs to be put on hold to ensure the remaining pipeline steps can be completed prior to the end of the hackathon.
  2. Build PubDictionaries for preeclampsia-disease and -gene concepts for PubAnnotation (updates included below)  
      * 19,721 abstracts about preeclampsia
      * New annotation for: preeclampsia references; preeclampsia genes (HGNC); glycogenes
      * Existing annotation in PubAnnotation: anatomical entities (UBERON); phenotypes (HPO); sentences/syntactic dependency relations
      * SPARQL query templates to find: cooccurrence in abs/sentences/syntactic paths
  3. Write KaBOB SPARQL queries that can be automated.  

#### Unresolved Issues: 
The framework for the web application is not yet completely functional - the individual pages work, but the system needs to be hooked up in such a way that the analysis can be run from start to finish. Specific steps that are still needed are described in detail below. 
  


## Post-Biohackathon To-Do list:
#### Gene Expression Pipeline
  1. Add code in dashboard that shows user progress when downloading data.  
  2. Add option to download analyzed data (e.g., differential expression analyses results)
  3. Extend code to analyze raw expression data - this may not be a reasonable change and it might be better to stick with a tool that is focused on using the normalized data available on GEO.
  4. Need to test the tool's use for a use case other than preeclampsia.
  5. Add Namespaces for R code - in general, the code needs to be cleaned up.
  6. Need a more efficient way to process probe identifiers - currently only keeping those with a valid probe id and gene symbol (submitted to GEO by author). This may not be the most efficient way to annotate GEO data and could result in a large loss of data for the probes that current have no 
  7. Add code that allows the user to choose their group assignments (this has to be factored into limma contrast /design matrix)
#### Annotation Pipeline  
  1. Need to create code to perform both literature- and ontology-based annotation.
  2. Code for KaBOB needs to be updated as well as OWL-NETS for network representation.
  3. Need to flesh out analytics for determining and interpreting the ignorome and decide what types of analyses we want to perform in order to show case that.
  4. Create pipelines to pull data from sources via SPARQL endpoints.
#### Evaluation
  1. Meet with Adrianne to go over hackathon progress and review current results.