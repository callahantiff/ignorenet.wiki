This page documents the project progress over the course of the BioHackathon. As described below, a goal was set for each day of the hackathon and completed work was documented in detail to include any foreseen short or long-term issues.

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

Steps to Create Ignorenet Docker Container:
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

#### Unresolved Issues: Need to complete the GEO pipeline, but am having difficulty with identifying a robust way to automate the selection of sample groups due to inconsistencies in the GEO data repository.

## Wednesday, September 13th, 2017
### Goals: GEO analysis pipeline either needs to be complete or needs to be put on hold to ensure the remaining pipeline steps can be completed prior to the end of the hackathon.  
#### Unresolved Issues:  




<br><br>

### Things to Change in Code
  1. Add code in dashboard that shows user progress when downloading data.  
  2. Add option to download analyzed data (e.g., differential expression analyses results)
  3. Extend code to analyze raw expression data
  4. Remove constraints and generalize to examples besides preeclampsia
  5. add Namespaces for R code
