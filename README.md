# BioS: Biologically Inspired Overview-to-Detail Learning for 3D Whole-Heart Segmentation

> More details of this project will be released soon.

BioS is a biologically inspired framework for 3D whole-heart segmentation from CT and CTA volumes. It follows an overview-first and look-closely-next strategy by coupling target-oriented top-down contextual guidance with bottom-up anatomical evidence and frequency-aware local refinement.

Multi-class whole-heart segmentation: (a) anatomical challenges from inter-class ambiguity, structural overlap, spatial interweaving, and complex boundaries; (b) vanilla bottom-up segmentation is category-agnostic and saliency-driven, whereas BioS uses target-oriented top-down localization to guide bottom-up responses for task-specific anatomy.

![Overview](./figures/fig1.png)

# Network Architecture

Overview of the BioS framework for whole-heart segmentation. BioS adopts a hierarchical encoder-decoder topology and introduces two core components. The Bi-Directional Contextual Attention (BCA) block is inserted after each encoder stage to integrate stimulus-driven bottom-up saliency with top-down contextual guidance for anatomical localization. The Neuromorphic Frequency Perception (NFP) module processes BCA-refined multi-scale features along skip connections, using frequency-selective sensory coding and adaptive gain control to strengthen boundary-sensitive representations.

![Network Architecture](./figures/fig2.png)

# Data Description

The CHD68 dataset is a 3D cardiac CT dataset for congenital heart disease, including 68 volumes from Guangdong Provincial People's Hospital. The scans were acquired on a Siemens Biograph 64 scanner. The patients range from 1 month to 21 years old, with most cases from infancy and early childhood. The image size is 512 x 512 x (130-340), and the typical voxel size is 0.25 x 0.25 x 0.5 mm3. The dataset spans 14 CHD types and annotates seven cardiac substructures: myocardium, left atrium, left ventricle, right atrium, right ventricle, ascending aorta, and pulmonary artery.

```
@inproceedings{xu2019whole,
  title={Whole heart and great vessel segmentation in congenital heart disease using deep neural networks and graph matching},
  author={Xu, Xiaowei and Wang, Tianchen and Shi, Yiyu and Yuan, Haiyun and Jia, Qianjun and Huang, Meiping and Zhuang, Jian},
  booktitle={International Conference on Medical Image Computing and Computer-Assisted Intervention},
  pages={477--485},
  year={2019},
  organization={Springer}
}
```

The ImageALCAPA dataset is a dedicated 3D CTA dataset for anomalous left coronary artery from pulmonary artery. It contains 30 pre-operative CTA volumes gathered from Guangdong Provincial People's Hospital between June 17, 2016, and August 8, 2021, using a SOMATOM Definition Flash CT scanner. The image size ranges from 512 x 512 x 206 to 512 x 512 x 518, with a typical voxel size of 0.25 x 0.25 x 0.5 mm3. Seven anatomical structures are annotated.

```
@inproceedings{zeng2022imagealcapa,
  title={Imagealcapa: A 3d computed tomography image dataset for automatic segmentation of anomalous left coronary artery from pulmonary artery},
  author={Zeng, An and Mi, Chenxi and Pan, Dan and Lu, Qing and Xu, Xiaowei},
  booktitle={2022 IEEE International Conference on Bioinformatics and Biomedicine (BIBM)},
  pages={1800--1803},
  year={2022},
  organization={IEEE}
}
```

The MM-WHS dataset is a public whole-heart segmentation benchmark derived from the MM-WHS2017 challenge. Its CT subset contains 60 cardiac CT volumes, including 20 publicly annotated training cases and 40 testing cases. The annotations cover myocardium, left atrium, left ventricle, right atrium, right ventricle, ascending aorta, and pulmonary artery.

```
@article{zhuang2019evaluation,
  title={Evaluation of algorithms for multi-modality whole heart segmentation: an open-access grand challenge},
  author={Zhuang, Xiahai and Li, Lei and Payer, Christian and Stern, Darko and Urschler, Martin and Heinrich, Mattias P and Oster, Julien and Wang, Chunliang and Smedby, Orjan and Bian, Cheng and others},
  journal={Medical Image Analysis},
  volume={58},
  pages={101537},
  year={2019},
  publisher={Elsevier}
}
```

# Benchmark

Quantitative comparison on the CHD68, ImageALCAPA, and MM-WHS datasets. The best and second-best results are highlighted in red and underlined, respectively. Standard deviations are shown in blue, and * indicates p-value < 0.05.

![Benchmark](./figures/fig3.png)

# Visualization

Qualitative comparison of BioS and representative segmentation methods on ImageALCAPA, CHD68, and MM-WHS. BioS produces anatomical surfaces that better match the ground truth in chamber morphology and great-vessel topology, with fewer fragmented or redundant responses than competing methods.

![Qualitative Results](./figures/fig4.png)

Heatmap comparison on CHD68. BioS with top-down guidance produces more compact responses around the intended cardiac targets than bottom-up activation alone and competing methods.

![Heatmap Comparison](./figures/fig5.png)
