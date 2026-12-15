# Age and Gender Detection using CNN

An academic computer vision project developed during the first semester of my M.Sc. in Data Science. The project explores facial age-group and gender classification using Convolutional Neural Networks (CNNs).

This was a team project by **Mitul Patel** and **Ronak Valand**.

## Project overview

The system processes facial images and predicts:

- **Age group:** one of seven predefined age categories.
- **Gender label:** one of two dataset labels, male or female.

The project report describes CNN-based model pipelines for both tasks.

## Dataset

The academic report records the use of:

- **UTKFace:** a facial image dataset with age and gender annotations.
- **FacialAge:** a dataset reported in the project document as containing 9,778 RGB facial images.

The report describes the UTKFace dataset as containing more than 23,000 annotated face images. Dataset versions and exact training subsets should be checked against the code before attempting to reproduce the experiments.

## Data preprocessing

The report documents the following preprocessing steps:

- Convert facial images to grayscale.
- Resize images to **100 × 100** pixels.
- Map age labels into seven categories:
  - `1–2`
  - `3–9`
  - `10–20`
  - `21–27`
  - `28–45`
  - `46–65`
  - `66–116`
- Encode gender labels as a binary classification target (`male` / `female`).

## Model approach

### Age-group classification

The report describes a CNN with convolutional and pooling layers, followed by fully connected classification layers. The output layer contains seven units, one for each age group.

- Loss function: categorical cross-entropy
- Optimizer: Adam
- Training duration stated in the report: 20 epochs

### Gender classification

The report describes a CNN for binary classification using convolutional, dropout, max-pooling, and fully connected layers.

- Loss function: binary cross-entropy
- Optimizer: Adam
- Training duration stated in the report: 30 epochs

## Technologies

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Results and evaluation

The original project report includes a normalized confusion matrix for age-group classification and training/test loss and accuracy curves for both tasks. The figures below are reproduced from that report; they are not newly generated benchmark results.

### Age-group confusion matrix

![Normalized confusion matrix for age-group classification](screenshots/age_confusion_matrix.png)

### Age model training curves

![Age model training and test loss and accuracy](screenshots/age_training_curves.jpg)

### Gender model training curves

![Gender model training and test loss and accuracy](screenshots/gender_training_curves.jpg)

**Metric note:** The report's conclusion states overall accuracy figures, but those headline values do not align clearly with the final test-accuracy points shown in the plots. I have therefore not repeated a single accuracy percentage here. The exact scores should be verified against the original evaluation code or training logs before being quoted.

## Limitations and responsible use

- **Computational requirements:** Running and especially training the CNN models can be computationally demanding and may require substantial processing resources. Actual runtime depends on the available hardware and configuration.
- **Sensitivity to image quality:** The model loses accuracy on bokeh-effect images, portrait-style images, and blurred images. Clear, well-focused facial images are more suitable inputs for this implementation.
- Performance can also vary with lighting, pose, occlusion, and the representation of age groups in the training data.
- The age labels are broad categories, not exact age estimates.
- The gender output is limited to the two labels used by the dataset; it does not represent a person's gender identity.
- This project is an academic experiment and should not be used for identity verification, employment, access control, surveillance, or other consequential decisions.

## Project context

This project helped me gain practical experience with image preprocessing, CNN model development, model training, and evaluation for image-classification tasks.
