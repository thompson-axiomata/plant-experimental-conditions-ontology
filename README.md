## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Plant Experimental Conditions Ontology · Independent study guide

[Explore Plant Experimental Conditions Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#peco-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/peco/) · [Publisher resource](https://obofoundry.org/ontology/peco.html)

2025-12-02 · Planteome. Release OWL. Imported files are not included. [Publisher download](https://raw.githubusercontent.com/Planteome/plant-experimental-conditions-ontology/a2d50163cad0b6a55f956de30d91b0f11815029d/peco.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Plant Experimental Conditions Ontology (PECO) architecture: domain"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/plant-experimental-conditions-ontology/"><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-experimental-conditions-ontology/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Plant Experimental Conditions Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/plant-experimental-conditions-ontology/) · 518 classes, 0 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/peco.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/peco> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/peco/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/peco.html) |

Record the treatments and growing conditions of a plant experiment so another lab can repeat it.

```mermaid
flowchart LR
    A["Seedling"] -->|"exposed to"| B["Salt treatment"]
    B -->|"recorded in"| C["Growth experiment"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [Planteome/plant-experimental-conditions-ontology](https://github.com/Planteome/plant-experimental-conditions-ontology) at [`a2d50163ca`](https://github.com/Planteome/plant-experimental-conditions-ontology/commit/a2d50163cad0b6a55f956de30d91b0f11815029d). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-experimental-conditions-ontology/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=plant-experimental-conditions-ontology">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-experimental-conditions-ontology">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=plant-experimental-conditions-ontology">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=plant-experimental-conditions-ontology">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-experimental-conditions-ontology">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=plant-experimental-conditions-ontology">Book a call</a></p>

---

[![NSF-1340112](https://img.shields.io/badge/NSF-1340112-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1340112)
[![DOI](https://zenodo.org/badge/39785266.svg)](https://zenodo.org/badge/latestdoi/39785266)

# plant-experimental-conditions-ontology
Repository for the Plant Experimental Conditions Ontology
The current release version of the PECO can be accessed through its official PURLs:

    * http://purl.obolibrary.org/obo/peco.owl
    * http://purl.obolibrary.org/obo/peco.obo

Or at http://planteome.org/

All releases can be found here: https://github.com/Planteome/plant-experimental-conditions-ontology/releases

This repository contains the most current, working version of the PECO editors' file: peco-edit.owl
(path plant-experimental-conditions-ontology > src > ontology > peco-edit.owl)

Note that if you are NOT a Planteome ontology developer then you are probably in the wrong place.

Note that this file is subject to frequent changes, and may contain terms that will later destroyed (permanently deleted from the ontology, rather than made obsolete). Users should use this file with caution.

** DO NOT EDIT peco.obo OR peco.owl **
