# Spatial-Temporal Speckle Variance in the En-Face View as a Contrast for Optical Coherence Tomography Angiography (OCTA)

![Overview of OCTA ](https://github.com/UTMB-Luisi/Spatial-Temporal-Speckle-Variance-OCTA/blob/f07a164d7813b32cc94863d288db14b797420fb7/OCTA_Overview.png)

## Overview 

Optical Coherence Tomography (OCT) is an adaptable depth-resolved imaging modality capable of creating a non-invasive ‘digital biopsy’ of the retina. One of the latest advances in OCT is optical coherence tomography angiography (OCTA), which utilizes the speckle variance or phase change in the signal to differentiate static tissue from blood flow. Unlike fluorescein angiography (FA), OCTA is contrast free and depth-resolved. By combining high-density scan patterns and image processing algorithms, both morphometric and functional data can be extracted into a depth-resolved vascular map. The proposed algorithm exploits the temporal-spatial relationship of the speckle variance to improve the contrast of the vessels in the en-face OCT with a single frame. The presented algorithm does not require the computationally inefficient decorrelation of multiple A-scans to detect vasculature that facilitates traditional OCTA. The proposed spatial temporal OCTA (ST-OCTA) methodology offers the potential for post-hoc analysis to improve the depth-resolved contrast of specific ocular structures, with the capability of using only a single frame for efficient screening of large sample volumes, and additionally enhanced by preprocessing with choice of frame averaging methods.   

## ST-OCTA In FIJI
The prototype ST-OCTA algorithm was built in the [ImageJ Macro language ](https://imagej.nih.gov/ij/developer/macro/macros.html) with open sourced components for maximum flexibility. 

## Tested Systems 

Biptigen R2200 [Leica Envisu R-Class](https://www.leica-microsystems.com/products/surgical-microscopes/p/envisu-r-class/) 

OcuScience [iVivo Lab OCT](https://ocuscience.us/pages/ivivo-lab) 

Input is Bioptigen .OCT files or TIFF 