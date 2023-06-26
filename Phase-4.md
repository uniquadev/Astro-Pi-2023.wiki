## Data Quality
To ensure data quality, we employed algorithmic filtering, removing 97 dark, 124 cloudy, and 187 sea images out of the 463 taken. Following this, we selected the best image for analysis which was taken over Andhra Pradesh, Karnataka and Maharashtra in South India.

## ROI Coordinates Extimation
For the selected region of interest (ROI), we employed a customised GSD algorithm considering Earth's curvature, resulting in improved accuracy of corner coordinate estimation.
Our estimation is still subject to some degree of error due to the fact that it does not take into account the rotation of the image.

## NDVI Evolution and VCI
We managed to visualise the average NDVI evolution over ROI using historical data from 2019 onwards (obtained with google earth engine) as well as the image selected.
This allowed us to gain valuable insights into the vegetation's condition over a specific time period. Additionally, we calculated the average VCI by utilizing the collected data used for the NDVI evolution representation.
