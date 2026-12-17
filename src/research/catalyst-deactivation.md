---
order: 3
title: Why MoO<sub>3</sub> catalysts deactivate, and how to make them last
short_title: Catalyst deactivation
status: Manuscript in preparation
status_kind: progress
role: Lead researcher
reaction: MoO<sub>3</sub> <span class="arrow">→</span> MoO<sub>3−x</sub> (active) <span class="arrow">→</span> MoO<sub>2</sub> · MoO<sub>x</sub>C<sub>y</sub>H<sub>z</sub> · coke
# card_link: add a link here (e.g. the DOI once published) to make this project card clickable.
summary: Traced 30–70% activity loss to four concurrent failure mechanisms by correlating time-on-stream kinetics with XPS, XRD, TGA, Raman, SEM and TEM, then tested 6+ pretreatment and regeneration protocols as corrective actions.
lead: Molybdenum oxide is a promising catalyst for turning lignin into unsaturated hydrocarbons, but it slowly loses activity on stream. Before it can be used industrially, we need to know why, and whether a smarter catalyst or pretreatment can prevent it.
image: assets/img/figures/moo3-deactivation-mechanism.png
thumb: assets/img/figures/moo3-deactivation-mechanism.png
image_alt: "Proposed deactivation mechanism. Mo(VI) is reduced by H2 to active Mo(V), which is re-oxidized through the reverse Mars–van Krevelen cycle; further reduction to Mo(IV) forms a MoO2 sink with no regeneration of active sites, so the Mo(VI) source is depleted. Mo(V) increases while the HDO rate falls, so part of the Mo(V) is likely inaccessible. On the surface, graphitic carbon covers Mo(V) sites, carbidic Mo–C blocks oxygen adsorption, and oxycarbide Mo–O–C sites may slow the redox cycle. Together: Mo(VI) source depleted, MoO2 sink accumulates, Mo(V) partly inaccessible and carbon blocks sites, leading to deactivation."
image_caption: "Proposed deactivation mechanism: four concurrent pathways, from depletion of the Mo(VI) source and accumulation of a MoO<sub>2</sub> sink to Mo(V) sites made inaccessible and carbon blocking the surface."
links:
  - label: NAM29 poster (2025)
    url: publications.html
  - label: GPCS poster (2025)
    url: publications.html
skills:
  - Failure analysis
  - Time-on-stream kinetics
  - XPS · XRD · Raman
  - TGA / TPO
  - SEM · TEM
  - Corrective-action testing
  - Controlled-atmosphere reduction, oxidation and carburization
  - Hydrothermal synthesis
collaborators: M. Niu and W. Huang (Iowa State Chemistry and Ames National Laboratory), C. Fretag, B. H. Shanks
---

## The question

The literature offers two competing pictures of how MoO<sub>3</sub> loses activity during low-pressure hydrodeoxygenation. One blames **over-reduction**: active Mo<sup>6+</sup> and Mo<sup>5+</sup> species are reduced to Mo<sup>4+</sup> in MoO<sub>2</sub>, which cannot form the oxygen vacancies the reaction needs. The other proposes that a **metastable oxycarbohydride phase**, MoO<sub>x</sub>C<sub>y</sub>H<sub>z</sub>, forms during reaction and protects the catalyst from that over-reduction. Most of that evidence came from single model compounds and short runs. Real lignin vapor contains many oxygenates, and long-run behavior is what decides whether a process is viable.

## What I did

- Ran **long time-on-stream experiments** with lignin-derived model compounds, an aromatic ether (anisole) and two ketones (acetone and 3-pentanone), at several temperatures, to see how the feed and the conditions shape deactivation.
- Correlated the time-on-stream kinetics with **surface and bulk characterization** of fresh, reduced and spent catalysts: XPS, XRD, TGA, Raman, SEM and TEM.
- Designed and evaluated **6+ pretreatment and regeneration protocols** as corrective actions to extend catalyst lifetime.

## What I found

- **30–70% activity loss from four concurrent failure mechanisms.** The Mo(VI) source is depleted, an inactive MoO<sub>2</sub> sink accumulates, part of the active Mo(V) becomes inaccessible, and carbon blocks surface sites. One of them is conversion to a phase that is **20× less active**.
- **The feed sets the decay rate.** How fast the catalyst deactivates varies **5×** with feed composition.
- **Pretreatment cannot stabilize the catalyst.** Every pretreatment left a persistent **33% productivity loss per 20 h cycle**.
- **The catalyst is fully regenerable.** Calcining in air recovers full activity, so regeneration, not pretreatment, is the practical way to manage lifetime.

<figure class="plate plate-inline">
  <img src="assets/img/figures/moo3-nanosheet-synthesis.png" alt="Concept: molybdenum powder, water and hydrogen peroxide are heated hydrothermally at 150 °C to produce MoO3 nanosheets." loading="lazy">
  <figcaption>Hydrothermal route to MoO<sub>3</sub> nanosheets, a better-defined model catalyst for electron microscopy of structural changes.</figcaption>
</figure>

## Why it matters

Knowing which mechanisms drive the loss, how strongly the feed changes the decay rate, and that calcination fully restores activity feeds directly into **cycle-time and regeneration scheduling**, which is what ultimately sets the process economics.
