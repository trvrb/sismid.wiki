# Group

Arianna Miles-Jay, Solomon Christopher, Chiara Chiavenna, Lindsay Margoles

# Notes

- Lindsay: bacteriology + serology + vaccine types
- Chiara: replacement in serotypes after vaccination (time series)
- Arianna: phylogenetics/recombination
- Solomon: longitudinal models

[Lindsay]

# Bacteriology
-The "Name Game": _Streptococcus pneumoniae_ = _S. pneumoniae_ = Strep pneumo = pneumococcus 

-Gram positive coccus, characteristically seen clinically as a lancet-shaped  diplococcus 

-Resides in the nasopharynx in asymptomatic “carriers”, but can become invasive resulting in serious infections including: ear infections,  pneumonia, meningitis, septic arthritis, bacteremia (bacteria in the blood stream) resulting in septic shock.

-Has a well conserved core genome, but is able to accept horizontal transfer of genetic elements (via transformation) from other pneumococci (or other bacterial species)—>increased diversity due to recombination events

-Has a polysaccharide capsule which is important for virulence and is used for "serotyping" of the ~94 known serotypes. The polysaccharide capsule facilitates adhesion and invasion into tissues as well as evasion from host immune cells.

# Serology and vaccines
More than 90 distinct serotypes have been identified around the world. There are two pneumococcal vaccines that are currently in use: one vaccine contains 23 serotypes that causes about 90% of invasive disease. Another, a conjugate vaccine, contains 13 serotypes which are thought to cause about 65-80% of invasive disease (http://www.who.int/biologicals/vaccines/pneumococcal/en/). 

-2 currently available and recommended vaccines:
      1. Pneumovax (Pneumococcal polysaccharide, PPV-23) 
      2. Prevnar (protein-conjugate vaccine, PCV-13: 1, 3, 4, 5, 6A, 6B, 7F, 9V, 14, 18C, 19A, 19F and 23F)

-ACIP (Advisory Committee on Immunization Practices) recommended vaccine schedule: 
![(http://www.cdc.gov/vaccines/schedules/downloads/adult/adult-combined-schedule.pdf)]
![(https://www.cdc.gov/vaccines/schedules/hcp/imz/child-adolescent.html)]
      1. Pediatric recommendations (2016): 
              -PCV13 @ age (months) 2, 4, 6, 12 for all; booster at 4-6yrs for select conditions
              -PPSV23 1yr after PCV13 for select conditions
      2. Adult recommendations (2016):

## Ecology

- 1970s: multidrug-resistant clones of pneumococcus emerged. Decreased susceptibility to antibiotics started to be a big concern. Anti-bacterial vaccination was encouraged to limit the spread of the antibiotic-resistant strains.

- After the introduction of a heptavalent conjugate polysaccharide vaccine (PCV7), a decrease in the invasive pneumococcal disease has been observed (children <5 years old in the time serie).

![](http://www.cdc.gov/vaccines/pubs/surv-manual/images/chapt11-fig1.gif)

- Evidence for competition between different strains: the non-vaccine strains benefit from the decline of the vaccine-strains. A PCV13 vaccine was introduced.

- New concern: only the strain composition is altered, but no reduction in the burden of disease is achieved.
![](http://www.thelancet.com/cms/attachment/2032919183/2049231570/gr1.jpg)

## Phylogenetics / Genetics

The genome of Pneumococcus is about 2 million base pairs, with a core genome made up of 1553 genes (https://en.wikipedia.org/wiki/Streptococcus_pneumoniae). There are >5000 sequence types that have been identified (http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3209096/), however, there are a relatively small number of STs (and serotypes) that have been implicated in causing invasive disease.  One lineage of Pneumococcus, known as PMEN1, has historically been implicated in causing a significant portion of antibiotic resistant pneumococcal infections.  

Pneumococcus is HIGHLY recombinogenic, which makes phylogenetic studies difficult. In a recent study that examined 240 PMEN1 isolates, of the 57,736 SNPs that were identified, 50,720 (88%) were due to recombination events (http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3648787/). This recombination makes phylogenetic studies difficult, because only vertically acquire SNPs can be used to build phylogenetic trees. These recombination events are also not equal opportunity. For example, recombination events, as well as insertion/deletion events, occur more frequently in genes that regulate capsule biosynthesis. These capsules are major surface structures and contain surface antigens that are targets of pneumococcal vaccines. The figure below highlights the phylogeography and sequence variation of PMEN1. 

![](https://d2ufo47lrtsv5s.cloudfront.net/content/sci/331/6016/430/F1.large.jpg)

Overall, the plasticity of the Pneumococcus genome has contributed to its continued success in the face of clinical interventions such as vaccination, as described above. 


## Inferring competition from longitudinal data

- Commonly used dataset types: Longitudinal data from small social groups (DCC, schools, households)

- Models: Event-history models (SIS-CTMC) with competition parameters scaling acquisition and clearance rates

- Inference: ML, Bayesian inference by data augmentation, ABC

- References: Melegaro et al. Am. J. Epi (2007), Auranen et al. Am. J. Epi (2009), Hoti et al. BMC (2009), Mehtälä et al. Epidemiol (2013), Numminen et al. Biometry (2013).