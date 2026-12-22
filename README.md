# Machine Learning for Cybersecurity: Intrusion Detection with XGBoost on the CIC-IDS2017 Dataset
Research notebook by Adjimon Kouatonou, Mercy University.
A reduced XGBoost model with 62 features reaches F1 99.36% and 99.986% accuracy distinguishing benign traffic from Bot traffic in the Friday morning capture of CIC-IDS2017.
Full paper on LinkedIn: https://www.linkedin.com/pulse/machine-learning-cybersecurity-intrusion-detection-adjimon-kouatonou--uhgkc/

🇺🇸 Permanent record (DOI): https://doi.org/10.5281/zenodo.25428061 🇺🇸

## Paper No. 02 record

Author: Adjimon Kouatonou, MBA, Mercy University. ORCID: https://orcid.org/0009-0005-5500-4919

Published result (36,829 held-out flows): accuracy 99.986%, precision 99.49%, recall 99.23%, F1 99.36%, TN 36,436, FP 2, FN 3, TP 388. Neural network baseline as published: F1 39.80%.

Run variation disclosure (December 13, 2026): a later Colab rerun produced a neural network F1 of 43.19% (precision 27.56%, accuracy 97.21%, TN 35,413, FP 1,025, FN 1, TP 390), so neural network and timing values vary by run. The reduced XGBoost result reproduced as published.

Data provenance: the notebook downloads a Hugging Face mirror (c01dsnap/CIC-IDS2017) of the CIC-IDS2017 dataset originally released by the Canadian Institute for Cybersecurity at the University of New Brunswick.

Links: DOI https://doi.org/10.5281/zenodo.25428061 | Colab https://colab.research.google.com/drive/1a9VlUck6mYucYQbB33XxXPOBbxTMxMqy | LinkedIn https://www.linkedin.com/pulse/machine-learning-cybersecurity-intrusion-detection-adjimon-kouatonou--uhgkc/ | Medium https://medium.com/@adjimonkouatonou/machine-learning-for-cybersecurity-intrusion-detection-with-xgboost-on-the-cic-ids2017-dataset-014511af37b2 | ResearchGate https://www.researchgate.net/publication/419057906_Machine_Learning-Based_Cybersecurity_Intrusion_Detection
More links: Research hub https://kadjimonn-cell.github.io/ | Announcement https://www.linkedin.com/feed/update/urn:li:activity:7537962099432415232/ | Newsletter https://www.linkedin.com/pulse/machine-learning-cybersecurity-intrusion-detection-adjimon-kouatonou--tgfff/ | Academia.edu https://www.academia.edu/183971565/Machine_Learning_for_Cybersecurity_Intrusion_Detection_with_XGBoost_on_the_CIC_IDS2017_Dataset | Google Scholar https://scholar.google.com/citations?user=yf0qPNsAAAAJ&hl=en

## Files

- `CISC550_Cybersecurity_Intrusion_Detection.ipynb` - companion notebook (saved outputs; do not rerun if you need the published neural-network baseline, which varies by run)
- `CITATION.cff` - citation metadata
- `LICENSE` - CC BY 4.0

## License

CC-BY-4.0 (Zenodo record). See `LICENSE`.
