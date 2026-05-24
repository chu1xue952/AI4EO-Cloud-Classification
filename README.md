# AI4EO Cloud Classification

## Project title

Cloud Coverage Classification from Sentinel-2 Imagery using K-means, Random Forest and CNN

## Project overview

This project applies machine learning methods to classify cloud-covered and cloud-free pixels from Sentinel-2 Level-2A satellite imagery. The project was developed for the GEOL0069 AI for Earth Observation end-of-year assignment.

The workflow uses Sentinel-2 spectral bands, spectral indices and Scene Classification Layer labels to compare three approaches:

- K-means clustering as an unsupervised baseline
- Random Forest as a supervised machine learning classifier
- Convolutional Neural Network as a spatial patch-based deep learning model

The aim is not only to compare classification accuracy, but also to assess model interpretability and approximate environmental cost.

## Research question

Can machine learning methods classify cloud-covered and cloud-free pixels from Sentinel-2 imagery, and does a more complex CNN model provide enough improvement to justify its higher computational and environmental cost?

## Study area and data

The study area is located in London, United Kingdom. A Sentinel-2 Level-2A image from 16 June 2024 was selected because it contains both visible cloud-covered regions and clear land-surface regions.

The data were accessed using Google Earth Engine in Google Colab.

### Input data

- Satellite product: Sentinel-2 Level-2A surface reflectance
- Date: 2024-06-16
- Study area: London, United Kingdom
- Platform: Google Earth Engine and Google Colab

Large raw satellite image files are not stored directly in this repository. The workflow retrieves the required Sentinel-2 image from Google Earth Engine.

## Input features

The model input features include six Sentinel-2 spectral bands and three spectral indices.

### Sentinel-2 bands

- B2: Blue
- B3: Green
- B4: Red
- B8: Near infrared
- B11: Short-wave infrared 1
- B12: Short-wave infrared 2

### Spectral indices

- NDVI
- NDWI
- NDSI

The final feature set is:

```text
B2, B3, B4, B8, B11, B12, NDVI, NDWI, NDSI
```

## Label generation

Cloud and clear-surface reference labels were derived from the Sentinel-2 Scene Classification Layer.

The label rules were:

```text
SCL 8, 9, 10  -> Cloud
SCL 4, 5, 6   -> Clear surface
Other classes -> Excluded
```

Cloud shadow, unclassified pixels, invalid pixels and other unstable classes were excluded from model training.

These labels are treated as SCL-derived reference labels, not independent ground-truth observations.

## Methodology

The project workflow follows these steps:

1. Select a Sentinel-2 Level-2A image over London.
2. Generate an RGB preview image.
3. Extract Sentinel-2 spectral bands and calculate spectral indices.
4. Use the Sentinel-2 Scene Classification Layer to generate cloud and clear-surface labels.
5. Train and evaluate three models:
   - K-means
   - Random Forest
   - CNN
6. Compare models using accuracy, precision, recall and F1-score.
7. Generate cloud classification maps.
8. Estimate approximate environmental cost based on runtime and hardware assumptions.

## Models

### K-means

K-means was used as an unsupervised baseline. The model was trained using spectral and index features without using the class labels. The resulting clusters were then interpreted using SCL-derived labels to identify cloud-dominated clusters.

### Random Forest

Random Forest was used as the main supervised machine learning classifier. It was trained on balanced cloud and clear-surface samples. Feature importance was also calculated to assess which spectral bands or indices contributed most strongly to the classification.

### CNN

The CNN model used 3 × 3 spatial patches around each labelled pixel. This allowed the model to use local spatial context in addition to spectral information. The CNN was trained on balanced clear and cloud samples.

## Results

The final random test split model comparison was:

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Random Forest | 0.9133 | 0.9306 | 0.8933 | 0.9116 |
| K-means | 0.7656 | 0.9959 | 0.5333 | 0.6946 |
| CNN | 0.9311 | 0.9470 | 0.9133 | 0.9299 |

