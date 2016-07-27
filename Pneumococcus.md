# Group

Arianna Miles-Jay, Solomon Christopher, Chiara Chiavenna, Lindsay Margoles

# Notes

- Lindsay: bacteriology + serology + vaccine types
- Chiara: replacement in serotypes after vaccination (time series)
- Arianna: phylogenetics/recombination
- Solomon: longitudinal models

[Lindsay]

# Bacteriology
-The "Name Game": Streptococcus pneumoniae = S. pneumoniae = Strep pneumo = pneumococcus 

-Gram positive coccus, characteristically seen clinically as a lancet-shaped  diplococcus 

-Resides in the nasopharynx in asymptomatic “carriers”, but can become invasive resulting in serious infections including: ear infections,  pneumonia, meningitis, septic arthritis, bacteremia (bacteria in the blood stream) resulting in septic shock.

-Has a polysaccharide capsule which is important for virulence and is used for serotyping of the ~94 known serotypes. The polysaccharide capsule facilitates adhesion and invasion of tissues as well as evasion from the host immune cells.

-Has a well conserved core genome, but is able to accept horizontal transfer of genetic elements (via transformation) from other pneumococci (or other bacterial species)—>increased diversity due to recombination events

# Serology
More than 90 distinct serotypes have been identified around the world. There are two pneumococcus vaccines that are currently in use: one vaccine contains 23 serotypes that causes about 90% of invasive disease. Another, a conjugate vaccine, contains 7 serotypes which are thought to cause about 65-80% of invasive disease (http://www.who.int/biologicals/vaccines/pneumococcal/en/). 

# Available vaccines 
-Pneumovax (Pneumococcal polysaccharide, PPV-23) and Preener (protein-conjugate vaccine, PCV-13: 1, 3, 4, 5, 6A, 6B, 7F, 9V, 14, 18C, 19A, 19F and 23F)

-ACIP (Advisory Committee on Immunization Practices) recommended vaccine schedule: 
![(http://www.cdc.gov/vaccines/schedules/downloads/adult/adult-combined-schedule.pdf)]


## Ecology

- 1970s: multidrug-resistant clones of pneumococcus emerge. Decreased susceptibility to antibiotics is a big concern.

- Anti-bacterial vaccination is encouraged to limit the spread of the antibiotic-resistant strains.

- After the introduction of a heptavalent conjugate polysaccharide vaccine (PCV7), a decrease in the frequency of invasive disease and carriage have been observed.

![](http://www.cdc.gov/vaccines/pubs/surv-manual/images/chapt11-fig1.gif)
which includes capsule type 23F as one of its seven antigens, a decrease in the frequency of serotype 23F invasive disease and carriage has been observed. 

- However, this has been accompanied by a rise in disease caused by nonvaccine-serotype pneumococci, such as the multidrug-resistant serotype 19A.

![](http://www.thelancet.com/cms/attachment/2032919183/2049231570/gr1.jpg)
- There is evidence for competition between different strains → the non-vaccine strains benefit from the decline of the vaccine-strains.

- New concern: only the strain composition is altered, but no change is achieved in the prevalence of the carriage of pneumococcal strains.

- Based on evidence frommultilocus sequence typing (MLST) from America (12) and Europe (13), some of these are thought to include capsule switch variants of PMEN1 lineage.



## Phylogenetics / Genetics

The genome of Pneumococcus is about 2 million base pairs, with a core genome made up of 1553 genes. There are >200 sequence types that have been identified, however, there are a relatively small number of STs (and serotypes) that have been implicated in causing invasive disease.  One lineage of Pneumococcus, known as PMEN1, has historically been implicated in causing a significant portion of antibiotic resistant pneumococcal infections.  

Pneumococcus is HIGHLY recombinogenic, which makes phylogenetic studies difficult. In a recent study that examined 240 PMEN1 isolates, of the 57,736 SNPs that were identified, 50,720 (88%) were due to recombination events. These recombination events are not equal opportunity. For example, they occur more frequently in genes that regulate capsule biosynthesis, and capsules are important in Pneumococcus pathogenesis. 

![](https://d2ufo47lrtsv5s.cloudfront.net/content/sci/331/6016/430/F2.large.jpg)

The plasticity of the Pneumococcus genome has contributed to its continued success in the face of clinical interventions such as vaccination, as described in more detail below. 


## Inferring competition from longitudinal data

- Commonly used dataset types: Longitudinal data from small social groups (DCC, schools, households)

- Models: Event-history models (SIS-CTMC) with competition parameters scaling acquisition and clearance rates

- Inference: ML, Bayesian inference by data augmentation, ABC

- References: Melegaro et al. Am. J. Epi (2007), Auranen et al. Am. J. Epi (2009), Hoti et al. BMC (2009), Mehtälä et al. Epidemiol (2013), Numminen et al. Biometry (2013).