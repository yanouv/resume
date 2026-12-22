---
title: 'Monitoring Economies From Space : A New Light On Regional Economic Activity'
math: true
# Authors
# If you created a profile for a user (e.g. the default `me` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - me


# Author notes (optional)


date: '2026-12-22T00:00:00Z'

# Schedule page publish date (NOT publication's date).
publishDate: '2026-12-22T00:00:00Z'

abstract: Nighttime satellite imagery offers a promising alternative for monitoring economic activity. This work investigates whether CNNs can exploit patterns from nighttime lights to predict regional GDP in Spain. Through the preprocessing phase, we construct multi-temporal satellite images as inputs to for the predictive models. We develop and compare several CNN architectures, including a transfer-learning approach. Their performance is evaluated through a chronological train-test split. By moving beyond conventional aggregate radiance indicators, this study explores the potential of deep learning to capture spatial economic heterogeneity and improve the estimation of local activity.

# Summary. An optional shortened abstract.
summary: Estimation of different models to study and forecast daily stock returns volatility of a Big Tech company.
tags:
  - Python
  - Computer Vision

# Display this page in the Featured widget?
featured: true

# Standard identifiers for auto-linking
hugoblox:
  ids:
    doi: 10.5555/123456

# Custom links
links:
  - type: pdf
    url: conference-paper.pdf
  - type: code
    url: https://github.com/yanouv/oracle
  - type: dataset
    url: https://github.com/yanouv/oracle/data

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: 'Image credit: [**Uncharted Territories**](https://substackcdn.com/image/fetch/$s_!wG_3!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8cc00426-b870-4c8a-9d45-b6ccc053f736_1247x1080.gif)'
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/projects/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects:
  - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---
## Abstract

Nighttime satellite imagery offers a promising alternative for monitoring economic activity. This work investigates whether CNNs can exploit patterns from nighttime lights to predict regional GDP in Spain. Through the preprocessing phase, we construct multi-temporal satellite images as inputs to for the predictive models. We develop and compare several CNN architectures, including a transfer-learning approach. Their performance is evaluated through a chronological train-test split. By moving beyond conventional aggregate radiance indicators, this study explores the potential of deep learning to capture spatial economic heterogeneity and improve the estimation of local activity.

## Introduction

Accurate measurements of the economic characteristics of populations have a decisive influence on both research and public policy. These measurements guide the decisions made by governments regarding how to allocate limited resources and form the foundation of global efforts to understand and track progress toward improving people’s living conditions. It has been known since the pioneering work of Elvidge (Elvidge et al., 1997)  that nighttime lighting, as measured by satellite imagery (also known as “night lights”), is a rough, albeit imprecise, indicator of economic activity and that it can be used to estimate gross domestic product (GDP) using only traditional remote sensing methods. Compared with GDP figures compiled by national statistical institutes which require large-scale, costly surveys and generally take several months to produce, GDP estimates derived from nighttime lights offer an attractive alternative for both government agencies and financial institutions. Nighttime lights have the advantage of being free, in the public domain, consistent on a global scale, and ubiquitous across time and space, and they are published regularly (up to daily, depending the satellite program). Nighttime lighting datasets may become available within months of the reference period and can be used to forecast GDP within a matter of days, or even hours, after the data are released. However, even in recent years, the literature has largely relied on linear indicators of nighttime lights to establish the relationship between economic activity and remote sensing. Evidence of this philosophy can be found even among international institutions such as the IMF (Maduako et al., 2026) or the World Bank, which hosts specifically a large GDP from Night Lights dataset (NOAA, 2010). These models do not take full advantage of the wealth of data, as they reduce a country’s or region’s satellite images to a single statistic, being most of the time the sum of light (pixel radiance) or a transformation of that value. Although this approach is sound, it prevents us from drawing insights from the spatial context that may correlate with income. For example, one might imagine a country with pockets of intense light, generated by concentrated urban centers, could have a different income level than a country with a similar sum of light spread uniformly, potentially indicating less spatial inequality. Given that the relationship between nighttime lighting and economic activity is nonlinear and depends on geographic factors, it makes sense to adopt a nonlinear model capable of accounting for this heterogeneity. To consider the correlation of multiple factors simultaneously, we construct and compare several multilayer convolutional neural network (CNN) architectures to take in directly satellite images of light at night and output accurate predictions of GDP. This work draws most of its inspiration from Goldman’s paper (Goldman, 2021) which aimed to predict GDP and survey data using the same methods at a country level. Here, we are building on this previous work by using more complex models and operates at the regional level to better explore spatial inequalities impact on GDP. Key general economic indicators such as the GDP are rarely computed regularly at a subnational scale because official county-level GDP values are often heterogeneous and costly as statistical institutions at the county level commonly suffer from the lack of specialized persons and the inaccessibility to essential materials. Data quality is also a strong concern when using deep learning approaches how these methods are extremely reliable on the labels they are provided. This results in  a relatively small literature combining model-based regional economic forecasting and hybrid econometric-visual deep learning approach as potential areas satisfying these conditions are scarce. Notable example mainly concern China provinces (Tuo et al., 2016) or US counties (Price et al., 2022) where successful attempts have been made. 
For these reasons, our scope of work is limited to Spanish regions as an independant national public specialized statistical institution provides quarterly GDP estimates dating back to the 2000s. Because this source operates at a national level and makes numerical revisions if necessary, we don’t have to worry about methodological changes in the data calculations. Hence, this work aims at predicting Spanish autonomous regions GDP with different CNN architectures by using solely satellite nighttime pictures as inputs. Due to data availability, we only retained the GDP.

