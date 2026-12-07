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

**Hi!** I am **Haoyang**, a Ph.D. student in Computer Science at [TASR-Lab](https://github.com/HKU-TASR), The University of Hong Kong (HKU), supervised by [*Prof. Ka-Ho Chow*](https://khchow.com/) and [*Prof. Siu-Ming Yiu*](https://www.cs.hku.hk/index.php/people/academic-staff/smyiu). Prior to this, I earned my M.Sc. degree in CS from HKU while working as a Research Assistant in the same lab.

Before joining HKU, I was a visiting student at [PR-Lab@NJU](https://prlab-nju.com/) under the supervision of [*Prof. Yueming Lyu*](https://yueming-ai.top/) and [*Dr. Yi Liu*](https://scholar.google.com/citations?view_op=list_works&hl=zh-CN&hl=zh-CN&user=RNNNv7QAAAAJ&sortby=pubdate). I obtained my B.Eng. degree at [School of Cyber Science and Engineering](https://scs.njust.edu.cn/), [Nanjing University of Science and Technology (NJUST)](https://www.njust.edu.cn/) advised by [*Prof. Zhichao Lian*](https://gsmis.njust.edu.cn/open/TutorInfo.aspx?dsbh=M3kK3EWHXJc6xzMaFrhOQA==&yxsh=z70ppxVSQAs=&zydm=SwsWR9zpmmw=) and [*Dr. Shuangquan Zhang*](https://jszy.njust.edu.cn/wlkjaq/zsq/list.psp). In addition, I had a wonderful time at [Tencent](https://www.tencent.com/zh-cn/) exploring AI governance, security, and privacy.

My research interests mainly focus on the security and privacy of trustworthy large models, including jailbreaking, poisoning, membership inference, data extraction, backdoor (...) attacks and developing effective defenses to secure LLM, RAG, Agent systems, etc.

<!--
🥺 I am seeking a <span style="color: red;">PhD</span> opportunity starting in Fall 2026 or Spring 2027.

My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>).


- *2025.06*: My undergraduate thesis passed and was rated as *Excellent*!
- *2026.07*: I received Ph.D. offer from HKU, will continue my study here!
-->

# 🔥 News
- *2026.11*: Confundo has been featured by the Croucher Foundation. <a href="https://github.com/HKU-TASR/Confundo" target="_blank">[code]</a> <a href="https://croucher.org.hk/en/news/how-ai-answers-can-mislead-even-with-sources" target="_blank">[Link]</a>
- *2026.06*: 🎉🎉 *Confundo*, an RL-based RAG poisoning attack, has been accepted to **USENIX Security'26**! *(362/3028 ≈ 12.0%)*
- *2025.08*: 🎉🎉 *MirrorMind*, an agentic interview simulator, has been accepted to **ADMA'25**!
- *2025.06*: I graduated from NJUST, and was honored with *Outstanding Graduate*!
- *2025.01*: I received a scholarship of RMB 30,000 from CUHK-SZ!
- *2024.12*: I completed my internship at Tencent, thanks to my mentor and colleagues!

# 📝 Selected Publications
**Note:** $\clubsuit$ means *co-first author*, and $\dagger$ means *coresponding author*.

![](https://img.shields.io/badge/SEC%2726-green) **Haoyang Hu**, Zhejun Jiang, Yueming Lyu, Junyuan Zhang, Yi Liu, and Ka-Ho Chow, *"Confundo: Learning to Generate Robust Poison for Practical RAG Systems."* The 35th USENIX Security Symposium, Baltimore, MD, USA. *(362/3028)* <a href="https://www.usenix.org/system/files/usenixsecurity26-hu-haoyang.pdf" target="_blank">[paper]</a> <a href="https://github.com/HKU-TASR/Confundo" target="_blank">[code]</a> <a href="https://www.promptfoo.dev/lm-security-db/vuln/context-robust-rag-poisoning-90c112bc" target="_blank">[promptfoo]</a> <a href="https://github.com/HKU-TASR/Confundo" target="_blank">[code]</a> <a href="https://croucher.org.hk/en/news/how-ai-answers-can-mislead-even-with-sources" target="_blank">[Croucher Foundation]</a>

![](https://img.shields.io/badge/ADMA%2725-green) Shiwen Liu, Xu Dong, **Haoyang Hu$^\dagger$**, and Di Wu. *"MirrorMind: A Dual-Agent AI Interview Simulator Powered by LLMs."* The 21st International Conference on Advanced Data Mining and Applications, Kyoto, Japan. <a href="https://dl.acm.org/doi/10.1007/978-981-95-3456-2_26" target="_blank">[paper]</a> <a href="https://github.com/ShvenLyons/MirrorMind" target="_blank">[code]</a>

<!--
![](https://img.shields.io/badge/CyberSciTech%2724-green) Yican Geng, **Haoyang Hu$^\clubsuit$**, Zhaoxuan Ge, and Zhichao Lian. *"Network Intrusion Detection Algorithm Based on LightGBM Model and Improved Particle Swarm Optimization."* The 9th IEEE Cyber Science and Technology Congress, Boracay Island, Malay, Philippines.
-->

<!--
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Deep Residual Learning for Image Recognition](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020**
-->

# 📖 Educations
- *2026.10 - present*: Ph.D. in Computer Science, [TASR-Lab](https://github.com/HKU-TASR), [HKU](https://www.hku.hk/), supervised by [Prof. Ka-Ho Chow](https://khchow.com/) and [Prof. Siu-Ming Yiu](https://www.cs.hku.hk/index.php/people/academic-staff/smyiu).
- *2025.09 - 2026.12*: M.Sc. in Computer Science, [HKU](https://www.hku.hk/), supervised by [Prof. Ka-Ho Chow](https://khchow.com/).
- *2025.03 - 2025.08*: Visiting Student, [PR-Lab](https://prlab-nju.com/), [NJU](https://www.nju.edu.cn/), supervised by [Prof. Yueming Lyu](https://yueming-ai.top/) and [Dr. Yi Liu](https://scholar.google.com/citations?view_op=list_works&hl=zh-CN&hl=zh-CN&user=RNNNv7QAAAAJ&sortby=pubdate).
- *2021.09 - 2025.06*: B.Eng. in Cyber Science and Engineering, [NJUST](https://www.njust.edu.cn/), supervised by [Prof. Zhichao Lian](https://gsmis.njust.edu.cn/open/TutorInfo.aspx?dsbh=M3kK3EWHXJc6xzMaFrhOQA==&yxsh=z70ppxVSQAs=&zydm=SwsWR9zpmmw=) and [Dr. Shuangquan Zhang](https://jszy.njust.edu.cn/wlkjaq/zsq/list.psp).

<!--
# 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)


- *2023.12*: **First Prize** at National College Student Data Analysis Competition
- *2023.11*: **Third Prize** at National Cryptography Technology Competition
- *2023.09 & 2023.03 & 2022.09*: ***Third Prize*** at Outstanding Student Scholarship, NJUST
- *2022.11*: ***Sports activist***, NJUST
- *2022.11*: ***Runner-up*** at Badminton Team Championship, NJUST
-->

# 🎖 Honors and Awards
- *2026.06*: ***DeltaX Fellowship***, HKU
- *2025.04*: ***Outstanding Graduate***, NJUST
- *2025.03 & 2024.09 & 2024.03*: ***First Prize*** at Outstanding Student Scholarship, NJUST
- *2025.03 & 2024.09*: ***Success Scholarship***, NJUST
- *2024.09 & 2024.04*: ***Outstanding Class Cadre***, NJUST
- *2024.03*: ***Beyond Scholarship***, NJUST
- *2023.11*: ***Merit Student***, NJUST

# 🎨 Miscs
### 💻 Work Experiences
- *2025.09 - 2026.09*: Research Assistant, *[TASR-Lab](https://github.com/HKU-TASR)*, HKU
- *2025.03 - 2025.08*: Research Assistant, *[PR-Lab](https://prlab-nju.com/)*, NJU
- *2024.04 - 2025.08*: Startup, Nebulorix
- *2024.09 - 2024.12*: Intern, *ESG Coordination Office (ECO Lab)*, Tencent
- *2024.01 - 2024.02*: Intern, *Cloud Network Maintenance Center*, China Telecom
- *2023.07 - 2023.08*: Intern, *Judicial Appraisal Institute*, CINGHOO
- *2022.07 - 2022.08*: Intern, *DarkArmor Lab*, MoreSec

### 🤖 Robotics
I have participated in 8 seasons of VEX-EDR (now known as [VEX-V5](https://www.vexrobotics.com/v5)) robotics competitions, selected awards including:
* ![](https://img.shields.io/badge/2018-Beijing,%20China-blue) **First Prize 🏆** at *World Robot Conference Contest (WRCC 2018)*.
* ![](https://img.shields.io/badge/2018-Beijing,%20China-blue) **Second Runner-up 🥉** at *World Robot Conference Contest (WRCC 2018)*.
* ![](https://img.shields.io/badge/2016-Xi'an,%20China-blue) **Runner-up 🥈** at *National VEX Robotics Engineering Challenge*.
* ![](https://img.shields.io/badge/2016-Louisville,%20USA-blue) **Glod Award 🏆** at *VEX World Championship*.
* ![](https://img.shields.io/badge/2015-Melbourne,%20Australia-blue) **Glod Award 🏆** at *Asia-Pacific Robotics Championship*.
* ![](https://img.shields.io/badge/2015-Weihai,%20China-blue) **Champion 🥇** at *National VEX Robotics Engineering Challenge*.
* ![](https://img.shields.io/badge/2015-Weihai,%20China-blue) **First Prize 🏆** at *National VEX Robotics Engineering Challenge*.

### 🌠 Students’ Activities
- *2024 - 2025*: Permanent Representatives, Student Congress, NJUST
- *2021 - 2025*: Secretary of the Reunion Branch, Major of 2021 in Cyber Science and Engineering, NJUST
- *2021 - 2025*: Team Member, Basketball Team of the School of Cyber Science and Engineering, NJUST
- *2021 - 2025*: Team Member, Badminton Team of the School of Cyber Science and Engineering, NJUST
- *2022 & 2023*: Team Leader, Summer Social Practice Activity (provincial core project)
