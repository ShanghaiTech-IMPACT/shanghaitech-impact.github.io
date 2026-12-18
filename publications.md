---
layout: page
title: Selected Publications
share-description: "Selected publications from the IMPACT Lab at ShanghaiTech University in digital dentistry, medical image computing, reconstruction and generation, and brain-computer interface (BCI)."
---

Full publication list is available [here](https://scholar.google.com/citations?view_op=list_works&hl=en&user=uEd_TroAAAAJ&sortby=pubdate).

<sup>*</sup> indicates equal contribution and <sup>+</sup> indicates corresponding author.

<style>
        .publication-item {
            display: flex;
            align-items: flex-start;  
            margin-bottom: 5px;  /* Increased margin for better spacing */
            /* border-bottom: 1px solid #eaecef; */
            padding-bottom: 5px;  /* Increased padding */
            transition: transform 0.2s ease; /* Add smooth hover effect */
        }
        .publication-item:hover {
            transform: translateX(10px); /* Slight shift on hover */
        }
        .publication-img {
            margin-right: 25px;  /* Increased margin */
            display: flex;
            align-items: center;
            background-color: #f8f9fa;
            border-radius: 12px;  /* Increased border radius */
            box-shadow: 3px 5px 10px rgba(0, 0, 0, 0.12); /* Enhanced shadow */
            max-width: 270px;  
            overflow: hidden;
            transition: box-shadow 0.3s ease; /* Smooth shadow transition */
        }
        .publication-img:hover {
            box-shadow: 4px 6px 12px rgba(0, 0, 0, 0.18); /* Enhanced shadow on hover */
        }
        .publication-content {
            flex: 1;  
        }
        .publication-content .title {
            font-size: 1.2em; /* Slightly larger */
            font-weight: bold;
            margin-bottom: 2px;
            color: #24292e; /* GitHub-style dark color */
            line-height: 1.3;
        }
        .publication-content p {
            margin: 3px 0;
            line-height: 1.2;
            color: #586069; /* GitHub-style text color */
        }
        .publication-content a {
            color: #256bec; /* Change to blue */
            text-decoration: none;
            padding: 2px 4px;
            border-radius: 3px;
            transition: background-color 0.2s ease;
        }
        .publication-content a:hover {
            background-color: #f1f8ff; /* Light blue background on hover */
            color: #1a6bd4;
            text-decoration: none;
        }
        /* Year headers styling */
        h2 {
            margin-top: 20px;
            margin-bottom: 10px;
            padding-bottom: 5px;
            border-bottom: 2px solid #2c3e50;
            color: #24292e;
        }
        @media (max-width: 600px) {
            .publication-item { flex-direction: column; }
            .publication-img { max-width: 100%; margin-right: 0; margin-bottom: 12px; }
        }
</style>

## 2026
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2026_FE_KTNet.png" class="publication-img" loading="lazy" alt="Cross-modality knowledge transfer between fMRI and EEG for Alzheimer's disease diagnosis">
            <div class="publication-content">
                <div class="title">Cross-modality Knowledge Transfer Between fMRI and EEG for Improved Single-modality Alzheimer's Disease Diagnosis</div>
                <p>Xin Lin, Yuxiao Liu, Wenfei Yu, Jiaxing Xu, Yulong Dou, Weiqi Li, Zhao Wu, Jiafan Qin, Xinyan Du, Jingjing Lin, Minhui Tan, Yuanzhe He, Feng Shi, Yansu Guo, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2026.</p>
                <p>[<a href="https://doi.org/10.1109/TMI.2026.3754829">paper</a>] [<a href="https://github.com/yizhixiaolinya/Code-TMI2026_fMRI-EEG">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/yizhixiaolinya/Code-TMI2026_fMRI-EEG"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_ThinTubularSeg.png" class="publication-img" loading="lazy" alt="Anatomical prior-guided implicit segmentation of thin and tubular structures in CBCT images">
            <div class="publication-content">
                <div class="title">Anatomical Prior-guided Implicit Segmentation of Challenging Thin and Tubular Anatomical Structures in CBCT Images</div>
                <p>Chenfan Xu, Zhentao Liu, Haoshen Wang, Siyu Chen, Jiepeng Wang, Guangying Song, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2026.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S1361841526004263">paper</a>]</p>
            </div>
        </li>
        <li class="publication-item" id="pub-celda-plus">
            <img src="/assets/img/publications/2026_CeLDA_plus.png" class="publication-img" loading="lazy" alt="CeLDA+ cephalometric landmark detection framework">
            <div class="publication-content">
                <div class="title">CeLDA+: Prototypical Learning for Age-Robust Cephalometric Landmark Detection</div>
                <p>Han Wu<sup>*</sup>, Wei Jia<sup>*</sup>, Lanzhuju Mei, Tong Yang, Min Zhu, Haizhen Li<sup>+</sup>, Chong Wang<sup>+</sup>, Dinggang Shen<sup>+</sup>, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2026.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S1361841526003993">paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/CeLDA_plus">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/CeLDA_plus"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_DentalGEN.png" class="publication-img" loading="lazy" alt="DentalGEN controllable generative AI framework for automated dental crown restoration">
            <div class="publication-content">
                <div class="title">DentalGEN: A Large-scale Controllable Generative AI Framework for Automated Dental Crown Restoration</div>
                <p>Jiamin Wu, Ying Liu, Yanning Chen, Yuqiang Zhang, Jiaying Gu, Yuan Liu, Mengxun Li, Wenping Wang, Yuanfei Fu, <strong>Zhiming Cui</strong><sup>+</sup>, James Kit Hon Tsoi<sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>npj Digital Medicine, 2026.</p>
                <p>[<a href="https://www.nature.com/articles/s41746-026-03236-7">paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_MedTriFlow.png" class="publication-img" loading="lazy" alt="MedTriFlow resolution-agnostic 3D medical image generation with implicit triplane representation">
            <div class="publication-content">
                <div class="title">MedTriFlow: Efficient Resolution-Agnostic 3D Medical Image Generation with Implicit Triplane Representation</div>
                <p>Chenfan Xu, Yulong Dou, Tao Luo, Qian Wang, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2026.</p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-38189-7_27">paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/MedTriFlow">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/MedTriFlow"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_OrthoFlow.png" class="publication-img" loading="lazy" alt="OrthoFlow decoupled landmark prediction and image synthesis for orthodontic treatment outcome visualization">
            <div class="publication-content">
                <div class="title">OrthoFlow: Decoupled Landmark Prediction and Image Synthesis for Orthodontic Treatment Outcome Visualization</div>
                <p>Leyuan Wang<sup>*</sup>, Yulong Dou<sup>*</sup>, Jiancheng Yang, Guangying Song, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2026.</p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-38189-7_34">paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/OrthoFlow">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/OrthoFlow"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_DualTracerPET.png" class="publication-img" loading="lazy" alt="Kinetics-informed neural representation for dual-tracer dynamic PET separation">
            <div class="publication-content">
                <div class="title">Kinetics-Informed Neural Representation for Dual-Tracer Dynamic PET Separation</div>
                <p>Xingyue Wang<sup>*</sup>, Qing Ye<sup>*</sup>, Ganglin Liang, Yihuan Lu, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2026.</p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-38179-8_24">paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_GingivaCBCT.png" class="publication-img" loading="lazy" alt="Cross-surface representation learning for accurate gingiva prediction in CBCT">
            <div class="publication-content">
                <div class="title">Cross-Surface Representation Learning for Accurate Gingiva Prediction in CBCT</div>
                <p>Lanzhuju Mei, Yuan Li, Han Wu, Wen Gu, Chong Wang, Maurizio Tonetti, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2026.</p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-38186-6_43">paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_CMD_AD.png" class="publication-img" loading="lazy" alt="CMD-AD cross-modality distillation from fMRI-EEG for single-modality Alzheimer's disease diagnosis">
            <div class="publication-content">
                <div class="title">CMD-AD: Cross-Modality Distillation from fMRI-EEG for Single-Modality Alzheimer's Disease Diagnosis</div>
                <p>Xin Lin<sup>*</sup>, Yuxiao Liu<sup>*</sup>, Wenfei Yu<sup>*</sup>, Yulong Dou, Weiqi Li, Minhui Tan, Yuanzhe He, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2026.</p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-38098-2_17">paper</a>] [<a href="https://github.com/yizhixiaolinya/Code-TMI2026_fMRI-EEG">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/yizhixiaolinya/Code-TMI2026_fMRI-EEG"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_Bridging_EEG_fMRI.png" class="publication-img" loading="lazy" alt="Bridging EEG to fMRI semi-supervised functional connectivity translation via latent alignment">
            <div class="publication-content">
                <div class="title">Bridging EEG to fMRI: Semi-supervised Functional Connectivity Translation via Latent Alignment</div>
                <p>Xiaoye Li, Weiqi Li, Jia Mi, Shijie Huang, Yuanzhe He, Xin Lin, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2026.</p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-38239-9_12">paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_SurgicalPlanning.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">3D Craniofacial Generative Model for Surgical Planning in Mandibular Reconstruction</div>
                <p>Chenfan Xu, Zhentao Liu, Jiamin Wu, Haoshen Wang, Jiepeng Wang, Hao Wang, Wen Du, Xin Peng, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2026.</p>
                <p>[<a href="https://doi.org/10.1016/j.media.2026.104136">paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/3D-Craniofacial-Generative-Model-for-Surgical-Planning-in-Mandibular-Reconstruction">code</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_VPAL.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">3D Vessel Reconstruction from Sparse-View Dynamic DSA Images via Vessel Probability Guided Attenuation Learning</div>
                <p>Zhentao Liu, Huangxuan Zhao, Wenhui Qin, Zhenghong Zhou, Xinggang Wang, Wenping Wang, Xiaochun Lai, Chuansheng Zheng, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2026.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S136184152600157X?via=ihub" >paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/VPAL">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/VPAL"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2026_SemiEchoTracker.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Semi-Supervised Landmark Tracking in Echocardiography Video via Spatial-Temporal Co-Training and Perception-Aware Attention</div>
                <p>Han Wu, Haoyuan Chen, Lin Zhou<sup>+</sup>, Qi Xu<sup>+</sup>, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2026.</p>
                <p>[<a href="https://doi.org/10.1109/TMI.2026.3651389" >paper</a>] [<a href="https://github.com/Fitz-Fitz/SemiEchoTracker">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/Fitz-Fitz/SemiEchoTracker"></p>
            </div>
        </li>
</ul>





## 2025
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2025_CBCT.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Structure-Preserving Two-Stage Diffusion Model for CBCT Metal Artifact Reduction</div>
                <p>Xingyue Wang, Zhentao Liu, Haoshen Wang, Minhui Tan, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2025.</p>
                <p>[<a href="https://doi.org/10.1109/TMI.2025.3628764" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_npj.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">A Novel AI-Powered Radiographic Analysis Surpasses Specialists in Stage II–IV Periodontitis Detection: A Multicenter Diagnostic Study</div>
                <p>Yuan Li<sup>*</sup>, <strong>Zhiming Cui</strong><sup>*</sup>, Lanzhuju Mei<sup>*</sup>, Yu Xie<sup>*</sup>, Lorenzo Marini, George Pelekos, Wen Gu, Xiaoyu Yu, Xinyu Wu, Xindi Wei, Leran Tao, Ke Deng, Andrea Pilloni, Dinggang Shen, Maurizio S. Tonetti.</p>
                <p>npj Digital Medicine, 2025.</p>
                <p>[<a href="https://www.nature.com/articles/s41746-025-02077-0" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_DuCiSC.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Dual Cross-image Semantic Consistency with Self-aware Pseudo Labeling for Semi-supervised Medical Image Segmentation</div>
                <p>Han Wu, Chong Wang, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2025.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/11104231" >paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/DuCiSC/">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/DuCiSC"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_tooth_alignment.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">CLIK-Diffusion: Clinical Knowledge-informed Diffusion Model for Tooth Alignment</div>
                <p>Yulong Dou, Han Wu, Changjian Li, Chen Wang, Tong Yang, Min Zhu, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2025.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S1361841525002932?dgcid=author" >paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/CLIK-Diffusion">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/CLIK-Diffusion"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2024_3DMedDiffusion.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">3D MedDiffusion: A 3D Medical Diffusion Model for Controllable and High-quality Medical Image Generation</div>
                <p>Haoshen Wang, Zhentao Liu, Kaicong Sun, Xiaodong Wang, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2025.</p>
                <p>[<a href="https://doi.org/10.1109/TMI.2025.3585372" >paper</a>] [<a href="https://arxiv.org/abs/2412.13059">arXiv</a>] [<a href="https://shanghaitech-impact.github.io/3D-MedDiffusion/">project page</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/3D-MedDiffusion/">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/3D-MedDiffusion"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_CRM.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">PerioAI: A digital system for periodontal disease diagnosis from an intra-oral scan and cone-beam CT image</div>
                <p>Minhui Tan<sup>*</sup>, <strong>Zhiming Cui</strong><sup>*</sup>, Yuan Li<sup>*</sup>, Yu Fang, Lanzhuju Mei, Yue Zhao, Xinyu Wu, Hongchang Lai, Maurizio S. Tonetti, Dinggang Shen.</p>
                <p>Cell Reports Medicine, 2025.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S2666379125002599" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_clip_review.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">CLIP in Medical Imaging: A Comprehensive Survey</div>
                <p>Zihao Zhao<sup>*</sup>, Yuxiao Liu<sup>*</sup>, Han Wu<sup>*</sup>, Mei Wang, Yonghao Li, Sheng Wang, Lin Teng, Disheng Liu, <strong>Zhiming Cui</strong><sup>+</sup>, Qian Wang<sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2025.</p> 
                <p>[<a href="https://doi.org/10.1016/j.media.2025.103551" >paper</a>] [<a href="https://arxiv.org/abs/2312.07353">arXiv</a>] [<a href="https://github.com/zhaozh10/Awesome-CLIP-in-Medical-Imaging">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/zhaozh10/Awesome-CLIP-in-Medical-Imaging"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_FACE.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Fully Automated Evaluation of Condylar Remodeling After Orthognathic Surgery in Skeletal Class II Patients Using Deep Learning and Landmarks</div>
                <p>Wei Jia, Han Wu, Lanzhuju Mei, Jiamin Wu, Minjiao Wang, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>Journal of Dentistry (JoD), 2025.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/abs/pii/S0300571225002635" >paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/FACE/">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/FACE"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_DVCTNet.png" class="publication-img" loading="lazy" alt="DVCTNet dual-view co-training framework for dental caries detection">
            <div class="publication-content">
                <div class="title">Adapting Foundation Model for Dental Caries Detection with Dual-View Co-Training</div>
                <p>Tao Luo<sup>*</sup>, Han Wu<sup>*</sup>, Tong Yang, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2025. <span style="color: red;">early accept</span></p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-05325-1_5">paper</a>] [<a href="https://arxiv.org/abs/2508.20813">arXiv</a>] [<a href="https://shanghaitech-impact.github.io/DVCTNet/">project page</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/DVCTNet">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/DVCTNet"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_Mask2Surface.png" class="publication-img" loading="lazy" alt="Mask2Surface motion correction and super-resolution for cardiac surface reconstruction using latent diffusion">
            <div class="publication-content">
                <div class="title">Mask2Surface: Motion Correction and Super-Resolution for Cardiac Surface Reconstruction Using Latent Diffusion</div>
                <p>Zichen Zhang, Zhentao Liu, Zeng Zhang, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2025. <span style="color: red;">early accept</span></p>
                <p>[<a href="https://doi.org/10.1007/978-3-032-04937-7_32">paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2025_4DRGS.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">4DRGS: 4D Radiative Gaussian Splatting for Efficient 3D Vessel Reconstruction from Sparse-View Dynamic DSA Images</div>
                <p>Zhentao Liu, Ruyi Zha, Huangxuan Zhao, Hongdong Li, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>Information Processing in Medical Imaging (IPMI), 2025. <span style="color: red;">oral</span></p> 
                <p>[<a href="https://arxiv.org/abs/2412.12919" >paper</a>] [<a href="https://shanghaitech-impact.github.io/4DRGS/">project page</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/4DRGS">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/4DRGS"></p>
            </div>
        </li>
</ul>



## 2024
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2024_cbct_reconstruction.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Geometry-Aware Attenuation Learning for Sparse-View CBCT Reconstruction</div>
                <p>Zhentao Liu, Yu Fang, Changjian Li, Han Wu, Yuan Liu, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2024.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/10705334" >paper</a>] [<a href="https://shanghaitech-impact.github.io/Geometry-Aware-Attenuation-Learning-for-Sparse-View-CBCT-Reconstruction/">project page</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/Geometry-Aware-Attenuation-Learning-for-Sparse-View-CBCT-Reconstruction">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/Geometry-Aware-Attenuation-Learning-for-Sparse-View-CBCT-Reconstruction"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2024_teethdreamer.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">TeethDreamer: 3D Teeth Reconstruction from Five Intra-oral Photographs</div>
                <p>Chenfan Xu, Zhentao Liu, Yuan Liu, Yulong Dou, Jiamin Wu, Jiepeng Wang, Minjiao Wang, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2024.</p>
                <p>[<a href="https://arxiv.org/abs/2407.11419" >paper</a>] [<a href="https://shanghaitech-impact.github.io/TeethDreamer/">project page</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/TeethDreamer">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/TeethDreamer"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2024_celda.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Cephalometric Landmark Detection across Ages with Prototypical Network</div>
                <p>Han Wu, Chong Wang, Lanzhuju Mei, Tong Yang, Min Zhu, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2024.</p>
                <p>[<a href="https://arxiv.org/abs/2406.12577" >paper</a>] [<a href="https://shanghaitech-impact.github.io/CeLDA/">project page</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/CeLDA/" >code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/CeLDA"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2024_chatcad+.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">ChatCAD+: Towards a Universal and Reliable Interactive CAD using LLMs</div>
                <p>Zihao Zhao, Sheng Wang, Jinchen Gu, Yitao Zhu, Lanzhuju Mei, Zixu Zhuang, <strong>Zhiming Cui</strong>, Qian Wang, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2024.</p>
                <p>[<a href="https://arxiv.org/abs/2305.15964" >paper</a>] [<a href="https://github.com/zhaozh10/ChatCAD" >code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/zhaozh10/ChatCAD"></p>
            </div>
        </li>
</ul>

## 2023
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2023_3D_Struture.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">3D Structure-guided Network for Tooth Alignment in 2D Photograph</div>
                <p>Yulong Dou, Lanzhuju Mei, Dinggang Shen, <strong>Zhiming Cui</strong><sup>+</sup>.</p>
                <p>British Machine Vision Conference (BMVC), 2023.</p>
                <p>[<a href="https://arxiv.org/abs/2310.11106" >paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/3D-Structure-guided-Network-for-Tooth-Alignment-in-2D-Photograph">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/3D-Structure-guided-Network-for-Tooth-Alignment-in-2D-Photograph"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_DTRNet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">DTR-Net: Dual-space 3D Tooth Model Reconstruction from Panoramic X-ray Images</div>
                <p>Lanzhuju Mei, Yu Fang, Yue Zhao, Xiang Sean Zhou, Min Zhu, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2023.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/10264685" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_Breast.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Breast Fibroglandular Tissue Segmentation for Automated BPE Quantification with Iterative Cycle-consistent Semi-supervised Learning</div>
                <p>Jiadong Zhang, <strong>Zhiming Cui</strong>, Luping Zhou, Yiqun Sun, Zhenhui Li, Zaiyi Liu, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2023.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/10265133/" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_HCNet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">HC-Net: Hybrid Classification Network for Automatic Periodontal Disease Diagnosis</div>
                <p>Lanzhuju Mei, Yu Fang, <strong>Zhiming Cui</strong>, Ke Deng, Nizhuan Wang, Xuming He, Yiqiang Zhan, Xiang Zhou, Maurizio Tonetti<sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2023.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-031-43987-2_6" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_Multi-View.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Multi-View Vertebra Localization and Identification from CT Images</div>
                <p>Han Wu, Jiadong Zhang, Yu Fang, Zhentao Liu, Nizhuan Wang, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2023.</p>
                <p>[<a href="https://arxiv.org/abs/2307.12845" >paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/Multi-View-Vertebra-Localization-and-Identification-from-CT-Images">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ShanghaiTech-IMPACT/Multi-View-Vertebra-Localization-and-Identification-from-CT-Images"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_Rubust.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Robust Hybrid Learning for Automatic Teeth Segmentation and Labeling on 3D Dental Models</div>
                <p>Shaojie Zhuang, Guangshun Wei, <strong>Zhiming Cui</strong>, Yuanfeng Zhou<sup>+</sup>.</p>
                <p>IEEE Transactions on Multimedia (TMM), 2023.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/10169899" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_Dental.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Dental Anatomy Segmentation from Cone Beam CT Images</div>
                <p>Minhui Tan, Yu Fang, Lei Ma, Yu Zhang, <strong>Zhiming Cui</strong><sup>+</sup>, Dinggang Shen.</p>
                <p>International Symposium on Biomedical Imaging (ISBI), 2023.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/10230393/" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_Morphology.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Morphology and Mechanical Performance of Dental Crown Designed by 3D-DCGAN</div>
                <p>Hao Ding, <strong>Zhiming Cui</strong>, Ebrahim Maghami, Yanning Chen, Jukka Pekka Matinlinna, Edmond Ho Nang Pow, Alex Siu Lun Fok, Michael Francis Burrow, Wenping Wang, James Kit Hon Tsoi<sup>+</sup>.</p>
                <p>Dental Materials, 2023.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S0109564123000416" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2023_Hierarchical.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Hierarchical Organ-Aware Total-Body Standard-Dose PET Reconstruction From Low-Dose PET and CT Images</div>
                <p>Jiadong Zhang, <strong>Zhiming Cui</strong>, Caiwen Jiang, Shanshan Guo, Fei Gao, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Transactions on Neural Networks and Learning Systems (TNNLS), 2023.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/10121706" >paper</a>]</p>
            </div>
        </li>
</ul>

## 2022
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2022_BowelNet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">BowelNet: Joint Semantic-Geometric Ensemble Learning for Bowel Segmentation from Both Partially and Fully Labeled CT Images</div>
                <p>Chong Wang<sup>*</sup>, <strong>Zhiming Cui</strong><sup>*</sup>, Junwei Yang, Miaofei Han, Gustavo Carneiro, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2022.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/9966840" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2022_Grayscale.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Grayscale Self-adjusting Network with Weak Feature Enhancement for 3D Lumbar Anatomy Segmentation</div>
                <p>Jinhua Liu, <strong>Zhiming Cui</strong>, Christian Desrosiers, Shuyi Lu, Yuanfeng Zhou<sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2022.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S1361841522002092" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2022_Mapping.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Mapping in Cycles: Dual-Domain PET-CT Synthesis Framework with Cycle-Consistent Constraints</div>
                <p>Jiadong Zhang, <strong>Zhiming Cui</strong>, Caiwen Jiang, Jingyang Zhang, Fei Gao, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer-Assisted Intervention (MICCAI), 2022.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-031-16446-0_72" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2022_Curvature.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Curvature-Enhanced Implicit Function Network for High-quality Tooth Model Generation from CBCT Images</div>
                <p>Yu Fang, <strong>Zhiming Cui</strong>, Lei Ma, Lanzhuju Mei, Bojun Zhang, Yue Zhao, Zhihao Jiang, Yiqiang Zhan, Yongsheng Pan, Min Zhu, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer-Assisted Intervention (MICCAI), 2022.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-031-16443-9_22" >paper</a>]</p>
            </div>
        </li>
                <li class="publication-item">
            <img src="/assets/img/publications/2022_NC.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">A Fully Automatic AI System for Tooth and Alveolar Bone Segmentation from Cone-beam CT Images</div>
                <p><strong>Zhiming Cui</strong>, Yu Fang, Lanzhuju Mei, Bojun Zhang, Bo Yu, Jiameng Liu, Caiwen Jiang, Yuhang Sun, Lei Ma, Jiawei Huang, Yang Liu, Yue Zhao<sup>+</sup>, Chunfeng Lian<sup>+</sup>, Zhongxiang Ding<sup>+</sup>, Min Zhu<sup>+</sup>, and Dinggang Shen<sup>+</sup>.</p>
                <p>Nature Communications, 2022.</p>
                <p>[<a href="https://www.nature.com/articles/s41467-022-29637-2.pdf" >paper</a>] [<a href="https://github.com/ErdanC/Tooth-and-alveolar-bone-segmentation-from-CBCT">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/ErdanC/Tooth-and-alveolar-bone-segmentation-from-CBCT"></p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2022_Reconstruction.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Reconstruction of Standard-Dose PET from Low-Dose PET via Dual-Frequency Supervision and Global Aggregation Module</div>
                <p>Caiwen Jiang, Yongsheng Pan, <strong>Zhiming Cui</strong>, Dinggang Shen<sup>+</sup>.</p>
                <p>International Symposium on Biomedical Imaging (ISBI), 2022.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/9761694" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2022_Structure-Aware.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Structure-Aware Long Short-Term Memory Network for 3D Cephalometric Landmark Detection</div>
                <p>Runnan Chen, Yuexin Ma, Nenglun Chen, Lingjie Liu, <strong>Zhiming Cui</strong>, Yanhong Lin, Wenping Wang<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2022.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/9705609" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2022_Semantic.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Semantic Graph Attention with Explicit Anatomical Association Modeling for Tooth Segmentation from CBCT Images</div>
                <p>Pengcheng Li, Yang Liu, <strong>Zhiming Cui</strong>, Feng Yang, Yue Zhao<sup>+</sup>, Chunfeng Lian<sup>+</sup>, Chenqiang Gao.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2022.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/9785606" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2022_Dense.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Dense Representative Tooth Landmark/Axis Detection Network on 3D Model</div>
                <p>Guangshun Wei, <strong>Zhiming Cui</strong>, Jie Zhu, Lei Yang, Yuanfeng Zhou, Pradeep Singh, Min Gu, Wenping Wang<sup>+</sup>.</p>
                <p>Computer Aided Geometric Design (CAGD), 2022.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S0167839622000139" >paper</a>]</p>
            </div>
        </li>

</ul>

## 2021
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2021_Self.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Self-Attention Implicit Function Networks for 3D Dental Data Completion</div>
                <p>Yuhan Ping, Guodong Wei, Lei Yang, <strong>Zhiming Cui</strong>, Wenping Wang<sup>+</sup>.</p>
                <p>Computer Aided Geometric Design (CAGD), 2021.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S0167839621000716" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_Domain.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Domain Generalization for Mammography Detection via Multi-style and Multi-view Contrastive Learning</div>
                <p>Zheren Li<sup>*</sup>, <strong>Zhiming Cui</strong><sup>*</sup>, Sheng Wang, Yuji Qi, Xi Ouyang, Qitian Chen, Yuezhi Yang, Zhong Xue, Dinggang Shen, Jie-Zhi Cheng<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2021.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-87234-2_10" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_Motion.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Motion Correction for Liver DCE-MRI with Time-Intensity Curve Constraint</div>
                <p>Yuhang Sun, Dongming Wei, <strong>Zhiming Cui</strong>, Yujia Zhou, Caiwen Jiang, Jiameng Liu, Qianjin Feng, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2021.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-87234-2_69" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_Confidence-Aware.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Confidence-aware Cascaded Network for Fetal Brain Segmentation on MR Images</div>
                <p>Xukun Zhang<sup>*</sup>, <strong>Zhiming Cui</strong><sup>*</sup>, Jie Wei, Jingjiao Lou, Changan Chen, Wenxin Hu, He Zhang, Tao Zhou, Feng Shi, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2021.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-87199-4_55" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_VertNet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">VertNet: Accurate Vertebra Localization and Identification Network from CT Images</div>
                <p><strong>Zhiming Cui</strong>, Changjian Li, Lei Yang, Chunfeng Lian, Feng Shi, Wenping Wang, Dijia Wu, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2021.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-87240-3_27" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_Consistent.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Consistent Segmentation of Longitudinal Brain MR Images with Spatio-Temporal Constrained Networks</div>
                <p>Jie Wei, Feng Shi, <strong>Zhiming Cui</strong>, Yongsheng Pan, Yong Xia, Dinggang Shen<sup>+</sup>.</p>
                <p>International Conference on Medical Image Computing and Computer Assisted Intervention (MICCAI), 2021.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-87193-2_9" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_Structure-Driven.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Structure-Driven Unsupervised Domain Adaptation for Cross-Modality Cardiac Segmentation</div>
                <p><strong>Zhiming Cui</strong>, Changjian Li, Nenglun Chen, Guodong Wei, Runnan Chen, Lei Yang, Dinggang Shen, Wenping Wang<sup>+</sup>.</p>
                <p>IEEE Transactions on Medical Imaging (TMI), 2021.</p>
                <p>[<a href="https://ieeexplore.ieee.org/abstract/document/9463875" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_Hierarchical.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Hierarchical Morphology-Guided Tooth Instance Segmentation from CBCT Images</div>
                <p><strong>Zhiming Cui</strong>, Bojun Zhang, Chunfeng Lian, Changjian Li, Lei Yang, Min Zhu, Wenping Wang, Dinggang Shen.</p>
                <p>Information Processing in Medical Imaging (IPMI), 2021. <span style="color: red;">oral</span></p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-78191-0_12" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2021_TSGCNet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">TSGCNet: Discriminative Geometric Feature Learning with Two-Stream Graph Convolutional Network for 3D Dental Model Segmentation</div>
                <p>Lingming Zhang, Yue Zhao, Deyu Meng, <strong>Zhiming Cui</strong>, Chenqiang Gao, Chunfeng Lian, Dinggang Shen<sup>+</sup>.</p>
                <p>IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2021.</p>
                <p>[<a href="http://openaccess.thecvf.com/content/CVPR2021/html/Zhang_TSGCNet_Discriminative_Geometric_Feature_Learning_With_Two-Stream_Graph_Convolutional_Network_CVPR_2021_paper.html" >paper</a>]</p>
            </div>
        </li>
</ul>

## 2020
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2020_TSegNet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">TSegNet: An Efficient and Accurate Tooth Segmentation Network on 3D Dental Model</div>
                <p><strong>Zhiming Cui</strong>, Changjian Li, Nenglun Chen, Guodong Wei, Runnan Chen, Yuanfeng Zhou, Dinggang Shen, Wenping Wang<sup>+</sup>.</p>
                <p>Medical Image Analysis (MedIA), 2020.</p>
                <p>[<a href="https://www.sciencedirect.com/science/article/pii/S1361841520303133" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2020_TANet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">TANet: Towards Fully Automatic Tooth Arrangement</div>
                <p>Guodong Wei, <strong>Zhiming Cui</strong>, Yumeng Liu, Nenglun Chen, Runnan Chen, Guiqing Li, Wenping Wang<sup>+</sup>.</p>
                <p>European Conference on Computer Vision (ECCV), 2020.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-58555-6_29" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2020_Mapping.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Mapping in a Cycle: Sinkhorn Regularized Unsupervised Learning for Point Cloud Shapes</div>
                <p>Lei Yang, Wenxi Liu, <strong>Zhiming Cui</strong>, Nenglun Chen, Wenping Wang<sup>+</sup>.</p>
                <p>European Conference on Computer Vision (ECCV), 2020.</p>
                <p>[<a href="https://link.springer.com/chapter/10.1007/978-3-030-58607-2_27" >paper</a>]</p>
            </div>
        </li>
        <li class="publication-item">
            <img src="/assets/img/publications/2020_Unsupervised.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">Unsupervised Learning of Intrinsic Structural Representation Points</div>
                <p>Nenglun Chen, Lingjie Liu, <strong>Zhiming Cui</strong>, Runnan Chen, Changhe Tu, Wenping Wang<sup>+</sup>.</p>
                <p>IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2020.</p>
                <p>[<a href="https://openaccess.thecvf.com/content_CVPR_2020/html/Chen_Unsupervised_Learning_of_Intrinsic_Structural_Representation_Points_CVPR_2020_paper.html" >paper</a>] [<a href="https://github.com/NolenChen/3DStructurePoints">code</a>] <img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/NolenChen/3DStructurePoints"></p>
            </div>
        </li>
</ul>

## 2019
<ul class="publications">
        <li class="publication-item">
            <img src="/assets/img/publications/2019_ToothNet.png" class="publication-img" loading="lazy" alt="">
            <div class="publication-content">
                <div class="title">ToothNet: Automatic Tooth Instance Segmentation and Identification from Cone Beam CT Images</div>
                <p><strong>Zhiming Cui</strong>, Changjian Li, Wenping Wang<sup>+</sup>.</p>
                <p>IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2019.</p>
                <p>[<a href="https://openaccess.thecvf.com/content_CVPR_2019/html/Cui_ToothNet_Automatic_Tooth_Instance_Segmentation_and_Identification_From_Cone_Beam_CVPR_2019_paper.html" >paper</a>]</p>
            </div>
        </li>
</ul>
