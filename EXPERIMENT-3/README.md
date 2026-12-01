## EXPERIMENT 3: TUMOR SEGMENTATION USING THRESHOLDING AND REGION GROWING
## AIM:
To segment a tumor-like region from a medical image using thresholding and region growing.
## INPUT:
A de-identified teaching medical image such as tumor_sample.png. It may be grayscale or RGB.
## INPUT FILE / PARAMETERS:
File name/model: tumor_sample.png
## THEORY PRINCIPLE:
Thresholding separates pixels by intensity. Region growing begins from a seed pixel and adds neighbouring pixels whose intensity is sufficiently similar. The two methods illustrate different approaches to image segmentation.
## PROCESSING FLOWCHART:
<img width="686" height="182" alt="image" src="https://github.com/user-attachments/assets/0a002d21-148e-43d1-9da8-636106571e37" />

## PROCEDURE:
1. Read the image.
2. Convert to grayscale and normalize.
3. Smooth the image.
4. Apply global thresholding and morphological cleaning.
5. Select a seed point.
6. Perform four-connected region growing.
7. Display both masks and the boundary overlay.
8. Calculate segmented areas.

## OBSERVATION:
1. Input file = tumor_sample.mat
2. Image dimensions = 256 x 256 pixels
3. Threshold value = 0.62
4. Region-growing threshold = 0.62
5. Seed point = (165, 110)

## OUTPUT:
## SIMULATED GRAYSCALE BRAIN IMAGE
<img width="503" height="410" alt="image" src="https://github.com/user-attachments/assets/4021b99c-37a3-4958-a721-51c456f3a0ce" />

## THRESHOLD SEGMENTATION
<img width="519" height="411" alt="image" src="https://github.com/user-attachments/assets/a2e3365b-4a47-4eda-833f-8a36956fa40b" />

## REGION GROWING
<img width="491" height="410" alt="image" src="https://github.com/user-attachments/assets/8f327ff4-0571-4b30-ac90-e33ab44d9955" />

## SEGMENTATION COMPARISON
<img width="520" height="301" alt="image" src="https://github.com/user-attachments/assets/27416205-bf2a-4df7-b8a4-8cfb469f4369" />

## SEGMENTATION OVERLAY
<img width="486" height="410" alt="image" src="https://github.com/user-attachments/assets/01965302-078c-4a0c-b500-a7b11bbf17e1" />

## RESULT
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
