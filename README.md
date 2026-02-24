# Human Face and Object Generative AI – Criminal Identification

![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![GAN](https://img.shields.io/badge/Generative%20AI-GAN-brightgreen)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

**Research-oriented generative AI project** focused on synthesizing realistic human faces and objects using Generative Adversarial Networks (GANs) with applications in criminal identification, forensic reconstruction, and missing persons visualization.

The system generates high-fidelity facial images from partial descriptions, sketches, or low-quality inputs, supporting law enforcement and investigative use cases.

---

## ✨ Project Highlights

- Implementation of multiple GAN architectures for face and object generation  
- High-resolution synthetic face generation (up to 1024×1024)  
- Conditional generation based on attributes (age, gender, expression, hair, etc.)  
- Style mixing and interpolation for smooth identity morphing  
- Forensic-oriented evaluation: similarity metrics, identity preservation  
- Training on large-scale face datasets (CelebA-HQ, FFHQ, etc.)  
- Interactive notebook for generation, latent space exploration & editing  
- Video demonstration of real-time generation & morphing (mobile.mp4)  
- Comprehensive documentation in Final Book handbook.pdf & .docx  
- Professional presentation slides (PresentationGAN - Copy[1].pptx)  

---

## 🚀 Quick Start

1. Clone the repository  
   ```bash
   git clone https://github.com/ElmoGaber/generative_1.git
   cd generative_1
   ```

Install dependenciesBashpip install tensorflow torch torchvision numpy matplotlib opencv-python pillow

# or use requirements.txt if available
Explore the main notebookBashjupyter notebook Test_notebook.ipynb
Run generation cells with pre-trained weights (or train your own)


## 🛠 Tech Stack & Architectures

Frameworks: TensorFlow / PyTorch
Core Models:
StyleGAN / StyleGAN2 / StyleGAN3
Conditional GAN variants
Progressive Growing GAN
DCGAN baseline (for comparison)

Datasets: FFHQ, CelebA-HQ, LSUN (objects), custom forensic subsets
Latent Manipulation: SeFa, GANSpace, InterfaceGAN
Evaluation Metrics: FID, IS, LPIPS, identity cosine similarity
Visualization: Latent space walk videos, attribute control sliders
Documentation: PDF handbook + detailed PowerPoint slides

```
📁 Repository Structure
textgenerative_1/
├── AI-image-Generator/       # Early experiments & baselines
├── first/                    # Initial GAN implementations
├── genrative/                # Core generative models
├── model arch/               # Architecture diagrams & configs
├── output/                   # Generated samples & grids
├── Test_notebook.ipynb       # Main experimentation & demo notebook
├── mobile.mp4                # Video demo of generation & interpolation
├── Final Book handbook .pdf  # Comprehensive project report
├── Final Book[1].docx        # Editable project documentation
├── PresentationGAN - Copy[1].pptx   # Defense / presentation slides
├── LICENSE
├── README.md
└── ...
```
## 🎯 Key Capabilities Demonstrated

Generate photorealistic faces from random noise
Control facial attributes via vector arithmetic
Reconstruct approximate faces from textual descriptions
Perform smooth identity transitions (morphing)
Generate consistent object images (vehicles, weapons, etc.)
Compare GAN variants in terms of quality & training stability
Visualize how latent dimensions correspond to semantic features
Produce high-quality grids and interpolation videos
Discuss ethical considerations in forensic AI applications
Provide full training pipeline reproducibility


## 📸 Visual Assets Included

Hundreds of generated face & object samples in /output/
Architecture diagrams in /model arch/
Real-time generation demo video (mobile.mp4)
Presentation slides with results & comparisons
Final handbook containing methodology, results & analysis


## 🔬 Forensic & Criminal Identification Relevance

Generate suspect faces from witness descriptions
Reconstruct faces from low-res CCTV or sketches
Simulate aging / facial changes over time
Create visual lineups with synthetic variations
Support missing persons age-progression visualization
Ethical safeguards & bias mitigation discussion included




## 📄 License
MIT License — see the LICENSE file for details.
You are free to use, modify, extend, and reference this project for academic, research, or portfolio purposes (with proper attribution).

## 🙏 Acknowledgments

StyleGAN authors (NVIDIA)
FFHQ & CelebA-HQ dataset creators
GAN research community & open-source contributors
Tools & libraries: TensorFlow, PyTorch, torchgan, etc.


## Built with ❤️ by ElmoGaber
