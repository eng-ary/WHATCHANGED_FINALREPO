# DATA CARD

## What Changed? Dataset, Version 1

**Course:** CpE 433 Computer Vision, Fall 2026/2027  
**Institution:** Kuwait University, College of Engineering and Petroleum  
**Team:** Aryam Al Fadhli and Farah Alshammari  
**Repository:** https://github.com/eng-ary/WHATCHANGED_FINALREPO  
**Dataset folders:** `final_dataset_v1` and `final_dataset_aligned_v1`  
**Documentation date:** December 2026

## 1. Summary

What Changed? is a real image pair dataset for visual scene change detection. Each sample contains two photographs of the same scene captured at different times. The task is to identify pixels belonging to unchanged background, objects added in the later photograph, and objects removed since the earlier photograph.

The working manifest contains 60 image pairs. Pair `A40` failed the alignment quality check and was excluded from the current model experiment, leaving 59 pairs: 25 Added, 29 Removed, and 5 No Change.

**Pair counts:**

* Added: 25 original pairs, 25 pairs used.
* Removed: 30 original pairs, 29 pairs used.
* No Change: 5 original pairs, 5 pairs used.
* Total: 60 original pairs, 59 pairs used.

These are pair counts, not pixel counts or object instance counts.

## 2. Motivation and Task

The dataset supports pixel level scene change detection from a before image and an after image. The model receives the two images as input and predicts a mask with three classes:

* **Background:** region treated as unchanged.
* **Added:** object or region visible in the after image.
* **Removed:** object or region visible in the before image.

The intended users are computer vision students and researchers studying image alignment and scene change detection. The current project focuses on added and removed regions. It does not claim to reliably identify object movement or arbitrary scene rearrangement.

## 3. Sources and Licenses

The 60 image pairs were collected by the project team as real photographs. No public image dataset is included in the reported 59 pair experiment.

Because the images were collected by the team, a third party dataset license does not apply. The team must retain control of the original photographs and obtain permission before redistributing images that include people, private property, or other identifiable content.

The available project record does not provide a complete per image record of photographer, camera model, capture date, capture location, or permission status. These details must be added from the collection log if available. They are not guessed in this card.

## 4. Collection Process

The team photographed scenes at different times to create before and after image pairs. Each pair was selected to represent an added object, a removed object, or a scene with no meaningful change.

The available project record does not provide a complete log of camera model, location, date, time, weather, or viewpoint for every pair. Therefore, the dataset should not be described as geographically representative or as covering a measured range of environmental conditions.

## 5. Composition and Statistics

The current working dataset contains 59 usable pairs after the alignment quality review. The pair labels are imbalanced: Removed is the largest category, while No Change is the smallest.

The training pipeline resizes images to 256 by 256 pixels. Masks use nearest neighbour interpolation so that class IDs are preserved. Exact source image resolution ranges and pixel level class totals have not been established in the documented dataset summary and are not reported here.

**Documented dataset properties:**

* Original image pairs: 60.
* Excluded pair: `A40`.
* Pairs used in the experiment: 59.
* Training pairs: 41.
* Validation pairs: 9.
* Test pairs: 9.
* Model input size: 256 by 256 pixels.
* Pixel classes: Background, Added, Removed.

## 6. Labeling

The annotation convention is:

* Added regions are identified from the after image.
* Removed regions are identified from the before image.
* Lighting changes, shadows, reflections, people, and very small regions are excluded by the written labeling policy.
* Masks are represented in the common before image coordinate frame after alignment.

The project used reviewed masks prepared before the remaining model training stages. The exact annotation application, individual labeler assignment, independent double labeling percentage, and numerical inter annotator agreement were not recorded in the available project summary. No agreement score is claimed.

## 7. Preprocessing and Cleaning

The after image is aligned to the before image using SIFT feature matching and a homography estimated with RANSAC. The corresponding mask is prepared in the same reference coordinate frame. Pair `A40` was removed from the current experiment after it failed the alignment quality check.

Images are resized to 256 by 256 pixels. Nearest neighbour interpolation is used for masks to avoid creating invalid class IDs. The original dataset and aligned dataset are stored separately.

The available record does not provide verified counts for corrupt files, duplicate removal, or other cleaning exclusions. No such counts are claimed.

## 8. Splits and Leakage Control

The 59 pairs were divided at pair level into 41 training pairs, 9 validation pairs, and 9 test pairs. The split is not verified as location disjoint. Physical location independence and near duplicate separation have not been established, so the current split should not be described as location independent.

The experiment code evaluated the test loader during the three seed and ablation comparisons. Consequently, the reported test results are not an untouched final benchmark. A new independent test set should be collected and frozen before making a final generalization claim.

The frozen test set is recorded in `frozen_test_set.csv` and contains 9 test pairs. Its SHA-256 digest is:

```text
File: frozen_test_set.csv
Test pairs: 9
SHA-256: c90b89cf34ddb8801b04e5f54ecc5c35c59af038d3406ddb6b077c0ec1b8e430
```

This digest identifies the current 9-pair frozen test-set file. Do not use the older digest associated with the previous 32-pair test split. The test loader was used during the three seed and ablation comparisons, so freezing and hashing the file does not make the reported scores an untouched final benchmark.

## 9. Known Gaps and Biases

* The dataset is small, with 59 pairs in the current experiment.
* The pair labels are imbalanced, particularly the small No Change category.
* The test split contains no No Change pair in the documented split.
* Location independence has not been verified.
* The collection conditions are not fully documented.
* The current experiment has used the test loader during model comparisons.
* The annotation policy excludes small regions and several types of visual variation. This can reduce coverage of subtle changes.
* Performance on night scenes, weather changes, other camera devices, and unfamiliar locations is unknown.

## 10. Privacy, Consent, and Ethics

The photographs are real world images. Before public release, the team should inspect them for identifiable faces, license plates, private interiors, and other sensitive information. Blur or remove identifiable details where appropriate, and do not publish images without the required permission. The available project record does not establish a complete consent or anonymization audit.

## 11. Intended Use and Limits

The dataset is suitable for academic experimentation on pixel level added and removed scene changes in the types of scenes represented by the collected photographs.

It is not validated for safety critical use, surveillance decisions, legal evidence, or general purpose change detection across arbitrary cameras and locations. Model predictions should be reviewed by a person. Object movement and complex scene rearrangement are outside the demonstrated scope.

## 12. Access and Versioning

The project dataset is stored in Google Drive under:

```text
/content/drive/MyDrive/What_Changed/
    final_dataset_v1/
        final_manifest.csv
    final_dataset_aligned_v1/
    model_results_v1/
```

The aligned dataset contains one folder per pair. The expected files in each pair folder are:

```text
before.jpg
after_aligned.jpg
mask.png
```

The model data loader reads the aligned images and mask from each pair folder. The dataset described here is version `final_dataset_v1` with its aligned counterpart `final_dataset_aligned_v1`, after excluding pair `A40` from the current experiment.

**Maintenance note:** Update this card whenever the dataset, labels, split, exclusions, or privacy review changes. Keep all counts and the frozen test set record consistent with the final repository and report. If `frozen_test_set.csv` changes in any way, recompute its SHA-256 digest and update every copy of the digest.
