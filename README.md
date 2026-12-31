# GTMVC

[Hao Wei](https://scholar.google.com.hk/citations?user=hhNFVW0AAAAJ&hl=zh-CN), Yanhui Zhou, Xinyue Zhang, Chenyang Ge.

#### 🔥🔥🔥 News

- **2026-12-31:** Our paper is accepted by Journal of Visual Communication and Image Representation.
- **2026-01-30:** This repo is released.

## 🔗 Contents

- [x] [Datasets](#Datasets)
- [X] [Installation](#Installation) 
- [ ] [Models](#Models)
- [ ] [Train and Test](#TrainAndTest)
- [x] [Results](#Results)
- [ ] [Citation](#Citation)
- [x] [Acknowledgements](#Acknowledgements)

## <a name="datasets"></a>📊 Datasets
We train the GTMVC on the [REDS](https://seungjunnah.github.io/Datasets/reds.html) and [Vimeo-90k](https://toflow.csail.mit.edu/) datasets and evaluate it on the [REDS4](https://seungjunnah.github.io/Datasets/reds.html), [UVG](https://ultravideo.fi/dataset.html) and [MCL-JCV](https://mcl.usc.edu/mcl-jcv-dataset/) datasets. **You can refer to [LMDB](https://github.com/xinntao/EDVR/blob/master/docs/DatasetPreparation.md#Video-Super-Resolution), which could accelerate the IO and decompression speed during training.**

## <a name="installation"></a>:wrench:Installation
- Create and activate your environment
  - `conda create -n your_env_name python=3.10.13`
  - `conda activate your_env_name`
- Install torch2.1.1+cu118
  - `pip install torch==2.1.1 torchvision==0.16.1 torchaudio==2.1.1 --index-url https://download.pytorch.org/whl/cu118`
- Install compressai
  - `pip install compressai`
- Requirements
  - `pip install tensorboard scipy opencv-python timm numpy lmdb`
- Install ``causal_conv1d`` and ``mamba``
  - `pip install https://github.com/Dao-AILab/causal-conv1d/releases/download/v1.1.3.post1/causal_conv1d-1.1.3.post1+cu118torch2.1cxx11abiFALSE-cp310-cp310-linux_x86_64.whl`
  - `pip install https://github.com/state-spaces/mamba/releases/download/v1.1.1/mamba_ssm-1.1.1+cu118torch2.1cxx11abiFALSE-cp310-cp310-linux_x86_64.whl`

## <a name='results'></a> 🔎 Results
<details>
<summary>&ensp;Quantitative Comparisons (click to expand) </summary>
<p align="center">
<img src="./assets/quan_com1.png" >
</p>
</details>

<details>
<summary>&ensp;Visual Comparisons (click to expand) </summary>
<p align="center">
<img src="./assets/qua_com1.png" >
</p>
</details>

## <a name="acknowledgements"></a>💡 Acknowledgements
Some codes are brought from [BasicSR](https://github.com/XPixelGroup/BasicSR), [DEA-Net](https://github.com/cecret3350/DEA-Net), and [VMamba](https://github.com/MzeroMiko/VMamba). Thanks for their excellent works.
