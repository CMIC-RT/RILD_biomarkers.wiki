The RILD biomarkers project consists of set of image analysis tools to quantify radiation-induced lung damage (RILD) for academic research use.

Our long term aim is to develop this set of biomarkers into a free open-source software that allows for automated analysis of large datasets. 

The material provided is intended for research purposes only. It is not intended for clinical use.

# **Image analysis pipelines**

Implementation details of the biomarkers are available upon request. 


# **Benchmarking data**

Data for two virtual phantom, as well as benchmarked results of the biomarkers are available upon request. 

[[https://github.com/CMIC-RT/RILD_biomarkers/blob/master/Documentation/phantom_data/for_github.png|alt=octocat]]

We are currently working to make publicly available a comprehensive database of pairs of CT images before and after RT treatment to test implementation of methods to quantify RILD. Please check back, as we will continually update this site as additional content becomes available.



# **Online manuals**

[Benchmark values of biomarkers on phantom data](https://github.com/CMIC-RT/RILD_biomarkers/blob/master/Documentation/phantom_data/documentation_phantom_data.pdf)


# **Suggested software tools**

Matlab version R2016a or later

* The Matlab Image Processing Toolbox

* C++ compiler

* [Tool for .nii images](https://uk.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image)

* [Gaussian/Mean curvature](https://uk.mathworks.com/matlabcentral/fileexchange/11168-surface-curvature)

* [Distance maps for anisotropic images](https://uk.mathworks.com/matlabcentral/fileexchange/15455-3d-euclidean-distance-transform-for-variable-data-aspect-ratio)

* [Extrema in surfaces](https://uk.mathworks.com/matlabcentral/fileexchange/12275-extrema-m--extrema2-m)

* [Smooth 2D matrices](https://uk.mathworks.com/matlabcentral/fileexchange/23287-smooth2a)

[NiftyReg](https://sourceforge.net/projects/niftyreg/) 

[Pulmonary Toolkit](https://github.com/tomdoel/pulmonarytoolkit/wiki/Pulmonary-Toolkit)

[ITK Snap](http://www.itksnap.org/pmwiki/pmwiki.php)

# **Project updates**

Our current implementations of the biomarkers pipelines were written for our own research purposes and not as a self-contained software solution. It will likely require a fair amount of editing and adapting to work successfully on other datasets which may be stored and formatted in a different way.  

We are working to provide additional reference datasets and software utilities. Areas of planned work include:

* fully automate dataset pre-processing pipelines;

* making the pipelines compatible with high-performance computing;

* developing benchmarking data;

* devising quality assurance protocols.

Please check back, as we will continually update this site as additional content becomes available.


# **License**

Copyright (c) 2018, University College London

All rights reserved.


# **Related publications**

**Journal publications**

C Veiga, E Chandy, J Jacob, N Yip, A Szmul, D Landau, and JR McClelland, “Investigation of the evolution of radiation-induced lung damage using CT imaging and pulmonary function tests”, [ Radiother. Oncol. 30;148:89-96 (2020)](https://doi.org/10.1016/j.radonc.2020.03.026).

C Veiga, D Landau, A Devaraj, T Doel, J White, Y Ngai, DJ Hawkes, and JR McClelland, “Novel CT-based objective imaging biomarkers of long term radiation-induced lung damage”, [Int. J. Radiat. Oncol. Biol Phys. 102(4):1287-1298 (2018)](https://doi.org/10.1016/j.ijrobp.2018.06.006).

C Veiga, JR McClelland, D Landau, "Response to Oymak et al," [Radiother. Oncol. 129(3):613-614 (2018) ](https://doi.org/10.1016/j.radonc.2018.06.038).

C Veiga, D Landau, JR McClelland, JA Ledermann, D Hawkes, S Janes, and A Devaraj, “Long term radiological features of radiation-induced lung damage,” [Radiother. Oncol. 126 (2), 300-306 (2018)](https://doi.org/10.1016/j.radonc.2017.11.003).

**Conference publications**

E Chandy, J Jacob, N Yip, A Szmul, D Landau, J McClelland, and C Veiga, “The evolution of radiation-induced lung damage following dose-escalated chemo-radiotherapy,” ESTRO (Vienna, Austria, 2020). 

C Veiga, J Jacob, N Yip, A Szmul, D Landau, J McClelland, “Objective imaging biomarkers to quantify the evolution of radiation-induced lung damage” ICCR (Montreal, Canada, 2019).

C Veiga, D Landau, A Devaraj, T Doel, Y Ngai, DJ Hawkes, and JR McClelland, “Objective CT-based imaging biomarkers of radiation-induced lung damage”, [Int J Radiat Oncol Biol Phys. 102(3):S70-71 (2018)](https://doi.org/10.1016/j.ijrobp.2018.06.191)

C Veiga, D Landau, A Devaraj, T Doel, D Hawkes, and JR McClelland, “MA 09.10 Toward a radiological scoring system of radiotherapy-induced lung damage,” [Journal of Thoracic Oncology 12(11):S1838 (2017)](https://doi.org/10.1016/j.jtho.2017.09.531)

C Veiga, D Landau, A Devaraj, T Doel, D Hawkes, and JR McClelland, “Quantification of radiotherapy-induced diaphragmatic changes using serial CT imaging,” [Int. J. Radiat. Oncol. Biol. Phys. 99(2):S12 (2017)](https://doi.org/10.1016/j.ijrobp.2017.06.045)

C Veiga, D Landau, A Devaraj, T Doel, D Hawkes, and JR McClelland, “EP-1712: Quantification of radiotherapy-induced mediastinum changes using serial CT imaging,” [Radiother. Oncol. 123(S1):S938-S939 (2017)](http://dx.doi.org/10.1016/S0167-8140(17)32244-2)

C Veiga, D Landau, A Devaraj, D Hawkes, and JR McClelland, “Challenges in the registration of serial CT images from lung radiotherapy patients,” [Pulmonary Image Analysis Workshop of the 19th International Conference on Medical Image Computing and Computer Assisted Intervention (2016)](https://www.researchgate.net/publication/309385536_Challenges_in_the_registration_of_serial_CT_images_from_lung_radiotherapy_patients)


# **Contact Us:**

If you would like to request data and code, or have any additional queries, please do not hesitate to contact us. Please include your name, institution, department and contact details on requests.

Dr Catarina Veiga

Royal Academy of Engineering Research Fellow

Centre for Medical Image Computing

Department of Medical Physics & Biomedical Engineering

8th floor, Male Place Engineering Building, Malet Place, London WC1E 6BT

E-mail: c.veiga@ucl.ac.uk