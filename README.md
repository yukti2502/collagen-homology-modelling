
## Overview
This project demonstrates the **homology modelling** of the adhesion domain (Chain A) of **Collagen adhesin (Cna)** using the **SWISS-MODEL** web server.  
Cna is a collagen-binding surface protein that plays a critical role in bacterial adhesion to host tissues, making it an important target for structural studies.

---

## 1. Sequence Acquisition
- **Source:** UniProt (Accession: 2F6A_A — Collagen adhesin, full length).
- **Domain modelled:** Adhesion **A region** (~residues 30–330), for which high-resolution templates are available.
- **Action:** Copy the FASTA sequence from UniProt and save as `target.fasta`.

FASTA Sequence - GSARDISSTNVTDLTVSPSKIEDGGKTTVKMTFDDKNGKIQNGDMIKVAWPTSGTVKIEGYSKTVPLTVKGEQVGQAVITPDGATITFNDKVEKLSDVSGFAEFEVQGRNLTQTNTSDDKVATITSGNKSTNVTVHKSEAGTSSVFYYKTGDMLPEDTTHVRWFLNINNEKSYVSKDITIKDQIQGGQQLDLSTLNINVTGTHSNYYSGQSAITDFEKAFPGSKITVDNTKNTIDVTIPQGYGSYNSFSINYKTKITNEQQKEFVNNSQAWYQEHGKEEVNGKSFNHTVHNINANAGIEGTVK
---

## 2. Template Search (SWISS-MODEL)
- Website: [https://swissmodel.expasy.org/](https://swissmodel.expasy.org/)
- Paste FASTA → “Start Modelling”.
- Likely high-quality templates:
  - **2F6A** — Apo form of adhesion domain, 1.95 Å resolution.  
  - **2F6A** — Complex with collagen peptide, 3.29 Å resolution.
- Template selection criteria:
  - Sequence identity ≥ 30%
  - Coverage ≥ 70%
  - High resolution (≤ 2.5 Å preferred)
  - Same oligomeric state
Based on the above mentioned parameters the first template alignment was selected
<img width="800" height="786" alt="Screenshot (702)" src="https://github.com/user-attachments/assets/f8a81b8d-b83c-442a-a6d4-95746bb5ffe8" />


## 3. Model Building
- SWISS-MODEL outputs one or more models with:
  - **GMQE** (Global Model Quality Estimate, 0–1; higher is better)
  - **QMEANΔ** (Deviation from expected model quality; closer to 0 is better)
- Download the best `.pdb` file.
<img width="500" height="500" alt="Screenshot (701)" src="https://github.com/user-attachments/assets/3673a311-06fe-41be-8ab1-38ae38c87e6e" />

---

## 4. Model Validation
- **MolProbity** — Ramachandran plot, clashscore  
  http://molprobity.biochem.duke.edu/
  <img width="1920" height="617" alt="Screenshot (703)" src="https://github.com/user-attachments/assets/17bdc4fa-b791-49b1-b978-c67e4fe468bf" />
  
- **ProSA-web** — Z-score quality check  
  https://prosa.services.came.sbg.ac.at/prosa.php
  <img width="500" height="500" alt="Screenshot (704)" src="https://github.com/user-attachments/assets/e0c2b298-14ad-4661-a88d-87b5f4ece23a" />
  <img width="500" height="500" alt="Screenshot (705)" src="https://github.com/user-attachments/assets/50b12690-8fe8-45f4-b8b2-6a711f459cb8" />
  <img width="500" height="500" alt="Screenshot (706)" src="https://github.com/user-attachments/assets/e3184945-5c00-4562-a7e2-bc730efeead5" />


- **SAVES v6.0** — ERRAT, VERIFY3D, PROCHECK suite  
  https://saves.mbi.ucla.edu/
  <img width="500" height="500" alt="Screenshot (707)" src="https://github.com/user-attachments/assets/5748ec92-dc08-42dc-8bd0-7dc83fbe3ce4" />


**Recommended quality thresholds:**
- Ramachandran favoured > 90%
- QMEANΔ close to 0 (±2 acceptable)
- ProSA Z-score within typical range for proteins of similar size
  <img width="685" height="695" alt="Screenshot (700)" src="https://github.com/user-attachments/assets/905bd564-f264-42ff-8a68-3d1cebb26c42" />

---

## 5. Optional Refinement
- **GalaxyRefine** — Side-chain and loop optimisation  
  http://galaxy.seoklab.org/cgi-bin/submit.cgi?type=REFINE
  <img width="500" height="493" alt="Screenshot (708)" src="https://github.com/user-attachments/assets/0fec7957-f411-49e3-845d-475ee8f89836" />
  <img width="1063" height="376" alt="Screenshot (709)" src="https://github.com/user-attachments/assets/e563d330-b3e6-4035-a3ea-197749f9c051" />


---

## 6. Visualisation & Structural Analysis (Schrödinger Maestro)
 <img width="1920" height="988" alt="Screenshot (710)" src="https://github.com/user-attachments/assets/80e551e0-c0eb-4236-ac92-febe6f352c9a" />
