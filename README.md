# AdvDCT
# A Novel Adversarial Gray-Box Attack on DCT-based Deepfake Detectors

**Authors:**  
- Francesco Guarnera – University of Catania, Department of Mathematics and Computer Science – [francesco.guarnera@unict.it](mailto:francesco.guarnera@unict.it)  
- Luca Guarnera – University of Catania, Department of Mathematics and Computer Science – [luca.guarnera@unict.it](mailto:luca.guarnera@unict.it)  
- Alessandro Ortis – University of Catania, Department of Mathematics and Computer Science – [alessandro.ortis@unict.it](mailto:alessandro.ortis@unict.it)  
- Sebastiano Battiato – University of Catania, Department of Mathematics and Computer Science – [sebastiano.battiato@unict.it](mailto:sebastiano.battiato@unict.it)  
- Giovanni Puglisi – University of Cagliari, Department of Mathematics and Computer Science – [giovanni.puglisi@unica.it](mailto:giovanni.puglisi@unica.it)  

---

## Abstract
In recent years, frequency-based deepfake detectors, particularly those leveraging Discrete Cosine Transform (DCT) features, have shown remarkable effectiveness. However, they remain vulnerable to adversarial perturbations.  
This project introduces a novel **gray-box adversarial attack** specifically designed to deceive DCT-based deepfake detectors. The proposed approach manipulates AC coefficient statistics of synthetic images, aligning them with real ones while preserving high visual quality.  
Experimental results demonstrate a significant performance drop across different classifiers (SVM, Random Forest, CNN) and attack scenarios, highlighting critical vulnerabilities in DCT-based methods and raising concerns for their deployment in multimedia forensics and cybersecurity.

---

## Citation
If you use this work, please cite our paper:

```bibtex
@article{TODO,
  title     = {A Novel Adversarial Gray-Box Attack on DCT-based Deepfake Detectors},
  author    = {Francesco Guarnera and Luca Guarnera and Alessandro Ortis and Sebastiano Battiato and Giovanni Puglisi},
  journal   = {IEEE Access},
  year      = {2025},
  volume    = {XX},
  pages     = {XX--XX},
  doi       = {10.1109/ACCESS.2024.0429000}
}
