# Quality control for 3D printing in space
Quality Data Analysis, Politecnico di Milano, team of 4, 2025-2026.

**Problem.** How to guarantee the quality of parts manufactured on the Moon, where human inspection is very limited (Artemis programme context).

**Approach.** Image processing on layer pictures, then statistical process control: first I-MR charts on global indicators, then a PCA-based method after the first one missed defects.

**Result.** The PCA method classified 22 of 23 test images correctly.

The image dataset is not included, so the notebook cannot be run as it is.
Requirements: numpy, pandas, matplotlib, opencv-python, scikit-image, scikit-learn, Pillow, qdatoolkit.
