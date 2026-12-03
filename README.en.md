# Event Horizon Telescope (EHT): VLBI Imaging of Black-Hole Shadows

- Date: 2026-12-03 22:10 (Asia/Shanghai)
- Field: Physics (astrophysics and radio astronomy)
- Status: Open — formal statement, NOT proved

## Background

The Event Horizon Telescope (EHT) is an international very-long-baseline interferometry (VLBI) array made up of radio telescopes across the globe. It synchronizes ground-based telescopes on different continents into a single virtual telescope with an effective aperture close to Earth's diameter, aiming for direct imaging of the region around the event horizon of supermassive black holes.

- On 5–11 April 2017, the EHT observed the supermassive black hole at the center of galaxy M87 in the Virgo cluster (M87*) together with calibrators. The array comprised eight radio telescopes at six locations: Arizona (USA), Chile, Hawaii (USA), Mexico, the South Pole, and Spain.
- On 10 April 2019, the EHT Collaboration released, at simultaneous press events worldwide, the first image of a black hole: a bright ring surrounding a dark central shadow. The results were published in a six-paper focus issue of The Astrophysical Journal Letters. According to public reports, M87* lies about 55 million light-years from Earth and has a mass of about 6.5 billion solar masses.
- Sheperd S. Doeleman, EHT Project Director, is affiliated with the Center for Astrophysics, Harvard & Smithsonian; Heino Falcke, EHT Science Council Chair, is affiliated with Radboud University, the Netherlands. The first result involved more than 200 researchers worldwide.
- In 2021, the Collaboration released polarized radiation results for M87*; that observation added the Kitt Peak telescope (USA) and the NOEMA array (France) to the array.
- On 12 May 2022, the EHT released the first image of the Milky Way's central supermassive black hole, Sagittarius A* (Sgr A*). That work brought together more than 300 researchers at 80 institutions worldwide; it took about five years of supercomputing to synthesize and compare observational data against a simulation database.
- In a Nature paper published in November 2026, Samuel Lai (CSIRO, Australia) and colleagues re-analyzed the EHT data with an independent imaging algorithm; the reconstructed image closely reproduced the original ring, providing an independent verification of the ring structure in the first M87* image.

This direction is regarded as a high-impact candidate because it pushed VLBI techniques, coordinated observations, large-scale data processing and imaging algorithms to new limits, and produced the first direct visual evidence of a black-hole shadow, which can be compared with general-relativistic predictions of the photon orbit and shadow size.

## Open Problem

The central question: can a black-hole shadow image be reliably reconstructed from global VLBI interferometric measurements, and can the size and shape of the resulting bright ring be compared with the lensed photon-orbit prediction of general relativity for the measured black-hole mass, to test whether the two agree?

The formal open target is stated in Topic.lean:

    ring(I_EHT)  ≈  lensed photon orbit(M_BH)

Here I_EHT is the image reconstructed from interferometric measurements, M_BH is the measured black-hole mass, and the right-hand side is the shadow scale predicted by general relativity. In this repository the proposition is only a sorry placeholder; no proof is given, and it has not been compiled or verified in the cloud runtime.

## Expected Contribution

- Provide observational constraints on accretion flows and radiation physics in extreme gravitational environments (strong fields, high temperatures, strong magnetic fields).
- Offer an independent observational means to test general-relativistic predictions near the black-hole horizon, and to constrain parameters such as black-hole mass, spin and accretion geometry.
- Advance VLBI networking, cross-station synchronization, large-volume correlation processing and robust imaging algorithms, both in engineering and methodology.
- Provide observational clues to the formation of active-galactic-nucleus jets and co-evolution of black holes and galaxies.

## Limitations and Risks

- Black-hole imaging is a reconstruction coupled across stations, assumptions and algorithms. Some teams early on questioned whether the ring was an artifact of the imaging method; the robustness of the ring relies on cross-validation by independent algorithms and multiple datasets.
- Angular resolution is limited; separating the shadow from accretion-disk and jet-base emission remains model-dependent. Interpretation of polarization, time variability and magnetic-field structure is still ongoing.
- This repository reviews a Nobel-track candidate; it does not predict a prize. The EHT collaboration involves hundreds of researchers, and any eventual attribution and number of laureates cannot be judged here.
- Boundaries: the 2020 Nobel Prize in Physics was awarded for black-hole formation theory and for stellar-orbit observations of the compact object at the Galactic center (Penrose, Genzel, Ghez); this topic focuses on interferometric imaging and does not duplicate that direction. The 2026 Physics prize went to the IceCube Neutrino Observatory (Halzen) and the 2025 prize to superconducting quantum circuits; neither is covered here.

## References

1. CAS Voice of China / Toutiao: Astronomers capture first black-hole photo; Chinese participation, 2019-04-10. http://m.toutiao.com/group/6678278226969625092/
2. People's Daily / Xinhua: Humans see a black hole for the first time, 2019-04-11. http://m.toutiao.com/group/6678453413853790733/
3. CPC News / People's Daily: First real image of a black hole; contributions of Chinese astronomers, 2019-04-18. http://cpc.people.com.cn/BIG5/n1/2019/0418/c64387-31037326.html
4. Doeleman (EHT Director) on behalf of the EHT Collaboration, Focus on the First Event Horizon Telescope Results, ApJL, 2019-04 (paper PDF). https://www.brunosanchiz.fr/DIVERS/FirstM87EventHorizonTelescopeResults/EHT0.pdf
5. Baike: Black hole (including the 2022 Sgr A* first image and number of participating institutions). https://m.baike.com/wiki/%E9%BB%91%E6%B4%9E/19529022
6. CAS / Science and Technology Daily: Behind the first global black-hole panorama image, 2023-05-08. https://www.cas.cn/cm/202305/t20230508_4886318.shtml
7. CAS: The first black-hole donut photo re-examined (independent algorithm verifies the ring), 2026-11-13. http://www.cas.cn/kj/202611/t20261113_5124151.shtml
8. CAS / China Science Daily: New M87* image confirms a general-relativistic prediction, 2025-09-17. https://www.cas.cn/cm/202509/t20250917_5082589.shtml

## Repository Structure

    doubao-nobel-event-horizon-telescope-skill/
    ├── README.md          # Chinese abstract (this file's Chinese counterpart)
    ├── README.en.md       # English abstract, aligned section by section with the Chinese
    ├── Topic.lean         # Lean 4 open-problem stub (sorry, not proved)
    ├── lakefile.toml      # Lake project config; lean_lib named NobelDaily
    ├── lean-toolchain     # Lean 4 toolchain version
    ├── .gitignore         # Ignore build artifacts
    └── CHANGELOG.md       # Changelog (bilingual)

## Honesty Boundary

- A likely prize is a topic-selection judgment based on public research heat, impact and existing milestones. It is **not a prize prediction**, and this repository does not claim original research conclusions or observational results.
- The cloud runtime does not install the Lean toolchain or Mathlib cache; **lake build is not guaranteed to pass**. The sorry in Topic.lean only marks an open goal and **does not represent a completed proof**.
- This repository does not write or store any access credentials; tokens and passwords must not appear in files or commit messages.

## License

The code and documentation in this repository are released under the Apache-2.0 license. See Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
