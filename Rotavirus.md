# Group

Jennifer Coomes, Guy Baele, Daniel Reeves, Raabya Rossenkhan

# Notes

Double stranded RNA virus, immunity develops with each infection so adults are basically immune.

8 species: 90% is species A, rest are B-H. 

So far, five groups (A to E) have been defined for RVs, with phylogenetic evidence suggesting the existence of three more (groups F to H). Virus strains belonging to different RV groups appear not to be able to exchange genome segments, i.e., reassort their genomes, during co-infection. In contrast, virus strains belonging to the same group can reassort their genomes, providing a mechanism for the evolution of novel viruses (Muller and Johne, 2007).

Fecal-oral transmission, damages small intestine and gastroproblems

Enzyme linked immunosorbent assay (ELISA), antibodies and color change detect antigen

2 vaccines have been created: RotaTeq and Rotarix. 
The first rotavirus vaccine, RotaTeq, is made from a strain of rotavirus that was originally isolated from a calf. Human rotavirus proteins responsible for evoking protective antibodies, but incapable of causing disease, were also added. This combination of a calf rotavirus, which can't cause disease in children, with human rotavirus proteins, which protect against disease, allows babies to develop immunity without getting sick.
The second rotavirus vaccine, Rotarix, is made from one type of rotavirus originally isolated from a person and weakened in the lab.

### Serology

Outline
Serological binding and neutralization data
Antigenic cartography
Exercise: Antigenic map
Original antigenic sin

1980 Research by Nicolaieff et al:

Use of electron microscope grids

Coats of grids with Protein A and Rotavirus Anti-serum

Presence o88f antibodies helps to produce more Rotavirus and increases its visability

Protein A and Rotavirus Antiserum increased visibility (71% visability of Rotavirus with vs. 20% on standard electron microscope grids)

Reference
Nicolaieff, A., Obert, G., van Regenmortel, M.H. (1980). Detection of rotavirus by serological trapping on antibody-coated electron microscope grids.  Retreived on July 26, 2016 from: http://www.ncbi.nlm.nih.gov/pmc/articles/PMC273529/

1998 research Menchaca et al

70 infants with NtAb titers determined, 37 of which included an epitope blocking assay 

For infants, panels used Rotavirus reassortants with one human Rotavirus surface protein (G1, G4, VP7, P1A, P1B, VP4 serotypes) and one heterologous animal Rotavirus strain

Each surface protein created homotypic and heterotypic NtAbs

More subconversion to VP4 than VP7 by both tests, but titers found higher in VP7 vs VP4

G1 VP7 responded more to G1 and G3 VP7
G3 VP7 and P1A VP4 had homotypic responding

Reference:
Menchaca, G., Padilla-Noriega, L., Méndez-Toss, M., Contreras, J.F., Puerto, F.I., Guiscafré, H., Mota, F., Herrera, I., Cedillo, R., Muñoz, O., Ward, R., Hoshino, Y., López, S., Arias, C.F. (1998). Serotype specificity of the neutralizing-antibody response induced by the individual surface proteins of rotavirus in natural infections of young children.  Retrieved on July 26, 2016 from: http://cvi.asm.org/content/5/3/328.long

2013 Australia Department of Health, Serology Tests

Uses clotted blood and stool samples 7 days after beginning of illness. 

Serology is not considered high diagnostic tool due to high seropositivity in Group A Rotavirus in children and adults.(why?) 

Stool can be tested immediately to determine illness where Rotavirus IgM is tested 7 days after illness begins, thus serum is less likely to be used for diagnostics.

Serum IgA best marker for Rotavirus vaccine studies and indicator for reinfection with serology tests.

In Australia, no kits are available test for Rotavirus antibodies.

Reference

Australia Government Department of Health (2013). Rotavirus laboratory case definition (LCD). Retrieved on July 26, 2016 from: http://www.health.gov.au/internet/main/publishing.nsf/Content/cda-phlncd-rotavirus.htm

### Timeseries data

If I actually had the time, there are some interesting points to be made about the virus. I would probably start with an SIR model incorporating these facts:

1. The virus basically only infects 5 year olds. 

2. Immune protection is extremely successful so we might allow for 2 susceptible compartments having very different infectivity parameters.

3. The virus can live for 10-20 days in the environment, so there is a large reservoir in that sense as well.

