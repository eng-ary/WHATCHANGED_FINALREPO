# What Changed?

**Visual Scene Change Detection in Before and After Photographs**

**Course:** CpE 433 Computer Vision, Fall 2026/2027  
**Institution:** Kuwait University, College of Engineering and Petroleum  
**Team:** Aryam Al Fadhli and Farah Alshammari  
**Instructor:** Dr. Ahmed Nasrallah  
**GitHub repository:** https://github.com/eng-ary/WHATCHANGED_FINALREPO

## 1. Project Overview

What Changed? compares two photographs of the same scene captured at different times. It aims to localize meaningful regions that have appeared or disappeared.

The system predicts a pixel level mask with three classes:

* **Background:** unchanged region.
* **Added:** object or region visible in the after image.
* **Removed:** object or region visible in the before image.

The project focuses on added and removed objects. Reliable detection of object movement and arbitrary scene rearrangement is outside the demonstrated scope.

## 2. Dataset

The team prepared 60 real image pairs. Pair `A40` failed the alignment quality check and was excluded from the current model experiment. The experiment therefore uses 59 pairs.

* Added: 25 original pairs, 25 pairs used.
* Removed: 30 original pairs, 29 pairs used.
* No Change: 5 original pairs, 5 pairs used.
* Total: 60 original pairs, 59 pairs used.

The pair level split contains 41 training pairs, 9 validation pairs, and 9 test pairs. The split is not verified as location disjoint.

The frozen test set is recorded in `frozen_test_set.csv` and contains 9 test pairs. Its SHA-256 digest is recorded below. The test loader was used during the three seed and ablation comparisons, so the current test scores must not be presented as an untouched final benchmark. See `DATA_CARD.md` for dataset details and limitations.

## 3. Method

The implemented workflow is:

1. Load the before image, after image, and reviewed mask.
2. Align the after image to the before image using SIFT feature matching and RANSAC homography estimation.
3. Prepare the mask in the common before image coordinate frame.
4. Exclude pairs that fail the alignment quality check.
5. Resize images to 256 by 256 pixels. Use nearest neighbour interpolation for masks.
6. Extract features from both images using a shared weight, ImageNet pretrained ResNet 34 encoder.
7. Compute absolute feature differences at multiple scales and decode them into Background, Added, and Removed pixel predictions.
8. Evaluate with per class metrics and a confusion matrix.

The executed training code uses class weighted cross entropy loss. Do not describe Dice loss or ChangeSim training as completed components of this experiment.

## 4. Main Experimental Results

The baseline comparison reports Added and Removed mean Intersection over Union:

* Siamese ResNet 34: 0.359977.
* Frozen DINOv2 with linear probe: 0.065829.
* Traditional Otsu: 0.059113.

The best result among the three seed runs was seed 22:

* Seed 11: Added IoU 0.0000, Removed IoU 0.1967, Change mIoU 0.0984.
* Seed 22: Added IoU 0.2343, Removed IoU 0.3252, Change mIoU 0.2797.
* Seed 33: Added IoU 0.1928, Removed IoU 0.2015, Change mIoU 0.1972.

The encoder comparison reported Change mIoU of 0.083625 with a frozen encoder and 0.279748 with fine tuning. The augmentation comparison reported 0.197188 with augmentation and 0.178642 without augmentation.

These figures describe the current experiment. They are not an independent estimate of final real world generalization because the test loader was used during seed and ablation comparisons.

## 5. Repository Contents

The project repository is:

https://github.com/eng-ary/WHATCHANGED_FINALREPO

The remaining stages notebook is named:

```text
What_Changed_REMAINING_STAGES.ipynb
```

The dataset and model output folders are stored separately in Google Drive and are not assumed to be included in this GitHub repository.

Recommended repository organization:

```text
WHATCHANGED_FINALREPO/
    README.md
    DATA_CARD.md
    MODEL_CARD.md
    notebooks/
    results/
    frozen_test_set.csv
    test_set_files.txt
```

Only include folders and files that are actually committed. Do not create empty placeholder folders merely to match this example.

## 6. Data and Model Locations

The Colab notebook expects the project folder in Google Drive:

```text
/content/drive/MyDrive/What_Changed/
    final_dataset_v1/
        final_manifest.csv
    final_dataset_aligned_v1/
    model_results_v1/
```

The aligned dataset contains one folder per pair. Each pair folder is expected to contain:

```text
before.jpg
after_aligned.jpg
mask.png
```

The trained checkpoint and experiment outputs are saved under:

```text
/content/drive/MyDrive/What_Changed/model_results_v1/
```

The main checkpoint filename is:

```text
best_siamese_resnet34.pth
```

The output folder may also contain training history, a confusion matrix, per pair metrics, seed summaries, ablation comparisons, and error review files. Check the actual folder contents before claiming that a particular result file is present.

## 7. Running the Notebook

The current experiment was developed in Google Colab with Google Drive storage.

1. Open `What_Changed_REMAINING_STAGES.ipynb` in Google Colab.
2. Connect the Google account that has access to the project Drive folder.
3. Run the Drive mounting cell and confirm that the project folders are found.
4. Install the packages listed in the notebook setup cell.
5. Run the notebook sections in order only when you intend to reproduce the experiment.

**Important:** running the training section starts model training and may overwrite files with the same output names. Back up the existing checkpoint and results folder before rerunning it. To inspect saved results only, read the CSV files in `model_results_v1` without running the training section.

## 8. Reproducibility Notes

The recorded training environment used PyTorch and torchvision with ImageNet pretrained ResNet 34 weights. The recorded run executed on a CPU. The notebook sets a random seed and saves the best checkpoint according to validation loss.

The current experiment uses 25 training epochs with early stopping patience of 6. The actual run may stop earlier when validation loss does not improve.

A complete reproduction requires the notebook, the exact dataset version, the aligned images and masks, the model checkpoint, and the result files. Keep these artifacts together and record package versions and the frozen test set file list in the repository.

### Frozen test set integrity

The frozen test set contains 9 pairs. The SHA-256 digest below is for the file `frozen_test_set.csv` (not the older 32-pair test manifest):

```text
File: frozen_test_set.csv
Test pairs: 9
SHA-256: c90b89cf34ddb8801b04e5f54ecc5c35c59af038d3406ddb6b077c0ec1b8e430
```

Do not substitute a digest from an earlier dataset or split version.

## 9. Limitations and Future Work

* Collect more image pairs, especially for the underrepresented No Change class.
* Record camera, location, date, and capture condition metadata.
* Verify that near duplicate scenes and physical locations do not cross dataset splits.
* Preserve the frozen 9-pair test set and its recorded SHA-256 digest.
* For a future independent benchmark, create a new held-out test set that has not been used during model or ablation comparisons.
* Expand evaluation across lighting, weather, camera, and viewpoint conditions.
* Review false positives and confusion between Added and Removed regions.
* Complete and document any additional experiments before claiming them as results.

## 10. Documentation

* `DATA_CARD.md` describes the dataset, annotation policy, splits, known gaps, privacy considerations, and intended use.
* `MODEL_CARD.md` should describe the final trained model, metrics, failure modes, risks, limitations, and inference procedure once the final model evaluation is frozen.

Keep the README, data card, model card, final report, and committed result files consistent. If a result or artifact is not present in the repository, do not describe it as available.
