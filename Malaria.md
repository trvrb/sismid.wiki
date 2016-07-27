# Group

Kyle Gustafson, Sean Wu, Thu Tran

# Contents
1. Introduction:
     * Prevalence:
          - One of the oldest known diseases.
          - Peak 2003: 232m cases, 1.2m deaths worldwide.
          - 2013: 198m cases, 584k deaths.

     * _Plasmodium_ species in human:
          - _Plasmodium falciparum_ widely studied
          - _Plasmodium vivax_
          - _Plasmodium malariae_
          - _Plasmodium ovale_

     * The life cycle of _Plasmodium falciparum_.
          ![P.falciparum life cycle (source: CDC)](https://www.cdc.gov/malaria/images/graphs/life_cycle/malaria_lifecycle.gif)
                  _Plasmodium falciparum_ life cycle from CDC

          ![P.falciparum life cycle (source: Nilssons et al. 2015, PLOS Pathogens)](http://journals.plos.org/plospathogens/article/figure/image?size=large&download=&id=info:doi/10.1371/journal.ppat.1004871.g001)
                  _Plasmodium falciparum_ life cycle from Nilssons et al. 2015, PLOS Pathogens

2. Timeseries
     ![](https://thuontheblog.files.wordpress.com/2016/07/thomson-asexual-sexual-pf.jpg)
            Ross and Thomson 1910

     ![](https://thuontheblog.files.wordpress.com/2016/07/sompob1.png)
            Saralamba 2015, PhD Thesis; Data: Collins and Jeffery 1999, AJTMH

     ![](https://thuontheblog.files.wordpress.com/2016/07/initial_waves-manson.png)
            Manson's Tropical Diseases, 23rd Edition

      PfEMP1 <--- engage receptors like ICAM1, VCAM1, CD36, E-selectin... ---> adhere to microvascular endothelium ("cytoadherence") ---> removed from cirluation ---> avoid spleen, waves of parasitemia.

3. Antigenic switching
     * _var_ gene encoded Erythrocyte Membrane Protein 1 (PfEMP1)

           These proteins are expressed on the surface of the infected red blood cells and are important to both the pathogen and the host's immune system; they control both how well the infected cells adhere to host cells but also the ease at which the host immune system can locate the infected cells. Transcriptional switching can occur between the about 60 _var_ genes which controls which PfEMP1 proteins are expressed on the surface to evade antibody response. In addition, these genes are subject to mutually exclusive transcriptional switching. This means that _falciparum_ parasites are subject to 2 opposing pressures: if too many proteins are expressed the parasite may easily be detected by the host immune system; if too few proteins are expressed the parasite will not be able to bind enough host cells.

     * Mathematical model of _var_ gene transcription profiles

          Clones of different genotypes of _Pf_ showed very different patterns of gene transcription. In particular, it was shown that while the phenotypes presented were relatively stable, there were fluctuations in the gene expression. The authors decided to use a model to investigate how these switching profiles developed. This was a stochastic matrix (rows sum to 1), where the element [i,j] described the probability of switching from gene i to gene j, given gene i is "on" in the starting state. 

     * Genetic Algorithms for Discrete Optimization Problem

         The regulatory system was modeled by creating a network from the stochastic matrix where nodes were genes and edges represented the transition probabilities. To try to balance these two competing demands the authors used genetic algorithm to optimize for both average path length (maximize) and robustness of network to removal of individual nodes. Increasing average path length represents the pressure to avoid the host immune system while robustness represents the pressure to easily be able to switch between genes. Optimizing only for average path length gave a circular network while optimizing for robustness led to a fully connected network. Optimizing for both led to a mixed network where there are some nodes with a high out-degree and some nodes with a high in-degree that the authors posit is an evolutionary compromise between the two competing demands.

![Network of gene transcription](http://journals.plos.org/plospathogens/article/figure/image?size=large&id=info:doi/10.1371/journal.ppat.1001306.g003)


      * Testing Hypotheses by Within-host Model

       The results from the optimization algorithm to determine the _var_ gene transcription profile was used in a within-host model and compared to data. The discrete time stochastic model took into account both specific and non-specific immune response as well as how parasite loads changed as a result of _var_ gene expression. The model proved to be able to fit data well.