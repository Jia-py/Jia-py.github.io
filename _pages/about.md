---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am now a fourth-year PhD candidate at [AML Lab](https://aml-cityu.github.io/) City University of Hong Kong supervised by [Prof. Xiangyu Zhao](https://zhaoxyai.github.io/). 
<!-- Currently, I am a visiting PhD student at Nanyang Technological University (NTU), working with [Prof. Dacheng Tao](https://dr.ntu.edu.sg/entities/person/Tao-Dacheng). Previously, I was a visiting PhD student at UW–Madison, working with [Prof. Sharon Li](https://pages.cs.wisc.edu/~sharonli/).  -->
I was a visiting PhD student at Nanyang Technological University (NTU) with [Prof. Dacheng Tao](https://dr.ntu.edu.sg/entities/person/Tao-Dacheng) in 2026, and at University of Wisconsin - Madison (UW–Madison) with [Prof. Sharon Li](https://pages.cs.wisc.edu/~sharonli/) in 2025.
Before that, I graduated from Zhejiang University (ZJU) with a bachelor's degree in Geographic Information Science and from The University of Hong Kong (HKU) with a master's degree in Computer Science. My research interest includes Large Language Models, Information Retrieval, Agent, and GeoAI. 
<!-- <a href='https://scholar.google.com/citations?user=htpkMJcAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a> -->

# News

<style>
  .scrollable {
    max-height: 240px; /* 设置最大高度 */
    overflow-y: scroll; /* 设置垂直滚动条 */
  }
</style>

<!-- <font color="red></font>
<a href=""></a> -->

<div class="scrollable">
  <ul>
    <li><strong>2026.12</strong>: Qoder Decision 1 achieved 🥇first place on JevBench! Post: [<a href="https://mp.weixin.qq.com/s/r1WTj8w3usMFVzgEKu8kdA" target="_blank" rel="noopener">CN</a>] / [<a href="https://www.alibabacloud.com/blog/qoders-in-house-decision-model-tops-the-jevbench-composite-leaderboard_603934" target="_blank" rel="noopener">EN</a>]</li>
    <li><strong>2026.12</strong>: Our paper ReMind and MUSE-Bench are accepted to <b>ICLR'27</b>!</li>
    <li><strong>2026.12</strong>: One paper is accepted to <b>AAAI'27</b>, congrats to Jiancheng!</li>
    <li><strong>2026.11</strong>: GloRank won the <span class="text-red">🥇Best Student Full Research Paper Award</span> at <b>CIKM'26</b>.</li>
    <li><strong>2026.11</strong>: I'm honored to have been selected as a <span class="text-red">2026 IEEE BigData Rising Star</span>.</li>
    <li><strong>2026.11</strong>: Our survey on generative recommendation is accepted to <b>TKDE</b>, congrats to Xiaopeng!</li>
    <li><strong>2026.10</strong>: I will serve as the AC in <b>WWW'27</b>.</li>
    <li><strong>2026.10</strong>: I successfully defended my PhD thesis!</li>
    <li><strong>2026.09</strong>: Four papers are accepted to <b>NeurIPS'26</b>, including GeoRouter and UniRank, congrats to Yi!</li>
    <li><strong>2026.09</strong>: I'm honored to received the Research Tuition Scholarship (RTS) and Outstanding Academic Performance Award (OAPA) granted by CityU HK.</li>
    <li><strong>2026.08</strong>: One paper is accepted to <b>EMNLP'26</b>, congrats to Jiancheng.</li>
    <li><strong>2026.08</strong>: Three papers are accepted to <b>CIKM'26</b>, including GloRank, congrats to Jiancheng and Bowen!</li>
    <li><strong>2026.07</strong>: I'm honored to receive the <b>Goertek Scholarship</b>, awarded to <b>11 students university-wide</b>!</li>
    <li><strong>2026.04</strong>: I'm glad to receive the <b>SIGIR'26 Student Travel Grant</b>!</li>
    <li><strong>2026.04</strong>: Six papers are accepted to <b>ACL'26</b>, including GeoArena, congrats to Sheng, Jingyu, Yimin, Xiaopeng, and Derong!</li>
    <li><strong>2026.04</strong>: Three papers are accepted to <b>SIGIR'26</b>, congrats to Derong, Xiaopeng, and Ziwei!</li>
    <li><strong>2026.04</strong>: Our tutorial on Personalized RAG and Agent is accepted to <b>SIGIR'26</b>!</li>
    <li><strong>2026.01</strong>: Two papers are accepted to <b>ICLR'26</b>, congrats to Yingyi and Derong!</li>
    <li><strong>2026.01</strong>: Two papers are accepted to <b>WWW'26</b>, congrats to Xiaopeng and Wenlin!</li>
    <li><strong>2025.12</strong>: Our Survey on Personalized RAG and Agent is accepted to <b>TOIS'26</b>, congrats to Xiaopeng!</li>
    <li><strong>2025.11</strong>: One paper is accepeted to <b>KDD'26</b>, congrats to Wenlin!</li>
    <li><strong>2025.11</strong>: Four papers are accepted to <b>AAAI'26</b>, congrats to Yingyi, Yuxuan, Maolin, and Dayan!</li>
    <li><strong>2025.09</strong>: Our paper GeoRanker and ReasonRAG are accepted to <b>NeurIPS'25</b>!</li>
    <li><strong>2025.08</strong>: I'm honored to received the Outstanding Academic Performance Award (OAPA) granted by CityU HK.</li>
    <li><strong>2025.08</strong>: Our paper SELF, Scenario-Wise Rec Benchmark, and UserIP-Tuning have been accepted to CIKM'25!</li>
    <li><strong>2025.07</strong>: Our paper Agent4Ranking has been accepted to TOIS, congrats to Xiaopeng!</li>
    <li><strong>2025.06</strong>: <a href="https://huggingface.co/spaces/garena2/GeoArena">🌍GeoArena</a> has been launched! Your feedback matters!</li>
    <li><strong>2025.05</strong>: Our paper RADIO and SEED are accepted to <b>ACL'25</b>.</li>
    <li><strong>2025.05</strong>: Two papers are accepted to <b>KDD'25</b>!</li>
    <li><strong>2025.05</strong>: Our tutorial and survey for <b>LLM Enhanced Recommender System</b> got accepted to <b>KDD'2025</b>!</li>
    <li><strong>2025.04</strong>: One paper got accepted to SIGIR'25.</li>
    <li><strong>2025.03</strong>: I arrive in Madison and start my visiting life!</li>
    <li><strong>2025.02</strong>: Our Workshop on <a href="https://applied-machine-learning-lab.github.io/2nd-AgentIR-Workshop-SIGIR-2025/about">AgentIR</a> is accepted to <b>SIGIR'25</b>! We welcome submissions and appreciate your attention.</li>
    <li><strong>2024.12</strong>: Our paper TAPO is accepted to <b>ICASSP'25</b>!</li>
    <li><strong>2024.12</strong>: One paper is accepted to <b>AAAI'25</b>!</li>
    <li><strong>2024.12</strong>: Two tutorials are accepted by <b>WWW'25</b>! See <a href="https://applied-machine-learning-lab.github.io/Joint-Modeling-in-Deep-Recommender-Systems-WWW2025/">Joint Modeling in Deep Recommender Systems</a> and Web-Centric Human Mobility Analytics: Methods, Applications, and Future Directions in the LLM Era</li>
    <li><strong>2024.10</strong>: I'm Glad to receive the <b>NeurIPS 2024 Scholar Award</b>!</li>
    <li><strong>2024.09</strong>: Our paper G3 is accepted to <b>NeurIPS'24</b>!</li>
    <li><strong>2024.09</strong>: Recieving Outstanding Academic Performance Award (OAPA) from CityUHK.</li>
    <!-- <li><strong>2024.08</strong>: Giving a talk on Multi-domain Recommendation at <b>Huawei Noah's Ark Lab</b>.</li> -->
    <li><strong>2024.07</strong>: Giving a talk on LLM for Query Expansion in IR at <b>DataFun</b>.</li>
    <li><strong>2024.07</strong>: Our team AML_Lab@CityU got second place🥈 in 2 tracks, third place 🥉 in 3 tracks, and student award in 2 tracks, <b>Overall 2/508</b>, and is awarded <b>$8750</b> in <b>Amazon KDD CUP 2024</b>! A big shoutout to the awesome teamwork with my teammates Jingtong, Xiaopeng, Zixuan, and Yiyao!</li>
    <li><strong>2024.07</strong>: I'm honored to receive the KDD'24 student travel award.</li>
    <li><strong>2024.05</strong>: Our paper ERASE got accepted by <b>KDD'24 ADS Track</b>.</li>
    <li><strong>2024.05</strong>: I am honored to be selected as a virtual volunteer for NAACL'2024.</li>
    <li><strong>2024.03</strong>: I will serve as the PC member in <b>CIKM'24</b>.</li>
    <li><strong>2024.03</strong>: Our paper MILL got accepted by <b>NAACL'2024</b> (Main Conference)</li>
    <li><strong>2024.03</strong>: Passed my qualifying examination!</li>
    <li><strong>2023.12</strong>: I am honored to receive the AAAI'24 student scholarship </li>
    <li><strong>2023.12</strong>: Accepted as reviewer of ACM Transactions on Knowledge Discovery from Data (ACM TKDD) </li>
    <li><strong>2023.12</strong>: One paper accepted by <b>AAAI'24</b> </li>
    <li><strong>2023.08</strong>: I will serve as the PC member in <b>AAAI'24</b>  </li>
    <li><strong>2023.04</strong>: Our tutorial on Joint Modeling in Recommendations is accepted by <b>IJCAI'23</b> </li>
    <li><strong>2023.01</strong>: Start my PhD study at CityU. </li>
  </ul>
</div>

# Publications

## Conference and Journal Publications

“†” denotes equal contributions, "\*" denotes corresponding authors

### Selected Publications

* <span style="font-weight:bold; font-size:16px; color:#205072;">Recall Begets Recall: Recurrent Memory Ranking for Personalized LLMs</span>\
  **<ins>Pengyue Jia</ins>**†, Shida Yan†, Shunyu Liu, Yingyi Zhang, Leszek Rutkowski, Chenyang Lyu, Dacheng Tao\
  <span class="badge-inline">ICLR'27</span> \| [**Paper**](https://arxiv.org/abs/2610.16137v1)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Worldwide Image Geolocalization in the Foundation Model Era: A Survey</span>\
  **<ins>Pengyue Jia</ins>**, Song Gao, Sharon Li, Xiangyu Zhao\
  **Preprints** \| [**Paper**](https://www.preprints.org/manuscript/202608.1749) \| [**Github**](https://github.com/Jia-py/Awesome-Worldwide-Image-Geolocalization) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Jia-py/Awesome-Worldwide-Image-Geolocalization)

* <span style="font-weight:bold; font-size:16px; color:#205072;">UniRank: Unified List-wise Reranking via Confidence-Ordered Denoising</span>\
  **<ins>Pengyue Jia</ins>**, Hailan Yang, Shuchang Liu, Xiaobei Wang, Wanyu Wang, Xiang Li, Yongqi Liu, Kaiqiao Zhan, Kun Gai, Xiangyu Zhao\
  <span class="badge-inline">NeurIPS'26</span> \| [**Paper**](http://arxiv.org/abs/2605.10527) \| <b>Deployed in the Kuaishou APP.</b>

* <span style="font-weight:bold; font-size:16px; color:#205072;">GeoRouter: Dynamic Paradigm Routing for Worldwide Image Geolocalization</span>\
  **<ins>Pengyue Jia</ins>**, Derong Xu, Yingyi Zhang, Xiaopeng Li, Wenlin Zhang, Yi Wen, Yuanshao Zhu, Xiangyu Zhao\
  <span class="badge-inline">NeurIPS'26</span> \| [**Paper**](https://arxiv.org/abs/2603.24376) \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/NeurIPS2026_GeoRouter) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/NeurIPS2026_GeoRouter)

* <span style="font-weight:bold; font-size:16px; color:#205072;">From Local Indices to Global Identifiers: Generative Reranking for Recommender Systems via Global Action Space</span>\
  **<ins>Pengyue Jia</ins>**†, Xiaobei Wang†, Yingyi Zhang†, Shuchang Liu, Yupeng Hou, Hailan Yang, Xu Gao, Xiaopeng Li, Yejing Wang, Julian McAuley, Xiang Li, Lantao Hu, Yongqi Liu, Kaiqiao Zhan, Han Li, Kun Gai, Xiangyu Zhao\
  <span class="badge-inline">CIKM'26 Oral</span> \| <span class="text-red">🥇Best Student Full Research Paper Award</span> \| [**Paper**](https://arxiv.org/abs/2604.25291) \| <b>Deployed in the Kuaishou APP.</b>

* <span style="font-weight:bold; font-size:16px; color:#205072;">M2DNA: Multi-Modal Dual-Stream Representation Learning with Joint Relational Modeling for DNA Sequence Clustering</span>\
  Bowen Liu†, **<ins>Pengyue Jia</ins>**†, Wanyu Wang, Maolin Wang, Xiao Han, Xiangyu Zhao\
  <span class="badge-inline">CIKM'26</span> \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/CIKM2026_M2DNA) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/CIKM2026_M2DNA)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Personalize Before Retrieve: LLM-based Personalized Query Expansion for User-Centric Retrieval</span>\
  Yingyi Zhang†, **<ins>Pengyue Jia</ins>**†, Derong Xu, Yi Wen, Xianneng Li, Yichao Wang, Wenlin Zhang, Xiaopeng Li, Weinan Gan, Huifeng Guo, Yong Liu, Xiangyu Zhao\
  <span class="badge-inline">AAAI'26 Oral</span> \| [**Paper**](https://arxiv.org/abs/2510.08935) \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/PBR-code) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/PBR-code)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Emotion and Intention Guided Multi-Modal Learning for Sticker Response Selection</span>\
  Yuxuan Hu, Jian Chen, Yuhao Wang, Zixuan Li, Jing Xiong, **<ins>Pengyue Jia</ins>**\*, Wei Wang, Chengming Li, Xiangyu Zhao\*\
  <span class="badge-inline">AAAI'26</span> \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/EIGML) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/EIGML)

* <span style="font-weight:bold; font-size:16px; color:#205072;">GeoArena: Evaluating Open-World Geographic Reasoning in Large Vision-Language Models </span>\
  **<ins>Pengyue Jia</ins>**†, Yingyi Zhang†, Xiangyu Zhao, Sharon Li\
  <span class="badge-inline">ACL'26 Main</span> \| [**Paper**](https://arxiv.org/abs/2509.04334) \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/GeoArena) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/GeoArena)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Deep research: A survey of autonomous research agents</span>\
  Wenlin Zhang†, Xiaopeng Li†, Yingyi Zhang†, **<ins>Pengyue Jia</ins>**†, Yichao Wang, Huifeng Guo, Yong Liu, Xiangyu Zhao\
  **arxiv** \| [**Paper**](https://arxiv.org/abs/2508.12752)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Align-GRAG: Reasoning-Guided Dual Alignment for Graph Retrieval-Augmented Generation</span>\
  Derong Xu†, **<ins>Pengyue Jia</ins>**†, Xiaopeng Li, Yingyi Zhang, Maolin Wang, Qidong Liu, Xiangyu Zhao, Yichao Wang, Huifeng Guo, Ruiming Tang, Enhong Chen, Tong Xu\
  **arxiv** \| [**Paper**](https://arxiv.org/abs/2505.16237)

* <span style="font-weight:bold; font-size:16px; color:#205072;">GeoRanker: Distance-Aware Ranking for Worldwide Image Geolocalization</span>\
  **<ins>Pengyue Jia</ins>**, Seongheon Park, Song Gao, Xiangyu Zhao, Sharon Li\
  <span class="badge-inline">NeurIPS'25</span> \| [**Paper**](https://arxiv.org/abs/2505.13731) \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/GeoRanker) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/GeoRanker)

* <span style="font-weight:bold; font-size:16px; color:#205072;">LSRP: A Leader-Subordinate Retrieval Framework for Privacy-Preserving Cloud-Device Collaboration</span>\
  Yingyi Zhang†, **<ins>Pengyue Jia</ins>**†, Xianneng Li, Derong Xu, Maolin Wang, Yichao Wang, Zhaocheng Du, Huifeng Guo, Yong Liu, Ruiming Tang, Xiangyu Zhao\
  <span class="badge-inline">KDD'25</span> \| [**Paper**](https://arxiv.org/abs/2505.05031#) \| [**Github**](https://github.com/Zhang-Yingyi/LSRP) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Zhang-Yingyi/LSRP)

* <span style="font-weight:bold; font-size:16px; color:#205072;">A Survey of Personalization: From RAG to Agent</span>\
  Xiaopeng Li†, **<ins>Pengyue Jia</ins>**†, Derong Xu, Yi Wen, Yingyi Zhang, Wenlin Zhang, Wanyu Wang, Yichao Wang, Zhaocheng Du, Xiangyang Li, Yong Liu, Huifeng Guo, Ruiming Tang, Xiangyu Zhao\
  <span class="badge-inline">TOIS'26</span> \| [**Paper**](https://arxiv.org/abs/2504.10147) \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Bridging Relevance and Reasoning: Rationale Distillation in Retrieval-Augmented Generation</span>\
  **<ins>Pengyue Jia</ins>**†, Derong Xu†, Xiaopeng Li†, Zhaocheng Du, Xiangyang Li, Xiangyu Zhao, Yichao Wang, Yuhao Wang, Huifeng Guo, Ruiming Tang\
  <span class="badge-inline">ACL'25 Findings</span> \| [**Paper**](https://arxiv.org/abs/2412.08519) \| [**Code**](https://github.com/Applied-Machine-Learning-Lab/RADIO) \| [**Dataset**](https://huggingface.co/datasets/Jia-py/RADIO)
\| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/RADIO)

* <span style="font-weight:bold; font-size:16px; color:#205072;">SELF: Surrogate-light Feature Selection with Large Language Models in Deep Recommender Systems</span>\
  **<ins>Pengyue Jia</ins>**, Zhaocheng Du, Yichao Wang, Xiaopeng Li, Yuhao Wang, Qidong Liu, Huifeng Guo, Ruiming Tang, Xiangyu Zhao\
  <span class="badge-inline">CIKM'25</span> \| [**Paper**](https://arxiv.org/abs/2412.08516)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Second Place Overall Solution for Amazon KDD Cup 2024</span>\
  **<ins>Pengyue Jia</ins>**†, Jingtong Gao†, Xiaopeng Li†, Zixuan Wang†, Yiyao Jin†, Xiangyu Zhao\
  <span class="badge-inline">KDD Cup Workshop Oral</span> \| <span class="text-red">🥈 2nd Place Overall (2/508)</span> \| [**Competition Page**](https://www.aicrowd.com/challenges/amazon-kdd-cup-2024-multi-task-online-shopping-challenge-for-llms) \| [**Workshop Page**](https://amazon-kddcup24.github.io/#) \| [**Paper**](https://openreview.net/pdf?id=OEjXPwR7aE) \| [**Certificate**](https://github.com/Jia-py/Jia-py.github.io/blob/main/docs/KDD_Cup_Certificate.pdf)

* <span style="font-weight:bold; font-size:16px; color:#205072;">G3: An Effective and Adaptive Framework for Worldwide Geolocalization Using Large Multi-Modality Models</span>\
  **<ins>Pengyue Jia</ins>**, Yiding Liu, Xiaopeng Li, Xiangyu Zhao, Yuhao Wang, Yantong Du, Xiao Han, Xuetao Wei, Shuaiqiang Wang, Dawei Yin\
  <span class="badge-inline">NeurIPS'24</span> \| [**Paper**](https://arxiv.org/abs/2405.14702) \| [**Code**](https://github.com/Applied-Machine-Learning-Lab/G3) \| [**MP16-Pro Dataset (15,000+ downloads in total)**](https://huggingface.co/datasets/Jia-py/MP16-Pro/tree/main) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/G3)

* <span style="font-weight:bold; font-size:16px; color:#205072;">ERASE: Benchmarking Feature Selection Methods for Deep Recommender Systems</span>\
  **<ins>Pengyue Jia</ins>**†, Yejing Wang†, Zhaocheng Du†, Xiangyu Zhao, Yichao Wang, Bo Chen, Wanyu Wang, Huifeng Guo, Ruiming Tang\
  <span class="badge-inline">KDD'24</span> \| [**Home Page**](https://applied-machine-learning-lab.github.io/ERASE/) \| [**Paper**](https://arxiv.org/abs/2403.12660) \|  [**Code**](https://github.com/Applied-Machine-Learning-Lab/ERASE) \| [**Dataset**](https://portland-my.sharepoint.com/:f:/g/personal/pyjia2-c_my_cityu_edu_hk/Eig99ijVRYZHuo6mBrJA5jIBioFU8vwATcRYeLLlYFSUAg) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/ERASE)

* <span style="font-weight:bold; font-size:16px; color:#205072;">D3: A Methodological Exploration of Domain Division, Modeling, and Balance in Multi-Domain Recommendations</span>\
  **<ins>Pengyue Jia</ins>**, Yichao Wang, Xiangyu Zhao, Xiaopeng Li, Huifeng Guo, Ruiming Tang\
  <span class="badge-inline">AAAI'24</span> \| <b>Deployed in the production environment with 100% traffic.</b>

* <span style="font-weight:bold; font-size:16px; color:#205072;">MILL: Mutual Verification with Large Language Models for Zero-Shot Query Expansion</span>\
  **<ins>Pengyue Jia</ins>**, Yiding Liu, Xiangyu Zhao, Xiaopeng Li, Changying Hao, Shuaiqiang Wang, Dawei Yin\
  <span class="badge-inline">NAACL'24 Main</span> \| [**Home Page**](https://applied-machine-learning-lab.github.io/MILL/) \| [**Paper**](https://arxiv.org/abs/2310.19056) \|  [**Code**](https://github.com/Applied-Machine-Learning-Lab/MILL) \| [**Dataset**](https://ir-datasets.com/index.html) \| ![GitHub Repo stars](https://img.shields.io/github/stars/Applied-Machine-Learning-Lab/MILL)

* <span style="font-weight:bold; font-size:16px; color:#205072;">Fine-Grained Population Mobility Data-Based Community-Level COVID-19 Prediction Model</span>\
  **<ins>Pengyue Jia</ins>**, Ling Chen, Dandan Lyu\
  <span class="badge-inline">Cybernetics and Systems</span> \| [**Paper**](https://www.tandfonline.com/doi/full/10.1080/01969722.2022.2103614)


### Other Work

<style>
  .scrollable-work {
    max-height: 360px; /* 设置最大高度 */
    overflow-y: scroll; /* 设置垂直滚动条 */
  }
</style>

<div class="scrollable-work">
  <ul>
    <!-- <li><strong>21.</strong> , <b>ACL'26</b>.</li> -->
    <li><strong>32.</strong> Beyond Memorization: Benchmarking Memory Utilization in Conversational LLM Agents, Yi Wen, Guorui Li, Derong Xu, Hao Chen, Maolin Wang, <b><u>Pengyue Jia</u></b>, Dugang Liu, Shaohui Wu, weihongluo, Xiku Du, Xiaopeng Li, Zichuan Fu, Yu Yang, Lijia Wang, Wanyu Wang, Xiangyu Zhao, <b>ICLR'27</b>.</li>
    <li><strong>31.</strong> LayerExit: Adaptive Intermediate-Layer Exiting for Context Compression, Jiancheng Dong, <b><u>Pengyue Jia</u></b>, Yingyi Zhang, Haotian Nan, Chao Zhang, Jingyu Peng, Tianbo Huang, Lihua Zhang, Xiaopeng Li, Wanyu Wang, Xiangyu Zhao, <b>AAAI'27</b>.</li>
    <li><strong>30.</strong> A Survey of Generative Recommendation from a Tri-Decoupled Perspective: Tokenization, Architecture, and Optimization, Xiaopeng Li, Bo Chen, Junda She, Shiteng Cao, You Wang, Qinlin Jia, Haiying He, Zheli Zhou, Zhao Liu, Ji Liu, Zhiyang Zhang, Yu Zhou, Guoping Tang, Yiqing Yang, Chengcheng Guo, Si Dong, Kuo Cai, <b><u>Pengyue Jia</u></b>, Maolin Wang, Wanyu Wang, Shiyao Wang, Xinchen Luo, Qigen Hu, Qiang Luo, Xiao Lv, Chaoyi Ma, Ruiming Tang, Kun Gai, Guorui Zhou, Xiangyu Zhao, <b>TKDE'26</b>.</li>
    <li><strong>29.</strong> TrajEvolve: Trajectory Evolution for Reinforcement Learning with Hindsight Credit Assignment, Yi Wen, Hao Chen, Wanyu Wang, Maolin Wang, <b><u>Pengyue Jia</u></b>, Derong Xu, Hui-Ze Tan, Yingyi Zhang, Wenlin Zhang, weihongluo, Xiku Du, Xiangyu Zhao, <b>NeurIPS'26</b>.</li>
    <li><strong>28.</strong> Memory Type Varies: Empowering LLM Agents for Long-Term Memory with Diverse Strategies, Yi Wen, Derong Xu, <b><u>Pengyue Jia</u></b>, Yichao Wang, Yingyi Zhang, Maolin Wang, Junyi Li, Wenlin Zhang, Xiaopeng Li, Yong Liu, Xiangyu Zhao, <b>NeurIPS'26</b>.</li>
    <li><strong>27.</strong> How to Utilize Complementary Vision-Text Information for 2D Structure Understanding, Jiancheng Dong, <b><u>Pengyue Jia</u></b>, Derong Xu, Jiawei Cheng, Jingyu Peng, Chao Zhang, Bowen Liu, Xin Sun, Lixin Su, Shuaiqiang Wang, Dawei Yin, Xiangyu Zhao, <b>EMNLP'26 Main</b>.</li>
    <li><strong>26.</strong> Learning a Single Token to Replace Long System Prompts in LLMs, Jiancheng Dong, <b><u>Pengyue Jia</u></b>, Jingyu Peng, Maolin Wang, Yuhao Wang, Lixin Su, Xin Sun, Shuaiqiang Wang, Dawei Yin, Xiangyu Zhao, <b>CIKM'26</b>.</li>
    <li><strong>25.</strong> Learning How and What to Memorize: Cognition-Inspired Two-Stage Optimization for Evolving Memory, Derong Xu, Shuochen Liu, Pengfei Luo, <b><u>Pengyue Jia</u></b>, Yingyi Zhang, Yi Wen, Yimin Deng, Wenlin Zhang, Enhong Chen, Xiangyu Zhao, Tong Xu, <b>ACL'26 Main</b>.</li>
    <li><strong>24.</strong> MTA:A Merge-then-Adapt Framework for Personalized Large Language Models, Xiaopeng Li, Yuanjin Zheng, Wanyu Wang, Wenlin Zhang, <b><u>Pengyue Jia</u></b>, Yingyi Zhang, Haiying He, Mengyang Ma, Yiqi Wang, Maolin Wang, Xuetao Wei, Xiangyu Zhao, <b>ACL'26 Main</b>.</li>
    <li><strong>23.</strong> MultiDx: A Multi-Source Knowledge Integration Framework towards Diagnostic Reasoning, Yimin Deng, Zhenxi Lin, Yejing Wang, Xian Wu, <b><u>Pengyue Jia</u></b>, Zichuan Fu, Derong Xu, Yefeng Zheng, Xiangyu Zhao, Guoshuai Zhao, Li Zhu, Xueming Qian, <b>ACL'26 Findings</b>.</li>
    <li><strong>22.</strong> Logic Jailbreak: Efficiently Unlocking LLM Safety Restrictions Through Formal Logical Expression, Jingyu Peng, Maolin Wang, Nan Wang, Jiatong Li, Yuchen Li, Yuyang Ye, Wanyu Wang, <b><u>Pengyue Jia</u></b>, Kai Zhang, Xiangyu Zhao, <b>ACL'26 Findings</b>.</li>
    <li><strong>21.</strong> MemSearch-o1: Empowering Large Language Models with Reasoning-Aligned Memory Growth in Agentic Search, Sheng Zhang, Junyi Li, Yingyi Zhang, <b><u>Pengyue Jia</u></b>, Yichao Wang, Xiaowei Qian, Wenlin Zhang, Maolin Wang, Yong Liu, Xiangyu Zhao, <b>ACL'26 Main</b>.</li>
    <li><strong>20.</strong> ProEchoMem: Enhancing Long Video Understanding via Multi-Trace Probe-Echo Memory, Derong Xu, Yanxin Chen, Wanyu Wang, <b><u>Pengyue Jia</u></b>, Chao Zhang, Maolin Wang, Yiqi Wang, Jipeng Qiang, Xuetao Wei, Hongzhi Yin, Tong Xu, Xiangyu Zhao, <b>SIGIR'26</b>.</li>
    <li><strong>19.</strong> LLM-EDT: Large Language Models Enhanced Cross-domain Sequential Recommendation with Dual-phase Training, Ziwei Liu, Qidong Liu, Wanyu Wang, Yejing Wang, <b><u>Pengyue Jia</u></b>, Tong Xu, WEI HUANG, Chong Chen, Xiangyu Zhao, <b>SIGIR'26</b>.</li>
    <li><strong>18.</strong> Personalized Deep Research: A User‑Centric Framework, Dataset, and Hybrid Evaluation for Knowledge Discovery, Xiaopeng Li, Wenlin Zhang, Yingyi Zhang, <b><u>Pengyue Jia</u></b>, Yejing Wang, Yichao Wang, Yong Liu, Huifeng Guo and Xiangyu Zhao, <b>SIGIR'26 Resource Track</b>.</li>
    <li><strong>17.</strong> From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents, Derong Xu, Yi Wen, <b><u>Pengyue Jia</u></b>, Yingyi Zhang, Wenlin Zhang, Yichao Wang, Huifeng Guo, Ruiming Tang, Xiangyu Zhao, Enhong Chen, Tong Xu, <b>ICLR'26</b>.</li>
    <li><strong>16.</strong> Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval, Yingyi Zhang, Junyi Li, Wenlin Zhang, <b><u>Pengyue Jia</u></b>, Xianneng Li, Yichao Wang, Derong Xu, Yi Wen, Huifeng Guo, Yong Liu, Xiangyu Zhao, <b>ICLR'26</b>.</li>
    <li><strong>15.</strong> To Search or Not to Search: Aligning the Decision Boundary of Deep Search Agents via Causal Intervention, Wenlin Zhang, Kuicai Dong, Junyi Li, Yingyi Zhang, Xiaopeng Li, <b><u>Pengyue Jia</u></b>, Yi Wen, Derong Xu, Maolin Wang, Yichao Wang, Yong Liu and Xiangyu Zhao, <b>WWW'26</b>.</li>
    <li><strong>14.</strong> BlossomRec: Block-level Fused Sparse Attention Mechanism for Sequential Recommendations, Mengyang Ma, Xiaopeng Li, Wanyu Wang, Zhaocheng Du, Jingtong Gao, <b><u>Pengyue Jia</u></b>, Yuyang Ye, Yiqi Wang, Yunpeng Weng, Weihong Luo, Xiao Han and Xiangyu Zhao, <b>WWW'26</b>.</li>
    <li><strong>13.</strong> Exploring Recommender System Evaluation: A Multi-Modal LLM Agent Framework for A/B Testing, wenlin zhang, Xiangyang Li, Qiyuan Ge, Kuicai Dong, <b><u>Pengyue Jia</u></b>, Xiaopeng Li, Zijian Zhang, Maolin Wang, Yichao Wang, Huifeng Guo, Ruiming Tang, Xiangyu Zhao, <b>KDD'26</b>.</li>
    <li><strong>12.</strong> Renormalization Group Guided Tensor Network Structure Search, Maolin Wang, YU Bowen, Sheng Zhang, Linjie Mi, Wanyu Wang, Yiqi Wang, <b><u>Pengyue Jia</u></b>, Xuetao Wei, Zenglin Xu, Ruocheng Guo, Xiangyu Zhao,<b>AAAI'26</b>.</li>
    <li><strong>11.</strong> RoSA: Enhancing Parameter-Efficient Fine-Tuning via RoPE-aware Selective Adaptation in Large Language Models, Dayan Pan, Jingyuan Wang, Yilong Zhou, Jiawei Cheng, <b><u>Pengyue Jia</u></b>, Xiangyu Zhao,<b>AAAI'26</b>.</li>
    <li><strong>10.</strong> Process vs. Outcome Reward: Which is Better for Agentic RAG Reinforcement Learning, wenlin zhang, Xiangyang Li, Kuicai Dong, Yichao Wang, <b><u>Pengyue Jia</u></b>, Xiaopeng Li, Yingyi Zhang, Derong Xu, Zhaocheng Du, Huifeng Guo, Ruiming Tang, Xiangyu Zhao, <b>NeurIPS'25</b>.</li>
    <li><strong>9.</strong> Prompt Tuning as User Inherent Profile Inference Machine, Yusheng Lu, Zhaocheng Du, Xiangyang Li, <b><u>Pengyue Jia</u></b>, Yejing Wang, Weiwen Liu, Yichao Wang, Huifeng Guo, Ruiming Tang, Zhenhua Dong, Yongrui Duan and Xiangyu Zhao, <b>CIKM'25 (Applied Research Track)</b>.</li>
    <li><strong>8.</strong> Scenario-Wise Rec: A Multi-Scenario Recommendation Benchmark, Xiaopeng Li, Jingtong Gao, <b><u>Pengyue Jia</u></b>, Xiangyu Zhao, Yichao Wang, Wanyu Wang, Yejing Wang, Yuhao Wang, Huifeng Guo, Ruiming Tang, <b>CIKM'25</b>.</li>
    <li><strong>7.</strong> Agent4ranking: Semantic robust ranking via personalized query rewriting using multi-agent llm, Xiaopeng Li, Lixin Su, <b><u>Pengyue Jia</u></b>, Xiangyu Zhao, Suqi Cheng, Junfeng Wang, Dawei Yin, <b>TOIS</b>.</li>
    <li><strong>6.</strong> Stepwise Reasoning Error Disruption Attack of LLMs, Jingyu Peng, Maolin Wang, Xiangyu Zhao, Kai Zhang, Wanyu Wang, <b><u>Pengyue Jia</u></b>, Qidong Liu, Ruocheng Guo, Qi Liu, <b>ACL'25 Main</b>.</li>
    <li><strong>5.</strong> Measure Domain's Gap: A Similar Domain Selection Principle for Multi-Domain Recommendation, Yi Wen, Yue Liu, Derong Xu, Huishi Luo, <b><u>Pengyue Jia</u></b>, Yiqing Wu, Siwei Wang, Ke Liang, Maolin Wang, Yiqi Wang, Fuzhen Zhuang, Xiangyu Zhao, <b>KDD'25</b>.</li>
    <li><strong>4.</strong> Large Language Model Enhanced Recommender Systems: A Survey, Qidong Liu, Xiangyu Zhao, Yuhao Wang, Yejing Wang, Zijian Zhang, Yuqi Sun, Xiang Li, Maolin Wang, <b><u>Pengyue Jia</u></b>, Chong Chen, Wei Huang, Feng Tian, <b>KDD'25</b>.</li>
    <li><strong>3.</strong> Pre-train, Align, and Disentangle: Empowering Sequential Recommendation with Large Language Models, Yuhao Wang, Junwei Pan, Xiangyu Zhao, <b><u>Pengyue Jia</u></b>, Wanyu Wang, Yuan Wang, Yue Liu, Dapeng Liu, Jie Jiang, <b>SIGIR'25</b>.</li>
    <li><strong>2.</strong> TAPO: TASK-REFERENCED ADAPTATION FOR PROMPT OPTIMIZATION, Wenxin Luo*, Weirui Wang*, Xiaopeng Li*, Weibo Zhou, <b><u>Pengyue Jia</u></b>, Xiangyu Zhao, <b>ICASSP'25</b>.</li>
    <li><strong>1.</strong> SIGMA: Selective Gated Mamba for Sequential Recommendation, Ziwei Liu, Qidong Liu, Yejing Wang, Wanyu Wang, <b><u>Pengyue Jia</u></b>, Maolin Wang, Zitao Liu, Yi Chang, Xiangyu Zhao, <b>AAAI'25</b>.</li>
  </ul>
</div>

## Tutorials and Workshops

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WSDM'2027</div><img src='images/wsdm2027.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*DeepSearch: 1st Workshop on Deep Search and Research Agents for the Web*

Maolin Wang, **<ins>Pengyue Jia</ins>**, Qidong Liu, Chenyi Zhuang, Yu Yang, Jianliang Xu, Qing Li

[**Home Page**](https://wsdm-agent.github.io/1st-DeepSearch-Workshop-WSDM-2027/index.html)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SIGIR'2026</div><img src='images/sigir2026.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Bridging Personalization and AI: From RAG to Agent*

**<ins>Pengyue Jia</ins>**†, Xiaopeng Li†, Derong Xu, Yi Wen, Yingyi Zhang, Wenlin Zhang, Wanyu Wang, Yichao Wang, Yong Liu and Xiangyu Zhao

[**Home Page**](https://applied-machine-learning-lab.github.io/SIGIR2026_PRAG_Tutorial/) \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/Awesome-Personalized-RAG-Agent)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">KDD'2025</div><img src='images/KDD2025-Tutorial.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Large Language Model Enhanced Recommender Systems-Methods, Applications and Trends*

Qidong Liu, Xiangyu Zhao, Yuhao Wang, Yejing Wang, Zijian Zhang, Yuqi Sun, Xiang Li, Maolin Wang, **<ins>Pengyue Jia</ins>**, Chong Chen, Wei Huang, Feng Tian

[**Home Page**](https://applied-machine-learning-lab.github.io/KDD25-Tutorial-LLM-Enhanced-RecSys/about) \| [**Github**](https://github.com/Applied-Machine-Learning-Lab/Awesome-LLM-Enhanced-Recommender-Systems)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">SIGIR'2025</div><img src='images/sigir2025.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*AgentIR: 2nd Workshop on Agent-based Information Retrieval*

**<ins>Pengyue Jia</ins>**, Qingpeng Cai, Xiangyu Zhao, Ling Pan, Xin Xin, Jin Huang, Weinan Zhang, Li Zhao, Dawei Yin, Grace Hui Yang

[**Home Page**](https://applied-machine-learning-lab.github.io/2nd-AgentIR-Workshop-SIGIR-2025/about)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WWW'2025</div><img src='images/www2025_tutorial.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Joint Modeling in Deep Recommender Systems*

**<ins>Pengyue Jia</ins>**, Jingtong Gao, Yejing Wang, Yuhao Wang, Xiaopeng Li, Qidong Liu, Yichao Wang, Bo Chen, Huifeng Guo, Ruiming Tang

[**Home Page**](https://applied-machine-learning-lab.github.io/Joint-Modeling-in-Deep-Recommender-Systems-WWW2025/) \| [**Slides**](https://github.com/Applied-Machine-Learning-Lab/Joint-Modeling-in-Deep-Recommender-Systems-WWW2025/blob/main/pdf/jointmodeling-www2025.pdf)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">WWW'2025</div><img src='images/www2025_sydney.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Web-Centric Human Mobility Analytics: Methods, Applications, and Future Directions in the LLM Era*

Zijian Zhang, Hao Miao, Yuxuan Liang, Yan Zhao, Xiao Han, **<ins>Pengyue Jia</ins>**, Bin Yang and Christian S. Jensen

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCAI'2023</div><img src='images/IJCAI23_joint_modeling.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Joint Modeling in Recommendations: Foundations and Frontiers*

Xiangyu Zhao, Yichao Wang, Bo Chen, **<ins>Pengyue Jia</ins>**, Yuhao Wang, Jingtong Gao, Huifeng Guo, Ruiming Tang

[**Slides**](https://zhaoxyai.github.io/paper/jointmodeling.pdf)

</div>
</div>

# Honors and Awards

- *2026.11* <span class="text-red">🥇Best Student Full Research Paper</span>, Granted by CIKM
- *2026.11* <span class="text-red">2026 IEEE BigData Rising Star</span>, Granted by IEEE BigData
- *2026.09* Outstanding Academic Performance Award (OAPA), Granted by CityUHK
- *2026.09* **Research Tuition Scholarship**, Granted by CityUHK
- *2026.07* **Goertek Scholarships**, Awarded $5000 HKD, 11 students university-wide, with just 1 recipient from the Department of Data Science, Granted by Goertek Inc.
- *2026.05* ICML 2026 Silver Reviewer Award, Granted by ICML
- *2026.04* SIGIR 2026 Student Travel Grant, Granted by SIGIR
- *2025.08* Outstanding Academic Performance Award (OAPA), Granted by CityUHK
- *2024.10* NeurIPS 2024 Scholar Award, Granted by NeurIPS 2024
- *2024.08* Outstanding Academic Performance Award (OAPA), Granted by CityUHK
- *2024.07* <span class="text-red">Second place🥈 in 2 tracks, third place🥉 in 3 tracks, student awards in 2 tracks in Amazon KDD CUP 2024</span>, Overall <span class="text-red">2/508</span> teams, Awarded $8750, Granted by Amazon [[link](https://discourse.aicrowd.com/t/announcing-the-winners-of-amazon-kdd-cup-2024/10758)] \| [[certificate](https://github.com/Jia-py/Jia-py.github.io/blob/main/docs/KDD_Cup_Certificate.pdf)]
- *2024.07* KDD24 student travel award, Granted by KDD
- *2023.12* AAAI24 student scholarship, Granted by AAAI
- *2020.12* Academic Excellence Award, Granted by Zhejiang University
- *2020.06* **Second Place🥈 in LA COVID-19 Computational Challenge**, Granted by **RMDS & The Government of LA** [[certificate](https://github.com/Jia-py/Jia-py.github.io/blob/main/docs/covid-19-LA-certificate.png)]

# Educations
- *2026.05 - 2026.08*, Visiting PhD Student in College of Computing and Data Science, Nanyang Technological University, supervised by [Prof. Dacheng Tao](https://dr.ntu.edu.sg/entities/person/Tao-Dacheng).
- *2025.03 - 2025.10*, Visiting PhD Student in Computer Science, University of Wisconsin-Madison, supervised by [Prof. Sharon Li](https://pages.cs.wisc.edu/~sharonli/).
- *2023.01 - now*, PhD candidate in Data Science, AML lab, City University of Hong Kong, supervised by [Prof. Xiangyu Zhao](https://zhaoxyai.github.io/).
- *2021.09 - 2022.12*, MSc in Computer Science, The University of Hong Kong
- *2017.09 - 2021.06*, BSc in Geographic Information Science, Zhejiang University

# Invited Talks

<!-- - *2024.08*, Huawei Noah's Ark Lab, Multi-domain Recommendation -->
- *2024.07*, [DataFun Open Class](https://www.datafuntalk.com/detail/l_669a1a84e4b0d84dab0558ab/4), LLM for Query Expansion in IR
- *2020.11*, [IM Data 2020](https://www.rmdslab.com/im-data-2020-schedule/), Solution on LA COVID-19 Computational Challenge

<span class='anchor' id='-internships'></span>

# Internships & Exchange

- *2026.08 - now*, Research Intern, Alibaba Tongyi Lab, Hangzhou, China
  - Qoder Decision 1 (Core Contributor) \| [**Chinese Post**](https://mp.weixin.qq.com/s/r1WTj8w3usMFVzgEKu8kdA) \| [**English Post**](https://www.alibabacloud.com/blog/qoders-in-house-decision-model-tops-the-jevbench-composite-leaderboard_603934)
- *2025.10 - 2026.08*, Research Intern, Kuaishou Technology, Beijing, China
- *2023.06 - 2025.07*, Research Intern, Baidu Search Science Team, Beijing, China
<!-- - *2023.02 - now*, Research Student, Huawei Noah's Ark Lab -->
- *2022.06 - 2022.12*, Ad Recommendation Algorithm Intern, Meituan DaoDian Business Group, Shanghai, China.
- *2020.10 - 2021.01*, Data Analysis Intern, Zhejiang Lab, Hangzhou, China.
- *2019.07 - 2019.08*, Summer Session Student, Department of Geography & Geographic Information Science, University of Illinois Urbana-Champaign, USA.
- *2018.07 - 2018.08*, Summer Session Student, Shizuoka University, Japan.



<span class='anchor' id='-services'></span>

# Services

## Reviewer

<!-- * 2023: KDD, Recsys, NeurIPS -->
* 2024: KDD, ACM TKDD, CIKM
* 2025: KDD, WWW, ARR, NeurIPS, ACM TKDD
* 2026: AAAI, ICLR, CVPR, ICML (Silver Reviewer Award), ARR, SIGIR, ACM TKDD, CIKM, TOIS
* 2027: AAAI (SPC), ICLR, WWW (AC), ICML

## Volunteer

* 2024: AAAI, NAACL, KDD [[certificate](https://github.com/Jia-py/Jia-py.github.io/blob/main/docs/KDD2024_Volunteer_Certificate.pdf)]
* 2025: WWW, ACL, NeurIPS
* 2026: SIGIR, NeurIPS

<span class='anchor' id='-teaching'></span>

# Teaching

- **2026.01 - 2026.06**, Teaching Assistant, SDSC 6001 Statistical Machine Learning II.
- **2025.01 - 2025.06**, Teaching Assistant, SDSC 6001 Statistical Machine Learning II.
- **2024.09 - 2024.12**, Teaching Assistant, SDSC 5001 Statistical Machine Learning I.
- **2024.01 - 2024.06**, Teaching Assistant, SDSC 6001 Statistical Machine Learning II.
- **2023.09 - 2023.12**, Teaching Assistant, SDSC 5001 Statistical Machine Learning I.