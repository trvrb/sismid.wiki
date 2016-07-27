# Group

Arianna Miles-Jay, Solomon Christopher, Chiara Chiavenna, Lindsay Margoles

# Notes

- Lindsay: bacteriology + serotypes + vaccine types
- Chiara: replacement in serotypes after vaccination (time series)
- Arianna: phylogenetics/recombination
- Solomon: longitudinal models


# Basic bacteriology
-The "Name Game": Streptococcus pneumoniae = S. pneumoniae = Strep pneumo = pneumococcus 

-Gram positive coccus, characteristically seen clinically as a lancet-shaped  diplococcus 

-Resides in the nasopharynx in asymptomatic “carriers”, but can become invasive resulting in serious infections including: ear infections,  pneumonia, meningitis, septic arthritis, bacteremia (bacteria in the blood stream) resulting in septic shock.

-Has a polysaccharide capsule which is important for virulence and is used for serotyping of the ~94 known serotypes. The polysaccharide capsule facilitates adhesion and invasion of tissues as well as evasion from the host immune cells.

-Has a well conserved core genome, but is able to accept horizontal transfer of genetic elements (via transformation) from other pneumococci (or other bacterial species)—>increased diversity due to recombination events

# Available vaccines 
-Pneumovax (Pneumococcal polysaccharide, PPV-23) and Preener (protein-conjugate vaccine, PCV-13: 1, 3, 4, 5, 6A, 6B, 7F, 9V, 14, 18C, 19A, 19F and 23F)

-ACIP (Advisory Committee on Immunization Practices) recommended vaccine schedule: 
![(http://www.cdc.gov/vaccines/schedules/downloads/adult/adult-combined-schedule.pdf)]

[Chiara]
- Colonization precedes the development of disease in the individual, and the nasopharynx acts as the main reservoir from which the bacteria are spread between individuals in the community. As high penicillin resistance levels are reported in pneumococci today, modeling trends and evaluating the effect of interventions are of great interest.

- Since prevalence is a composite of both the incidence and the duration of carriage, an understanding of this relationship requires a separation of the two components. Large variations in the duration of nasopharyngeal pneumococcal carriage have been observed. Age has been reported to be an important determinant, with the longest duration of carriage seen in the youngest individuals (7, 19, 25). Serogroups 6, 19, and 23 are carried for longer periods than other serogroups (11, 25).

![](http://jcm.asm.org/content/45/3/948/F1.large.jpg)
ref: http://www.ncbi.nlm.nih.gov/pmc/articles/PMC1829115/

It is unclear why some serotypes can persist at all: they are more easily cleared from carriage and compete poorly in vivo. Weak serotype-specific immunity and an acquired response not specific to the capsule can together reproduce
observed diversity.

## Serology of Pneumococcus
More than 90 distinct serotypes have been identified around the world. There are two pneumococcus vaccines that are currently in use: one vaccine contains 23 serotypes that causes about 90% of invasive disease. Another, a conjugate vaccine, contains 7 serotypes which are thought to cause about 65-80% of invasive disease (http://www.who.int/biologicals/vaccines/pneumococcal/en/). 

## Phylogenetics / Genetics

The genome of Pneumococcus is about 2 million base pairs, with a core genome made up of 1553 genes. There are >200 sequence types that have been identified, however, there are a relatively small number of STs (and serotypes) that have been implicated in causing invasive disease.  One lineage of Pneumococcus, known as PMEN1, has historically been implicated in causing a significant portion of antibiotic resistant pneumococcal infections.  

Pneumococcus is HIGHLY recombinogenic, which makes phylogenetic studies difficult. In a recent study that examined 240 PMEN1 isolates, of the 57,736 SNPs that were identified, 50,720 (88%) were due to recombination events. These recombination events are not equal opportunity. For example, they occur more frequently in genes that regulate capsule biosynthesis, and capsules are important in Pneumococcus pathogenesis. 

![](https://d2ufo47lrtsv5s.cloudfront.net/content/sci/331/6016/430/F2.large.jpg)

The plasticity of the Pneumococcus genome has contributed to its continued success in the face of clinical interventions such as vaccination, as described in more detail below. 


## Inferring competition from longitudinal data

- Commonly used dataset types: Longitudinal data from small social groups (DCC, schools, households)

- Models: Event-history models (SIS-CTMC) with competition parameters scaling acquisition and clearance rates

- Inference: ML, Bayesian inference by data augmentation, ABC

- References: Melegaro et al. Am. J. Epi (2009), Auranen et al. Am. J. Epi (2009), Hoti et al. BMC (2009), Mehtälä et al. Epidemiol (2013), Numminen et al. Biometry (2013).