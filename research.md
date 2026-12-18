---
layout: page
title: Research
share-description: "Research at the IMPACT Lab, ShanghaiTech University: digital dentistry, medical image computing, reconstruction and generation, and brain-computer interface (BCI), with representative publications."
---

<style>
    .research-section {
        margin-bottom: 40px;
        padding: 30px;
        background-color: #ffffff;
        border-radius: 15px;
        box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
        scroll-margin-top: 80px;
    }
    .research-section h2 {
        font-size: 1.9em;
        color: #2c3e50;
        margin: 0 0 20px;
        border-bottom: 3px solid #2c3e50;
        padding-bottom: 12px;
    }
    .research-section > p {
        font-size: 1.08em;
        line-height: 1.75;
        color: #34495e;
    }
    .research-section a {
        color: #1a6bd4;
        text-decoration: none;
    }
    .research-section a:hover {
        color: #0f3d73;
        text-decoration: underline;
    }
    .rep-grid {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 16px;
        margin: 18px 0 6px;
    }
    .rep-grid-2 {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
    .rep-card {
        border: 1px solid #e5e9ee;
        border-radius: 10px;
        background: #ffffff;
        overflow: hidden;
        display: flex;
        flex-direction: column;
        transition: box-shadow 0.25s ease, transform 0.25s ease;
    }
    .rep-card:hover {
        transform: translateY(-3px);
        box-shadow: 0 6px 14px rgba(0, 0, 0, 0.12);
    }
    .rep-card img {
        width: 100%;
        height: 140px;
        object-fit: contain;
        background: #f8f9fa;
        padding: 8px;
    }
    .rep-info {
        padding: 12px 14px 14px;
        display: flex;
        flex-direction: column;
        gap: 6px;
        flex: 1;
    }
    .rep-title {
        font-size: 0.93em;
        font-weight: 600;
        line-height: 1.4;
        color: #24292e;
    }
    .rep-title a {
        color: inherit;
    }
    .rep-venue {
        font-size: 0.85em;
        color: #586069;
        margin-top: auto;
    }
    .rep-links {
        font-size: 0.85em;
    }
    .rep-more {
        font-size: 0.98em;
        color: #586069;
        margin: 14px 0 0;
    }
    @media (max-width: 768px) {
        .research-section {
            padding: 22px 18px;
        }
        .rep-grid,
        .rep-grid-2 {
            grid-template-columns: 1fr;
        }
        .rep-card img {
            height: 160px;
        }
    }
</style>

<div class="research-section" id="digital-dentistry">
    <h2>Digital Dentistry</h2>
    <p>We build full-stack AI for digital dentistry: tooth and alveolar bone segmentation from CBCT, clinical knowledge-informed tooth alignment for orthodontic planning, automated 3D dental crown restoration, 3D teeth reconstruction from intra-oral photographs, and automated diagnosis of periodontal disease and dental caries. This line of work is carried out with close clinical collaborators and has produced several open benchmarks — CBCT segmentation, cephalometric landmarks (CephAdoAdu), tooth alignment, and caries detection (DVCT) — released on our <a href="/dataset/">Dataset</a> page.</p>
    <div class="rep-grid">
        <div class="rep-card">
            <img src="/assets/img/publications/2026_DentalGEN.png" alt="DentalGEN controllable generative AI framework for automated dental crown restoration" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://www.nature.com/articles/s41746-026-03236-7">DentalGEN: A Large-scale Controllable Generative AI Framework for Automated Dental Crown Restoration</a></div>
                <div class="rep-venue">npj Digital Medicine, 2026</div>
                <div class="rep-links">[<a href="https://www.nature.com/articles/s41746-026-03236-7">paper</a>]</div>
            </div>
        </div>
        <div class="rep-card">
            <img src="/assets/img/publications/2025_CRM.png" alt="PerioAI digital periodontal diagnosis system" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://www.sciencedirect.com/science/article/pii/S2666379125002599">PerioAI: A Digital System for Periodontal Disease Diagnosis from an Intra-oral Scan and Cone-beam CT Image</a></div>
                <div class="rep-venue">Cell Reports Medicine, 2025</div>
                <div class="rep-links">[<a href="https://www.sciencedirect.com/science/article/pii/S2666379125002599">paper</a>]</div>
            </div>
        </div>
        <div class="rep-card">
            <img src="/assets/img/publications/2022_NC.png" alt="Fully automatic tooth and alveolar bone segmentation system" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://www.nature.com/articles/s41467-022-29637-2.pdf">A Fully Automatic AI System for Tooth and Alveolar Bone Segmentation from Cone-beam CT Images</a></div>
                <div class="rep-venue">Nature Communications, 2022</div>
                <div class="rep-links">[<a href="https://www.nature.com/articles/s41467-022-29637-2.pdf">paper</a>] [<a href="https://github.com/ErdanC/Tooth-and-alveolar-bone-segmentation-from-CBCT">code</a>]</div>
            </div>
        </div>
    </div>
    <p class="rep-more">More in <a href="/publications/">Publications</a> · Open benchmarks in <a href="/dataset/">Dataset</a>.</p>
</div>

<div class="research-section" id="medical-image-computing-reconstruction-generation">
    <h2>Medical Image Computing, Reconstruction &amp; Generation</h2>
    <p>We develop learning-based methods spanning medical image computing, reconstruction, and 3D generation. In computing, we focus on segmentation, landmark detection, and video tracking across CT, CBCT, MRI, ultrasound, and X-ray images — emphasizing label efficiency and robustness via semi-supervised, cross-domain, and prototype-based learning. In reconstruction, we recover high-quality 3D and 4D anatomy from sparse-view, low-dose, or artifact-corrupted CBCT, DSA, and PET/CT acquisitions using implicit neural representations and radiative Gaussian splatting. In generation, we build 3D diffusion and implicit triplane/flow models for controllable, high-fidelity medical image synthesis and surgical planning.</p>
    <div class="rep-grid">
        <div class="rep-card">
            <img src="/assets/img/publications/2026_CeLDA_plus.png" alt="CeLDA+ cephalometric landmark detection framework" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://www.sciencedirect.com/science/article/pii/S1361841526003993">CeLDA+: Prototypical Learning for Age-Robust Cephalometric Landmark Detection</a></div>
                <div class="rep-venue">MedIA, 2026</div>
                <div class="rep-links">[<a href="https://www.sciencedirect.com/science/article/pii/S1361841526003993">paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/CeLDA_plus">code</a>]</div>
            </div>
        </div>
        <div class="rep-card">
            <img src="/assets/img/publications/2026_VPAL.png" alt="Vessel probability guided attenuation learning for DSA reconstruction" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://www.sciencedirect.com/science/article/pii/S136184152600157X?via=ihub">3D Vessel Reconstruction from Sparse-View Dynamic DSA Images via Vessel Probability Guided Attenuation Learning</a></div>
                <div class="rep-venue">MedIA, 2026</div>
                <div class="rep-links">[<a href="https://www.sciencedirect.com/science/article/pii/S136184152600157X?via=ihub">paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/VPAL">code</a>]</div>
            </div>
        </div>
        <div class="rep-card">
            <img src="/assets/img/publications/2024_3DMedDiffusion.png" alt="3D MedDiffusion medical image generation" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://doi.org/10.1109/TMI.2025.3585372">3D MedDiffusion: A 3D Medical Diffusion Model for Controllable and High-quality Medical Image Generation</a></div>
                <div class="rep-venue">IEEE TMI, 2025</div>
                <div class="rep-links">[<a href="https://doi.org/10.1109/TMI.2025.3585372">paper</a>] [<a href="https://github.com/ShanghaiTech-IMPACT/3D-MedDiffusion/">code</a>]</div>
            </div>
        </div>
    </div>
    <p class="rep-more">More in <a href="/publications/">Publications</a>.</p>
</div>

<div class="research-section" id="brain-computer-interface">
    <h2>Brain-Computer Interface (BCI)</h2>
    <p>We investigate machine learning and foundation models for brain-computer interfaces (BCI) and computational neuroimaging, focusing on invariance-oriented pre-training for broad-spectrum EEG representation learning and cross-modality fMRI–EEG knowledge transfer. Our methods bridge multiscale spatial brain network organization with multiband electrophysiological dynamics to enable robust single-modality decoding across signal-level, brain-state, and brain-health tasks, including multicenter neurological disorder and Alzheimer's disease diagnosis.</p>
    <div class="rep-grid rep-grid-2">
        <div class="rep-card">
            <img src="/assets/img/publications/2026_EEG_FM.png" alt="Invariance-oriented EEG foundation model overview" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://arxiv.org/abs/2608.24597">Taming Foundation Model with Invariance-Oriented Pre-Training for Broad-Spectrum EEG Analysis Across Signal-Level, Brain-State, and Brain-Health Tasks</a></div>
                <div class="rep-venue">arXiv, 2026</div>
                <div class="rep-links">[<a href="https://arxiv.org/abs/2608.24597">arXiv</a>]</div>
            </div>
        </div>
        <div class="rep-card">
            <img src="/assets/img/publications/2026_FE_KTNet.png" alt="FE-KTNet cross-modality fMRI-EEG knowledge transfer framework" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://doi.org/10.1109/TMI.2026.3754829">Cross-modality Knowledge Transfer Between fMRI and EEG for Improved Single-modality Alzheimer's Disease Diagnosis</a></div>
                <div class="rep-venue">IEEE TMI, 2026</div>
                <div class="rep-links">[<a href="https://doi.org/10.1109/TMI.2026.3754829">paper</a>] [<a href="https://github.com/yizhixiaolinya/Code-TMI2026_fMRI-EEG">code</a>]</div>
            </div>
        </div>
        <div class="rep-card">
            <img src="/assets/img/publications/2026_CMD_AD.png" alt="CMD-AD cross-modality distillation from fMRI-EEG overview" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://doi.org/10.1007/978-3-032-38098-2_17">CMD-AD: Cross-Modality Distillation from fMRI-EEG for Single-Modality Alzheimer's Disease Diagnosis</a></div>
                <div class="rep-venue">MICCAI, 2026</div>
                <div class="rep-links">[<a href="https://doi.org/10.1007/978-3-032-38098-2_17">paper</a>] [<a href="https://github.com/yizhixiaolinya/Code-TMI2026_fMRI-EEG">code</a>]</div>
            </div>
        </div>
        <div class="rep-card">
            <img src="/assets/img/publications/2026_Bridging_EEG_fMRI.png" alt="Bridging EEG to fMRI semi-supervised functional connectivity translation framework" loading="lazy">
            <div class="rep-info">
                <div class="rep-title"><a href="https://doi.org/10.1007/978-3-032-38239-9_12">Bridging EEG to fMRI: Semi-supervised Functional Connectivity Translation via Latent Alignment</a></div>
                <div class="rep-venue">MICCAI, 2026</div>
                <div class="rep-links">[<a href="https://doi.org/10.1007/978-3-032-38239-9_12">paper</a>]</div>
            </div>
        </div>
    </div>
    <p class="rep-more">More in <a href="/publications/">Publications</a>.</p>
</div>