[![Click to enlarge](pandemic_comparison.png)](pandemic_comparison.png)
<div style="text-align: center;">Figure 1 : Castilla-La Mancha just before the 2020 pandemic lockdown (left) versus in the middle of it (right)$^{1} $</div>

> [!NOTE]
>$^{1} $Several studies have examined the impact of lockdowns on light pollution. In Spain, Granada recorded a 20% decrease in light emissions [Bustamante-Calabria et al., 2021].

## 1. Datasets

### 1.1 Satellite Images

Satellite images of lights at night collected from the Visible Infrared Imaging Radiometer Suite (VIIRS) programm. Supported by NASA in partnership with the National Oceanic and Atmospheric Administration (NOAA), the instrument is hosted on the Suomi National Polar-orbiting Partnership (SNPP) which supports a Day-Night Band (DNB) sensor that provides global daily measurements of nocturnal visible and near-infrared (NIR) light that are suitable for Earth system science and applications. The specific series used in this work is the VNP46A2 (Román et al., 2018), short name for daily moonlight- and atmosphere-corrected Nighttime Lights (NTL) product called VIIRS/NPP Gap-Filled Lunar BRDF-Adjusted Nighttime Lights Daily L3 Global 500m Linear Lat Lon Grid. This series performs multiple preprocessing tasks on the raw data, correcting for differences in how surfaces reflect light, for the influence of moonlight and filling missing daily observations through further processing.
These data are accessible via the Google Earth Engine (GEE) API (Gorelick, 2017) free of charge following the creation of a project on Google Cloud Platform (GCP). Using GEE, one can pull NASA nighttime light images, as well as Global Administrative Unit Layers (GAUL) boundaries for each country in the form of shapefiles. With these boundaries, the satellite images can be cropped to a defined geographical area, the remaining pixels necessary to fill the frame are coloured pure white. We isolate Spanish autonomous regions using the sub-national level 1 administrative boundaries from the GAUL 2025 series. We retrieve observations dating back to January 1, 2012, their earliest availability. From the API, we apply quality filters to select only images with high-quality, persistent nighttime lights, confident clear skies, without cirrus or shadows. This procedure can considerably reduce the number of corresponding daily images depending on the month. Moreover, it is for our application, not necessary to look at every individual observations and may induce representativity issues if we pick only one per periods. Hence, we group images by month and compute the mean pixel-by-pixel value to reconstruct a final « monthly observation » (Figure ). Finally, we obtain for each month 17 GeoTIFF files, each of size 622×1313 where a pixel represents 500m2, the lowest resolution available.
The choice of the VIIRS products can be questionned. A strong majority of studies in applied economics use instead the Defense Meteorological Program Operational Line-Scan System (DMSP-OLS) satellite program that has been maintained by the NOAA. A comprehensive overview of the debate about which series to use is longer discussed by Gibson (Gibson et al., 2019). The main reason for the dominance of the DMSP-OLS in economics is the temporal coverage. The DMSP programm was launched in 1992 and was only discontinued in 2012 offering a constant 20 years of imagery. However, the DMSP was never meant to be exploited for precise scientific estimations, but to detect clouds to assist with short-term weather forecasts for the Air Force. Several recurring flaws affect the data, including blurring, coarse resolution, no calibration, low dynamic range, top-coding, and unrecorded variations in sensor amplification that impairs comparability over time and space. In contrast, the VIIRS Day-Night Band (DNB) was designed to help researchers consistently measure the radiance of light coming from earth, in a wide range of lighting conditions (covering almost seven orders of magnitude while DMSP covers less than two), with high spatial accuracy and temporally comparable data. This makes the VIIRS particularly relevant for our forecasting exercise. Not only that, but supplementary caveats to the temporal coverage arguments include the fact that the Suomi NPP is not expected to be discontinued in the near future, meaning the VIIRS coverage will catch up in length of activity and the statistical measurements of economic activity are getting better through time so working on pre-2000s data to generalize for contemporary situations presents clear limitations as such data may be outdated. Finally, differences in quality and spatial resolution (closer to 900m2/pixel for DMSP) limited coherent combinations of both suites for a longer coverage. For these reasons, we chose to work exclusively with VIIRS imagery.