4. The virus is very seasonal, which appears to both be due to faster viral degradation at higher temperatures, increased contact in colder climates when people are inside and closer to one another, and potentially even immune weakness due to vitamin D deficiency. See Celik et al. 2015 though I can't understand why colder months have higher humidity.
Perhaps the system might be something like

$$ \dot{S}_k = \mu - \beta_k(t) S_k I - \alpha $$
$$ \dot{S}_a = \alpha - \beta_a(t) S_a I $$
$$ \dot{I}_k = \beta_k(t) S_k I - \gamma R_k  $$
$$ \dot{I}_a = \beta_a(t) S_a I  - \gamma R_a $$
$$ \dot{R}_i = \gamma (R_k+R_a) $$
$$ \dot{V} = \pi I - \delta V $$

given kids subscripted $k$ and adults subscripted $a$. We also have free virus $latex V$ that is produced proportional to the number of infectives and cleared with the rate $latex \delta$. Then the number of infecteds is $latex I=I_k+I_a+\phi V$, the sum of all infecteds and with a conversion rate between free virus. Then we would have that the infectivities obey $latex \beta_k(t) \gg \beta_a(t)$ but are both seasonally forced with some oscillating function of time. We have $latex \mu$ the birth rate, $latex \alpha$ the aging rate, $latex \gamma$, and the recovery rate which we assume to be the same for all.

I wanted to do some dynamical systems analysis, but actually the dynamics aren't that interesting in the observed data... Maybe I'll get back around to studying this system in more detail.
### important point: rotavirus survives for 10-20 days outside of hosts 

(see Rao et al. "Isolation of enteroviruses from water, suspended solids, and sediments from Galveston Bay: survival of poliovirus and rotavirus adsorbed to sediments." Applied and environmental microbiology 48.2 (1984): 404-409.)

"The seasonal change in rotavirus gastroenteritis frequency is clearly shown."

Now using (Celik et al. "Rotavirus and adenovirus gastroenteritis: time series analysis." Pediatrics International 57.4 (2015): 590-596.)

Cold weather makes people stay indoors, closer to others and contaminated surfaces, but that too cold means people never leave and meet one another

Also though, low temperatures can cause the virus to stay alive for a longer time when the infection is carried to open areas, they find optimal transmission around 9 deg C

Maybe too winter means vitamin D deficiency, which has effects on immune system?

http://dbrvs.weebly.com/hosting.html

### Genetic data

Before the licensing of the RotaTeq and Rotarix vaccines, two new genotypes, G9 and G12, emerged in the human population and were able to spread across the entire globe in a very short time span. Based on 356 sequences for G9 and 140 sequences for G12, Matthijnsens et al. (2010) estimated mutation rates (nt substitutions/site/year) of 1.87 x 10-3 (1.45–2.27 x 10-3) for G9 and 1.66 x 10-3 (1.13–2.32 x 10-3) for G12.

![](http://mbe.oxfordjournals.org/content/27/10/2431/F1.large.jpg)

For both the G9 and G12 strains, one particular (sub) lineage was able to disseminate and cause disease across the world. The most recent common ancestors of these particular two lineages were dated back to 1989 (1986–1992) and 1995 (1992–1998) for the G9 and G12 genotypes, respectively. These estimates suggest that a single novel RV (e.g., a vaccine escape mutant) can spread worldwide in little more than a decade (Matthijnssens et al., Mol. Biol. Evol., 2010).

An interesting estimate is the divergence time of 1985 (1976–1993) for the porcine and human G9 subclusters isolated in Japan and China around the change of the millennium. This suggests that in the mid-1980s, an interspecies transmission might have occurred from a RV from a porcine to a human host or vice versa, not only resulting in a successful infection but also a transmission among members of the new host species. The fact that the diversity inside the porcine subcluster appears to be greater than the diversity inside the human sub-cluster is suggestive for a transmission from a porcine to a human host (Teodoroff et al. 2005).

![](http://www.seniorark.com/Humor/pig%20and%20child.gif)

Although the G9 and especially G12 RV genotypes have received only recently the full attention of researchers, the TMRCA estimates of Matthijnssens et al. (2010) suggest that they must have been around at least since the 1920s and 1950s, respectively, in the human or an animal host. The authors suggest an interspecies transmission between a human and a pig (or vice versa) in the mid-1980s. Their data suggest the occurrence of interspecies transmissions of RVs between human and porcine hosts, but does not allow to pinpoint the original host of origin for either the G9 or the G12 RV strains, and an increased surveillance in animals and especially in pigs will be necessary to answer this question.