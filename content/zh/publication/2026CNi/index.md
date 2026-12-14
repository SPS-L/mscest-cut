+++
title = "Automated Diaphragmatic Thickness Segmentation in Simulated Neonates Ultrasound Videos"
date = "2026-06-01"
authors = ["Rui Ni", "Christos P. Loizou", "Chaoran Liu", "Baiyan Chen", "Kosmas Sarafides", "Efthyvoulos Kyriacou"]
tags = ["diaphragm thickness", "neonatal ultrasound", "preterm infants", "diaphragm thickening fraction", "diaphragmatic excursion", "Field II simulation", "respiratory monitoring"]
publication_types = [2]
publication = "Proceedings - IEEE Symposium on Computer-Based Medical Systems"
publication_short = ""
abstract = ""
summary = ""
featured = false
doi = "10.1109/cbms69103.2026.00231"
math = true
highlight = true
[image]
image = ""
caption = ""
+++

Dynamic assessment of diaphragmatic function is essential for monitoring respiratory status in preterm infants. Ultrasound enables bedside, real-time, non-invasive measurement of indices such as diaphragmatic thickness (DT), diaphragmatic thickening fraction (DTF), and diaphragmatic excursion (DE). This study presents an automated system for simulated neonatal diaphragm ultrasound analysis and DT quantification. Using a Field II-based simulation framework, 20 B-mode ultrasound videos were generated (10 normal and 10 abnormal). Motion parameters including baseline DT, thickness modulation, breathing frequency, displacement amplitude, and cycle-wise gain were controlled to simulate physiological variation. Frame-wise diaphragm segmentation was performed using LightM-UNet to produce binary masks for automated DT measurement. Manual measurements were compared with automated measurements. Results showed strong agreement between manual and automated assessments, with high Spearman correlations$(\rho=0.95-0.99, p< 0.001)$, low relative error, and small standard error across both normal and abnormal cases. A significant reduction in DTF was observed in abnormal cases (37.1% in normal vs. 17.6% in abnormal;$p=0.021, A U C=0.81)$, demonstrating the system's potential to detect clinically relevant differences.
