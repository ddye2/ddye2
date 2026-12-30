<div align="center">

# HAO DING

**西南交通大学学生 · 遥感建筑提取 × 深度学习 × Web 全栈**

**Student @ SWJTU · Remote Sensing Building Extraction × Deep Learning × Full-Stack Web**

</div>

## 👋 关于我 | About

西南交通大学在读学生，研究方向是基于深度学习的遥感图像建筑提取。也喜欢把模型做成能直接用的 Web 应用——从浏览器间的屏幕共享，到上传即可推理的模型演示站。

Student at Southwest Jiaotong University (SWJTU), working on deep-learning-based building extraction from remote sensing imagery. I also enjoy turning models into usable web apps — from browser-to-browser screen sharing to upload-and-infer demos.

## 🛠 技术栈 | Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?logo=webrtc&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

- **深度学习 | Deep Learning** — PyTorch · 语义分割 (U-Net / DPT) · DINOv3 · 损失函数设计 (BCE + Dice + Boundary)
- **Web 开发 | Web** — 原生 JavaScript · Node.js · WebRTC / MSE / SSE · FastAPI

## 🚀 精选项目 | Featured Projects

### [ddye · DINOv3 建筑提取 | Building Extraction](https://github.com/ddye2/ddye)
`Python` `PyTorch`

基于 DINOv3 的遥感建筑分割代码库：训练与验证、滑窗推理、WHU 风格数据集，以及 Linear / CNN / DPT / U-Net / HR-DPT 多种解码头。

A clean DINOv3-based codebase for building extraction from remote sensing imagery — training, sliding-window inference, WHU-style datasets, and multiple decoder heads.

### [Peek · 浏览器屏幕共享与远程控制 | Screen Sharing & Remote Control](https://github.com/ddye2/dd_Screensharing)
`JavaScript` `Node.js` `WebRTC`

WebRTC P2P 优先、打洞失败自动降级到 HTTPS 中继（稳态约 0.5s 延迟）；观众经主播批准后可远程操作电脑，服务端零依赖。

Browser-to-browser screen sharing — WebRTC P2P first with automatic HTTPS-relay fallback (≈0.5s latency), plus host-approved remote control on a zero-dependency Node server.

### [DD Lab · 模型演示画廊 | Model Demo Gallery](https://github.com/ddye2/dd_seg_demo)
`JavaScript` `Node.js` `FastAPI`

云端画廊 + 本机 GPU 推理：访客上传图片，请求经隧道转发到本机 FastAPI 推理服务并实时返回结果；新增模型只需在注册表里加一项。

Cloud gallery with local GPU inference — visitor uploads are forwarded through a tunnel to a local FastAPI inference service; adding a model only takes one registry entry.

## 🌱 目前 | Currently

深入研究 DINOv3 在遥感建筑提取中的应用，同时持续迭代 Peek 与 DD Lab。

Digging deeper into DINOv3 for remote sensing building extraction, while iterating on Peek and DD Lab.
