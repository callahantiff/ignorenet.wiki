# Project Description
Integrating biological knowledge with experimental data is vital for understanding the mechanisms underlying complex diseases and clinical phenotypes. Most genes differentially expressed in association with a disease have no currently described disease-associated function in the literature [PMC3921226, PMC4838989]. This project integrates existing linked open biomedical resources and software/tools with publicly available high-throughput data repositories to identify and annotate the function of uninvestigated disease-associated genes. 
<br><br>
Please see the [Project Development](https://github.com/callahantiff/ignorenet/wiki/Project-Development) page for updates and details regarding the work flow.

## Use Case: 2017 BioHackathon

Preeclampsia is a leading cause of maternal and fetal morbidity and mortality. Currently, there is no cure for preeclampsia except delivery of the placenta, which is central to preeclampsia pathogenesis. Transcriptional profiling of human placenta from pregnancies complicated by preeclampsia and control has been extensively performed to identify differentially expressed genes (DEGs). DEGs are identified using unbiased assays, however the decisions to investigate DEGs experimentally are biased by many factors (e.g., investigator interests, available reagents, knowledge of gene function) causing many DEGs to remain uninvestigated. To address this shortcoming, we utilized existing linked open biomedical resources and publicly available high-throughput transcriptional profiling data to identify and annotate the function of currently uninvestigated preeclampsia-associated DEGs. Using the keyword “preeclampsia”, we identified and reviewed 68 publicly available human gene expression experiments deposited in the Gene Expression Omnibus. Meta-analysis of the 13 experiments meeting our inclusion criteria generated a list of 273 DEGs. We annotated these genes using a knowledge graph constructed with Semantic Web Technologies that contained several Open Biomedical Ontologies and publicly available datasets. The relative complement of the annotation-derived and meta-analysis derived genes were identified as the uninvestigated preeclampsia-associated genes. Experimentally investigated DEGs were then identified from published literature based on semantic and syntactic annotations to PubMed abstracts by PubTator and PubAnnotation. Finally, novel biological relationships between experimentally investigated and uninvestigated preeclampsia-associated genes were identified by learning neuro-symbolic logic embeddings to predict missing edges in the knowledge graph. 

## Project Updates!
[2017 BioHackathon Presentation](https://www.dropbox.com/s/coa5ncruk8oz3fw/Callahan_Biohackathon_2017.pdf)  

[Application Demo](https://callahantiff.shinyapps.io/ignorenet/)  

**December, 2017** Preliminary results were presented at the 15th Annual [Rocky Mountain Bioinformatics Conference](https://www.iscb.org/rocky2017) in Aspen, CO.  

**April, 2018** Won best poster at the Power of Informatics to Advance Health Conference. The winning poster is shown below.
<img src="https://github.com/callahantiff/ignorenet/blob/master/images/POI_Poster.png" width="1000">