### 1.2 Regional GDP Data

Quarterly regional GDP for Spanish regions is provided by the Independent Authority for Fiscal Responsibility  (Autoridad Independiente de Responsabilidad Fiscal, AIReF), a Spanish public institution with its own legal personality and full public and private capacity. It carries out its functions autonomously and independently of the General Government and acts objectively, transparently and impartially. AIReF produces the GDP figures through its own dynamic factor model called METCAP (Cuevas et al., 2015).
Thus, the GDP numbers are in fact « estimates ». It could be argued that training a neural network on these figures would prevent the algorithm not learning the true relationships between nighttime lights and economic activity, but instead the estimation technique and its inherent flaws/biases. We argue that structural consistency is ensured since the quarterly regional GDP figures are consistent with their annual Regional Accounts counterparts. In this way, we can use the quarterly regional estimates to derive structural measures at the regional level. To conclude on this methodological discussion, AIReF commits to correct imprecise estimates, even several quarters after their initial publication. We retrieved the full available panel dataset, covering all regions from 2000Q1 to 2026Q2, 2026Q3 figures were available at the time of writing, but some metrics had not yet been included so we dismissed it.

## 2. Methods

### 2.1 Preprocessing

All regions pictures are delimited following their boundaries shape and retains a consistent placement (centered) in the image throughout time. This results in each region having a consistent aspect ratio (width/height of a picture) throughout time but not between autonomous communities where the ratio can widly vary from more than 2 to less than 1. Same thing for the size, as we took the minimum available pixel/sqm2 resolution, thhe size of a region impacts the size of its corresponding picture. CNN requires all inputs to be of the same shape so some resizing is required. Hence, we define our targeted aspect ratio to respect the median ratio of ~1.35 and a relatively small size for efficicency reasons. We set for 184×250. Contrary to most CNN studies, we neither apply random transformations nor we change the aspect ratio to obtain a square-shaped image in the preprocessing step. It’s because the regional spatial structure carries economic information : bright urban centers can indicate economic concentration, cropping the image could remove geographical information while changing the proportions would alter how different is perceived a well-distributed urbanization compared to a major metropolitan centre. Hence, we only went with the mentioned transformations.The image preprocessing shall induce as little spatial distortion as possible while not crushing the smaller pictures to an unreadable chunk of pixels. We opt for a specific strategy by defining :
$s = min(\frac{W_{target}}{W_{original}}, \frac{H_{target}}{H_{original}})$
where W_i corresponds to width and H_i corresponds to height of an image. We then resize the image to :
$(W_{resize}, H_{resize}) = (s*W_{original}, s*H_{original})$
Normalization is applied to increase contrast and retain brightness consistency across the dataset. Finally, we pad the way with zeros to reach the targeted size for the other dimension and obtain a final one-channel picture (Figure 2). To increase variance in GDP growth rates and support the model accuracy, the numerical data are also being normalized.

[![Click to enlarge](Transformed_NTL_2012_01_Comunitat_Valenciana.png)](Transformed_NTL_2012_01_Comunitat_Valenciana.png)
<div style="text-align: center;">Figure 2 : Preprocessing pipeline applied to the image of the (coastal) Valencian Community from January 2012$^{2}$</div>

> [!NOTE]
>$^{2} $Normalization does not reduce the information related to nighttime lights; the dimming is merely a visualization effect, since all images are displayed using the same scale of pixel values. We maintain this presentation to demonstrate the desired effect.