The CNN achieved the highest overall score in this random-split experiment. Random Forest also performed strongly and remained close to the CNN while being simpler and more interpretable. K-means produced a conservative cloud mask with very high precision but low recall, meaning that it mainly detected the most spectrally distinct cloud pixels and missed many cloud-edge or mixed pixels.

The Random Forest feature importance analysis showed that visible bands, especially B2, B3 and B4, were the most important features. This is physically reasonable because clouds are highly reflective in visible wavelengths.

## Environmental cost assessment

A simplified environmental cost assessment was carried out using approximate runtime and hardware power assumptions.

| Model | Runtime (s) | Assumed power (W) | Estimated energy (kWh) | Estimated CO2 (kg CO2e) |
|---|---:|---:|---:|---:|
| K-means | 10 | 50 | 0.000139 | 0.000028 |
| Random Forest | 10 | 50 | 0.000139 | 0.000028 |
| CNN | 25 | 100 | 0.000694 | 0.000139 |

All models had very low estimated energy use because the experiment was small. However, the CNN required more runtime and higher assumed power than K-means and Random Forest. Random Forest achieved performance close to CNN with lower computational complexity, making it a strong trade-off between accuracy, interpretability and environmental cost.

## Key figures

The main figures generated by the project include:

- Sentinel-2 RGB image
- SCL-derived cloud label map
- QC label map showing clear, cloud and excluded pixels
- Random Forest cloud classification map
- K-means cloud classification map
- RGB / Random Forest / K-means comparison figure
- Random Forest feature importance plot
- CNN accuracy and loss curves
- Final model performance comparison
- Environmental cost comparison figures
- AI4EO workflow diagram

## Repository structure

```text
AI4EO-Cloud-Classification/
│
├── notebooks/
│   ├── 01_project_setup_and_data_check.ipynb
│   └── 02_get_sentinel2_cloud_image.ipynb
│
├── figures/
│   ├── selected_sentinel2_rgb_2024_06_16.png
│   ├── qc_label_map_clear_cloud_excluded_2024_06_16.png
│   ├── rf_cloud_classification_map_2024_06_16.png
│   ├── kmeans_cloud_classification_map_2024_06_16.png
│   ├── final_model_metrics_comparison.png
│   ├── environmental_energy_comparison.png
│   ├── environmental_co2_comparison.png
│   └── workflow_diagram_ai4eo_cloud_classification.png
│
├── outputs/
│   ├── training_samples_scl_cloud_2024_06_16.csv
│   ├── rf_feature_importance.csv
│   ├── final_model_comparison_metrics_random_split.csv
│   └── environmental_cost_assessment.csv
│
├── models/
│   ├── random_forest_cloud_classifier.pkl
│   └── cnn_cloud_classifier.keras
│
├── README.md
└── .gitignore

## How to run the project

1. Open the notebook in Google Colab:

```text
notebooks/02_get_sentinel2_cloud_image.ipynb
```

2. Mount Google Drive.

3. Authenticate Google Earth Engine.

4. Initialize Earth Engine using the selected project ID.

5. Run the notebook cells in order.

6. The notebook will generate:

```text
figures/
outputs/
models/
```

The project uses Google Earth Engine to retrieve Sentinel-2 imagery, so raw satellite data are not stored directly in the repository.

## Limitations

This project has several limitations:

- The labels are derived from Sentinel-2 SCL rather than independent manual ground truth.
- Only one Sentinel-2 scene and one study area were used.
- Random train-test splitting may overestimate generalisation because nearby pixels can be spatially correlated.
- Cloud shadows and uncertain pixels were excluded rather than classified as a separate class.
- The CNN used 3 × 3 spatial patches, while Random Forest and K-means used pixel-level tabular features, so the model comparison should be interpreted carefully.
- K-means cluster-to-class mapping was performed after clustering using SCL-derived labels.

## Conclusion

This project shows that cloud-covered and cloud-free pixels can be classified effectively from Sentinel-2 imagery using machine learning. CNN achieved the highest random-split performance, but Random Forest provided a strong and more interpretable alternative with lower estimated computational cost. K-means was useful as an unsupervised baseline but had lower recall, showing that supervised learning was more suitable for this cloud classification task.
