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

# Zhenyu Sun {#home}
I am currently a PhD student in the [School of Artificial Intelligence](https://sai.sjtu.edu.cn/) at [Shanghai Jiao Tong University](https://www.sjtu.edu.cn/), supervised by esteemed [Prof. Yuanbo Xiangli](https://kam1107.github.io/). I earned my bachelor degree of engineering majored in Artificial Intelligence, at [School of Future Technology](https://www2.scut.edu.cn/ft/) in [South China University of Technology](https://www.scut.edu.cn/new/), with a GPA of **3.97/4.00** (rank:**1/76**). 
Here is my [**CV**](/ZhenyuSun_CV.pdf) for specific information. 

# Research {#research}
My research so far has concentrated on **Next-Generation 3DV**, targeting robust, efficient, adaptive and physically plausible 3D reconstruction and generation. 

I'm also interested in **Generative World Model**, aiming at realize world understanding, disambiguation, and prediction, with geometry and physics-based protocol.

I believe the exploration above will pave the way for realizing **Multimodal Intelligence** and **Generalized Intelligence**.

<!-- # 🔥 News {#news}
- *2026.12*: [**ICLR'27**] &nbsp;🎉🎉 Our **HOME³: Multi-Room Geometry Estimation
via Top-Down Guidance** has been accepted by ICLR 2027!
- *2026.09*: &nbsp;🎉🎉 I will serve as a reviewer for WACV 2027.
- *2026.09*: [**PR'26**] &nbsp; One paper [GarmentX: Autoregressive Parametric Representations for High-Fidelity 3D Garment Generation](https://arxiv.org/abs/2504.20409) has been accepted by Pattern Recongnition.
- *2026.06*: [**TIP'26**] &nbsp;🎉🎉 Congrats that our [CGGS: Consistency-Augmented Geometric Gaussian Splatting for Ego-Centric 3D Scene Generation](https://cggs-26.github.io/cggs26/) has been accepted by Transactions on Image Processing (TIP, IF=15.3)！
- *2026.06*: &nbsp;🎉🎉 My undergraduate thesis has received the **Excellent** evaluation！
- *2026.05*: &nbsp;🌟🌟 I had the privilege of participating in **CCIG 2026**. I was delighted to reunite with [Prof. Huan Wang](https://huanwang.tech/), [Prof. Qi Liu](https://drliuqi.github.io/) and [Prof. Xiaoguang Han](https://sse.cuhk.edu.cn/en/faculty/hanxiaoguang)！
- *2026.04*: &nbsp;🌟🌟 I was honored to participate in **China3DV 2026**, where I had the opportunity to engage in stimulating exchanges of ideas with scholars and professors in the field！
- *2026.03*: &nbsp;✨✨ I'm undertaking an on-site research internship, supervised by [Prof. Yuanbo Xiangli](https://kam1107.github.io/), at **Shanghai Jiao Tong University**.
- *2025.10*: &nbsp;🎉🎉 I have received **National Scholarship** (¥10,000, <span style="color:red;">**Top 0.4%, national wide**</span>) for the academic year 2024-2025, with the rank **1/76**！
- *2025.09*: &nbsp;✨✨ I'm conducting remote collaborative research with [Prof. Yuanbo Xiangli](https://kam1107.github.io/), at **Shanghai Jiao Tong University**.
- *2025.09*: &nbsp;🎉🎉 I am honored to have been admitted to the doctoral program at the **School of AI, Shanghai Jiao Tong University (SJTU)**! I'll spend the Ph.D journey supervised by [Prof. Yuanbo Xiangli](https://kam1107.github.io/)!
- *2024.12*: &nbsp;🎉🎉 Our work [Toy-GS: Assembling Local Gaussians for Precisely Rendering Large-Scale Free Camera Trajectories](https://arxiv.org/pdf/2412.10078v1) has been accepted by **AAAI 2025**!
- *2024.10*: &nbsp;🎉🎉 I have received **National Scholarship** (¥10,000, <span style="color:red;">**Top 0.4%, national wide**</span>) for the academic year 2023-2024, with the rank **1/76**.
- *2024.09*: &nbsp;🎉🎉 I have received **First-Class South China University of Technology Scholarship** (¥30,000, <span style="color:red;">**Top 1%**</span>) for the academic year 2023-2024.
- *2024.08*: &nbsp;✨✨ I am going to visiting _ENCODE Lab_ of [Prof. Huan Wang](https://huanwang.tech/) at **WLU**!
- *2024.06*: &nbsp;🎉🎉 I have harvested the **National College Student Innovation and Entrepreneurship Training Program <span style="color:red;">Outstanding Project Completion</span>**! 
- *2024.06*: &nbsp;🎉🎉 I have received the Third-class Academic Innovation Award, Future Technology Taihu Innovation Award by Wuxi government. 
- *2024.06*: &nbsp;🎉🎉 I have gotten the National Second Prize of MathorCup Mathematical Application Challenge <span style="color:red;">(Top 5%)</span>!
- *2023.12*: &nbsp;🎉🎉 I have won the **First Prize of National College Students’ Mathematics Competition Guangdong Division**! 
- *2023.12*: &nbsp;🎉🎉 I have won the **First Prize of Huawei ICT Competition Guangdong Division**! 
- *2023.09*: &nbsp;🎉🎉 I am going to join _MPRG Lab_ of [Prof. Qi Liu](https://drliuqi.github.io/) at **SCUT**！
- *2023.09*: &nbsp;🎉🎉 I have received the **Merit Student Honors, SCUT**.
- *2022.09*: &nbsp;🎉🎉 I have been admitted to **South China University of Technology (SCUT)**! -->


# 📝 Publications {#publications}

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Accepted by ICLR 2027</div><img src='/images/Publication/HOME3.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[HOME³: Multi-Room Geometry Estimation via Top-Down Guidance]

**Zhenyu Sun**, Yuanbo Xiangli $^\uparrow$

Multi-room geometry estimation is challenging when walls separate sparse perspective observations and break visual correspondence. **HOME³** adapts 3D foundation models to incorporate an unposed top-down RGB render alongside these captures, providing global context for scene geometry and relative camera pose estimation.
</div>
</div>


# 📖 Educations {#educations}
- *2026.09 - present*, SJTU, Ph.D student.
- *2022.09 - 2026.06*, SCUT, Undergraduate. 


# 💻 Professional Experiences {#experiences}
- *2026.03 - 2026.09* I'm undertaking an on-site research internship under the supervision of [Prof. Yuanbo Xiangli](https://kam1107.github.io/), at **Shanghai Jiao Tong University**.
- *2025.09 - 2026.02* I conduct remote collaborative research with [Prof. Yuanbo Xiangli](https://kam1107.github.io/), at **Shanghai Jiao Tong University**.
- *2024.08 - 2025.05* I visit _ENCODE Lab_ of [Prof. Huan Wang](https://huanwang.tech/) for research collaboration, at **Westlake University**. 
- *2023.09 - 2024.08* I join the _MPRG Lab_ of [Prof. Qi Liu](https://drliuqi.github.io/), at **South China University of Technology**.

<!-- Globe Widget -->
<br>
<div style="width: 200px; height: 200px; margin: auto;"> 
  <script type="text/javascript" id="clstr_globe" src="//clustrmaps.com/globe.js?d=Cl6nCOwEKjyf4Du8XRwYJPZeD-QM6VPN5tFwyzzHDUk"></script>
</div>
<br>