Because of the small number of GDP labels, we ought to use as much data as possible to train our model. We also have an issue of representativity at hand as we have for now monthly images and quarterly observations. Assigning one month of the preceding quarter to forecast the next one could cause a problem of representativity where a sharp change in one or two months in NTL could be linked to a corresponding volatility change in GDP. Similarly, assigning each months independantly would not make little economic sense as well as triggering the same problem mentioned above where the same GDP labels would be associated with potentially 2 very different stories. To avoid the matter, we apply instead multi-temporal stacking (Figure 3), allowing us to exploit the three months of the preceeding quarter as three channels that will be used as inputs by our CNNs (compared to the usual RGB representation). This sampling technique has already been used effectively in land-cover classification to represent bi-monthly or seasonal periods (respectively Lee et al., 2020 and La Rosa et al., 2019) and is generally common when treating video inputs where each channel corresponds to a frame (Kim et al., 2022). Technically, this implies our models could be used for nowcasting applications by choosing different inputs. But to ensure the statistical properties and accuracy of our models, the three most recent months are necessary with as much observations as possible on the last month if there’s a potential strong volatility in daily NTL, even if it is concentrated in only a few pixels.

[![Click to enlarge](full_preprocessing.png)](full_preprocessing.png)
<div style="text-align: center;">Figure 3 : Full preprocessing applied to the image of the (coastal) Valencian Community from 2012Q1</div>

### 2.2 Models Architecture

Since satellite images are grayscale images, each input has a shape of 622×1313×1. A dense neural network would therefore have more than 30,000 parameters in its first layer alone, but CNNs can efficiently share parameters across inputs (pixels). For our application, we used three different architectures with three levels of complexity.
The first architecture revolves around three convolutional blocks with no repetition (Figure 4). All filters have a size of 3×3, greatly reducing the number of parameters as compared to a dense network (i.e. using a 1×1 filter). The feature maps pass then through a rectified linear unit (ReLU) activation function to introduce non-linearity and a 2×2 max-pooling operation to help the model retain important visual information while shrinking the amount of data it needs to process. The final convolutional block replaces the latter with an adaptative average pooling layer that reduce each feature map to a 1×1 representation. The number of filters used in each convolutional layer increases from 16 to 32 and then to 64 so that the model can first capture simpler features of the image and then possibly more complex ones. The final regression head consequently receives a 1×1×64 map which is flattened to accommodate a final fully connected linear layer to produce the final output. In total, the model has 23,649 parameters, making it particularly computationally inexpensive.

[![Click to enlarge](simple_cnn.png)](simple_cnn.png)
<div style="text-align: center;">Figure 4 : Our simple CNN architecture</div>

The second architecture is formulated as a direct answer to the model developed in the Goldman paper. Instead of using a 5×5 filter, we draw inspiration from the popular VGG structure (Simonyan et al., 2014) to create original convolutional blocks. Each block contains two consecutive 3×3 convolutional layers followed by ReLU activation functions and a 2×2 max-pooling operation. This structure provides an effective receptive field equivalent to that of a single 5×5 convolution, while requiring approximately 30 % less parameters (2×3×3×input channels vs. 5×5×input channels). After 3 blocks, the number of channels increases again from 16 to 64 before passing through the same regression head (Figure ). Overall, this architecture now contains 61,218 trainable parameters and offers a greater feature extraction capacity than the simpler CNN architecture.

(Figure Bigger CNN)

The third architecture exploits the power of transfer learning. Using a pre-trained model is especially relevant for our task as the number of labeled observations is relatively small. To this end, we leverage a ResNet-18 (He et al., 2016) backbone pretrained on the ImageNet dataset, allowing it to benefit from visual features learned from a large-scale image classification task. Hence, the backbone parameters are freezed and the original ImageNet classification head is replaced with an identity layer, allowing the backbone to output a 512-dimensional feature vector for each input image (Figure ). A custom regression head is subsequently introduced to map the extracted visual features, reducing the feature dimensionality from 512 to 64, followed by a ReLU activation and a dropout layer with a probability of 0.3 to help mitigate overfitting. Finally, a second fully connected layer maps the 64-dimensional representation to a single numerical output. ResNet-18 has Originally more than 11 million parameters, but transfer learning requires us to train only 32,897 parameters which is less than half the number in our VGG-inspired model.

(Figure Transfer Learning)

## 3. Results

### 3.1 Experimental Process

