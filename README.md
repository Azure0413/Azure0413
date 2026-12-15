# Kuan-Yen (Eric) Chen

[Portfolio](https://azure0413.github.io/Resume/) · [LinkedIn](https://www.linkedin.com/in/azure0413) · [Email](mailto:ericchen4411@gmail.com) · Taipei, Taiwan

I work on computer vision and machine learning. I earned my M.S. in Computer Science and Information Engineering at National Cheng Kung University (NCKU) in July 2026.

As an undergraduate, I used electronic toll data to study highway crashes in Taiwan. For my master’s thesis, I asked whether restoring a compressed image also makes it easier for a model to recognize what’s in it.

## FDIR · Master’s thesis

[Flow-Guided Efficient Dual-Stage Image Restoration Balancing Fidelity and Human-to-Machine Preference for Lossy Compression](https://azure0413.github.io/Resume/#thesis)

I developed **FDIR** to restore images after lossy compression. A single flow step recovers the structure of the scene. A second network compares that estimate with the compressed image and corrects the pixels directly.

I trained FDIR on 3,450 images and evaluated it on pixel fidelity, perceptual similarity, and three downstream tasks across 12 vision models.

| DIV2K-Val · JPEG quality factor 5 | JPEG | FDIR |
| --- | ---: | ---: |
| PSNR (dB) ↑ | 24.20 | **26.56** |
| SSIM ↑ | 0.682 | **0.761** |
| LPIPS ↓ | 0.446 | **0.317** |

The downstream results depended on the task. At quality factor 20, COCO detection improved from 44.87 to 52.36 mAP. At quality factor 30, ImageNet retrieval accuracy fell slightly, from 74.89% to 74.78%. That distinction is why I evaluated what models could recognize alongside how closely the restored images matched the originals.

[Compare the images and explore the results](https://azure0413.github.io/Resume/#thesis)

## Selected projects

| Project | What I worked on |
| --- | --- |
| [GenDB](https://genaistars.org.tw/award/hackathon/15) | Fine-tuned Llama 3 with LoRA and ORPO to turn natural language into SQL. Our team won the **Grand Prize at NSTC GenAI Stars** in 2024. |
| [Dialysis risk monitoring](https://github.com/Azure0413-project/IDH) | Worked with NCKU Hospital’s nephrology team on a sequence model and a Django dashboard for predicting low blood pressure during dialysis. |
| [Global motion compensation](https://github.com/Azure0413/computer-vision-112-NTU) | Ranked **first** in the NTU × MediaTek computer vision challenge by filtering and refining candidate transformations for video compression. |
| [Visual restaurant search](https://github.com/Azure0413-project/IIR_Project_0) | Combined query rewriting, image generation, and visual similarity search to find restaurants from a description of a meal. |
| [Hand fracture detection](https://github.com/Azure0413/NCKU_Image_Processing) | Used YOLOv8 with rotated bounding boxes to locate fractures in hand X-rays. |

## Papers

- [The Self-Correction Illusion: Role Relabeling Gates Explicit Error Flagging in Large Language Models](https://arxiv.org/abs/2606.05976)  
  **Kuan-Yen Chen**, Fang-Yi Su, Shih-Yen Lin, Bao Li, and Jung-Hsien Chiang. *arXiv preprint*, 2026.
- [Predicting Accident Severity on Taiwan Highways Using Machine Learning and Electronic Toll Collection (ETC) Data](https://doi.org/10.1155/atr/8468192)  
  P. C. Lin, **K. Y. Chen**, and J. Wang. *Journal of Advanced Transportation*, 2025, article 8468192.

## Experience

- **Taiwan Mobile** · IT Intern · Jul–Oct 2023  
  Developed platform components with Spring Boot, MongoDB, and Drools. Also worked on database design and enterprise search.
- **KDAN Mobile** · Data Analysis Intern · Apr–Jun 2022  
  Used XGBoost and SVMs to predict which readers would unsubscribe. Analyzed email subject lines with BERT.

## Education

- **National Cheng Kung University** · M.S. in Computer Science and Information Engineering · 2024–2026  
  IIR Lab, advised by Prof. Jung-Hsien Chiang
- **National Taiwan University** · Graduate coursework in Civil Engineering · 2023–2024  
  GPA 4.09/4.30
- **National Cheng Kung University** · B.S. in Transportation and Communication Management Science · 2019–2023  
  Fifth in class · GPA 3.96 · NSTC undergraduate research grant

## Tools I use

- **Machine learning** · Python, PyTorch, TensorFlow, scikit-learn, OpenCV
- **Applications** · Java, JavaScript, SQL, Django, Flask, Spring Boot, React, Node.js
- **Systems** · C++, Verilog, Linux, Git, Docker, Vivado
