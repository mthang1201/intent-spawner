## Reviewed edition (v10)

32 presentation frames followed by 7 supplementary reference frames. Short citations use author–year or official documentation labels. Own experimental results have no external citation. The full reference list is included in the PDF appendix.

# Intent Spawner — Beamer slides

- Upload the ZIP to Overleaf as a new project. Set `main.tex` as the main document and select pdfLaTeX. Compile twice (the overview uses section metadata).
- `notes.tex` compiles the same slides with Vietnamese Beamer speaker notes on the right. For slides alone, use `main.tex`. The native `\note{...}` commands can be edited in `main.tex`.
- Original layout: [Prime Algorithms](https://www.overleaf.com/articles/prime-algorithms/kyqrwmvnrwfx), Madrid default theme, 4:3. Navigation symbols are hidden for a cleaner footer; UET logo is the supplied image.
- Experimental figures are cropped from the supplied thesis PDF (vector PDF where the original is vector). The workflow diagrams on slides 9–10 are native TikZ reconstructions. The slide text and tables are editable LaTeX.
- Date is December 2026, not a confirmed defense date. Change `\date` when known.
- Slide references are clickable direct paper or official documentation links; experimental observations are the author's own measurements.
- Additional layout references: [Overleaf Beamer guide](https://www.overleaf.com/learn/latex/Beamer), [UPC Madrid thesis defense example](https://www.overleaf.com/latex/templates/upc-beamer-template/wywdgpnbstkw).

## Figure provenance
- `workflow.pdf`: source PDF page 14 (printed page 3)
- `architecture.pdf`: source PDF page 19 (printed page 8)
- `resources.pdf`: source PDF page 20 (printed page 9)
- `layers.pdf`: source PDF page 20 (printed page 9)
- `pipeline.pdf`: source PDF page 30 (printed page 19)
- `local.pdf`: source PDF page 33 (printed page 22)
- `hybrid.pdf`: source PDF page 35 (printed page 24)
- `quality.pdf`: source PDF page 46 (printed page 35)
- `wording.pdf`: source PDF page 48 (printed page 37)
- `memory.pdf`: source PDF page 50 (printed page 39)
- `compatibility.pdf`: source PDF page 53 (printed page 42)
- `storage.pdf`: source PDF page 54 (printed page 43)
- `simulation.pdf`: source PDF page 56 (printed page 45)
- `ablation.pdf`: source PDF page 57 (printed page 46)

## Direct references

Ordered by first appearance in the presentation. Each cited URL is listed once.

- [Giordani et al., SC24, 2024](https://doi.org/10.1109/SC41406.2024.00076)
- [Princeton Research Computing](https://researchcomputing.princeton.edu/)
- [Project Jupyter](https://jupyter.org/hub)
- [Stubbs et al., ACM PEARC 2020](https://doi.org/10.1145/3311790.3396648)
- [2i2c Impact Report 2024](https://2i2c.org/blog/retrospective/)
- [Project Jupyter deployment guide](https://hub.jupyter.org/deploy/)
- [Google Cloud and UC Berkeley, 2024](https://cloud.google.com/blog/products/storage-data-transfer/uc-berkeley-migrates-to-filestore-for-jupyterhub/)
- [Delimitrou and Kozyrakis, 2014](https://doi.org/10.1145/2541940.2541941)
- [Kubernetes docs](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [AWS, 2024](https://aws.amazon.com/about-aws/whats-new/2024/06/amazon-ec2-instance-type-finder-capability-aws-console/)
- [Google Cloud Compute Advisor](https://docs.cloud.google.com/compute/docs/design-with-gemini)
- [KubeSpawner docs](https://jupyterhub-kubespawner.readthedocs.io/en/latest/spawner.html)
- [Felfernig et al., 2011](https://doi.org/10.1007/978-0-387-85820-3_6)
- [Z2JH architecture](https://z2jh.jupyter.org/en/latest/administrator/architecture.html)
- [Amershi et al., 2019](https://doi.org/10.1145/3290605.3300233)
- [Chiticariu et al., 2018](https://aclanthology.org/N18-3010/)
- [Ma et al., 2023](https://aclanthology.org/2023.findings-emnlp.710/)
- [Goo et al., 2018](https://aclanthology.org/N18-2118/)
- [Morante and Blanco, 2012](https://aclanthology.org/S12-1035/)
- [Hardalov et al., 2023](https://aclanthology.org/2023.ranlp-1.54/)
- [Robertson and Zaragoza, 2009](https://doi.org/10.1561/1500000019)
- [Thakur et al., 2021](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/65b9eea6e1cc6bb9f0cd2a47751a186f-Abstract-round2.html)
- [Weinberger et al., 2009](https://doi.org/10.1145/1553374.1553516)
- [Gao et al., 2021](https://doi.org/10.1007/978-3-030-72113-8_10)
- [Cormack et al., 2009](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)
- [Azure AI Search docs](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking)
- [Bruch et al., 2024](https://doi.org/10.1145/3596512)
- [Kubernetes images docs](https://kubernetes.io/docs/concepts/containers/images/)
- [Herlocker et al., 2004](https://doi.org/10.1145/963770.963772)
- [Lai et al., 2023](https://proceedings.mlr.press/v202/lai23b.html)
- [Yin et al., 2023](https://aclanthology.org/2023.acl-long.9/)
- [Efron, 1979](https://doi.org/10.1214/aos/1176344552)
- [Ribeiro et al., 2020](https://aclanthology.org/2020.acl-main.442/)
- [Heo, cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Verma et al., 2015](https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/)
- [OCI specification](https://github.com/opencontainers/image-spec/blob/main/descriptor.md)
- [Harter et al., 2016](https://www.usenix.org/conference/fast16/technical-sessions/presentation/harter)
- [Weng et al., 2022](https://www.usenix.org/conference/nsdi22/presentation/weng)

## Revision v10

- Retained all 32 presentation frames and Vietnamese speaker notes unchanged.
- Removed eight appendix entries no longer cited in slide source lines; retained Borg (Verma et al., 2015), cited in Experiments 3 and 5.
- Reordered the 38 active references by first appearance and consolidated them into seven appendix frames.