We began by splitting the dataset linearly over time to avoid data leakage. The training set begins at 2012Q1 and ends at 2023Q4 (included), all subsequent observations are set aside to be part of the test set. This split represents approximately an 85/15 ratio, which lets us balance the small number of observations while allowing a sufficiently large test panel to avoid overfitting. It also remains in line with all previous aforementioned papers which establish their ratios around 80/20 with more observations. The data are given by batch of 17 to the models, so they process one quarter at a time, preventing potential contamination and make computation faster. All models were trained using TensorFlow in Python with an Adam optimiser and a learning rate scheduler reducing it by a factor of 0.5 if no improvement is observed over five epochs. The criterion to minimise is the MSE as common for regression tasks. To assess overall goodness of fit, we also compute the R2, a metric measuring the ratio of a model’s sum of squared residuals to the variance in the target variable. As a baseline, constantly predicting the target variable’s mean will always achieve an R2 of zero, and predicting each point exactly correctly will achieve an R2 of 1. All the code was run on my local computer, but it is entirely possible to execute it successfully in a standard Google Colab environment equipped with a GPU.

**Coming soon...**

## References

Bustamante-Calabria, M., Sánchez de Miguel, A., Martín-Ruiz, S., Ortiz, J. L., Vílchez, J. M., Pelegrina, A., ... & Gaston, K. J. (2021). *Effects of the COVID-19 lockdown on urban light emissions: Ground and satellite comparison*. Remote Sensing, 13(2), 258.

Cuevas, A., Quilis, E. M., Frutos, R., Perez-Quiros, G., & Marin, J. (2015). *Quarterly regional GDP flash estimates for the Spanish economy (METCAP model)*. AIReF, Documento de Trabajo, 3, 2015.

Elvidge, C. D., Baugh, K. E., Kihn, E. A., Kroehl, H. W., Davis, E. R., & Davis, C. W. (1997). *Relation between satellite observed visible-near infrared emissions, population, economic activity and electric power consumption*. International Journal of Remote Sensing, 18(6), 1373-1379.

Gibson, J., Olivia, S., Boe-Gibson, G., & Li, C. (2019). *Which night lights data should we use in economics, and where?. Journal of development economics*, 149, 102602.

Goldman, L. (2021). *Predicting true regional income via satellite images of lights at night*. CS230: Deep Learning.

He, K., Zhang, X., Ren, S., & Sun, J. (2016). *Deep residual learning for image recognition*. In Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 770-778).

Kim, K., Gowda, S. N., Mac Aodha, O., & Sevilla-Lara, L. (2022). *Capturing temporal information in a single frame: Channel sampling strategies for action recognition*.
Cué La Rosa, L. E., Queiroz Feitosa, R., Nigri Happ, P., Del’Arco Sanches, I., & Ostwald Pedro da Costa, G. A. (2019). *Combining Deep Learning and Prior Knowledge for Crop Mapping in Tropical Regions from Multitemporal SAR Image Sequences*. Remote Sensing, 11(17), 2029.
Lee, J., Han, D., Shin, M., Im, J., Lee, J., & Quackenbush, L. J. (2020). *Different Spectral Domain Transformation for Land Cover Classification Using Convolutional Neural Networks with Multi-Temporal Satellite Imagery*. Remote Sensing, 12(7), 1097. 

Iyke Maduako, Dharana Rijal, and Alberto Sanchez Rodelgo. *"Satellite Data for Nowcasting: Estimating Cambodia’s GDP in Real Time Using Satellite Data in a Machine Learning Framework"*, Selected Issues Papers 2026, 001, 2026.

NOAA, Ghosh, T., Powell, R., Elvidge, C. D., Baugh, K. E., Sutton, P. C., & Anderson, S. (2010)

Price, N., & Atkinson, P. M. (2022). *Global GDP prediction with night-lights and transfer learning*. IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 15, 7128-7138.

Román, M.O., Wang, Z., Sun, Q., Kalb, V., Miller, S.D., Molthan, A., Schultz, L., Bell, J., Stokes, E.C., Pandey, B. and Seto, K.C., et al. (2018). *NASA's Black Marble nighttime lights product suite*. Remote Sensing of Environment 210, 113-143. 10.1016/j.rse.2018.03.017

Simonyan, K., & Zisserman, A. (2014). *Very deep convolutional networks for large-scale image recognition*.

Tuo, S., Chen, T., He, H., Feng, Z., Zhu, Y., Liu, F., & Li, C. (2021). *A Regional Industrial Economic Forecasting Model Based on a Deep Convolutional Neural Network and Big Data*. Sustainability, 13(22), 12789.
