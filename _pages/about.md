---
permalink: /
layout: archive
hide_title: true
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<head>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
</head>

{% include base_path %}

<header class="site-hero">
    <h1>Ruofan Liu (刘若凡)</h1>
    <p class="site-hero__subtitle">Research Fellow in Computer Science, National University of Singapore</p>
    <p class="site-hero__links">
      <a href="{{ base_path }}/files/Ruofan_Liu_CV.pdf"><i class="fa fa-file-pdf"></i> Curriculum Vitae</a>
      &nbsp;·&nbsp;
      <a href="https://scholar.google.com/citations?user=g2M2UwsAAAAJ&hl=en"><i class="fa fa-graduation-cap"></i> Google Scholar</a>
      &nbsp;·&nbsp;
      <a href="https://github.com/lindsey98/"><i class="fa fa-github"></i> GitHub</a>
      &nbsp;·&nbsp;
      <a href="https://orcid.org/0009-0002-9440-3152"><i class="fa fa-id-badge"></i> ORCID</a>
      &nbsp;·&nbsp;
      <a href="mailto:liu.ruofan16@u.nus.edu"><i class="fa fa-envelope"></i> Email</a>
    </p>
</header>

<section class="intro">
  <p>
    I am a Research Fellow in Computer Science at the National University of Singapore (NUS).
    I received my Ph.D. in Computer Science from NUS in 2024, under the supervision of
    <a href="https://www.comp.nus.edu.sg/~dongjs/">Prof. Jin Song Dong</a>,
    and my B.S. in Statistics from NUS in 2020.
    My work has been published at top-tier venues in security, software engineering, and machine learning,
    including USENIX Security, ACM CCS, ISSTA, NeurIPS, and ICLR.
  </p>
  <p>
    My research is about security in the age of AI. AI is changing both who attacks and who gets attacked.
    On one side, attackers use <strong>AI as a weapon</strong>. Generative models let them produce convincing
    phishing pages, emails, and scams at almost no cost, faster than existing defenses can adapt.
    On the other side, AI systems themselves come <strong>under attack</strong>. As people let AI agents read emails,
    browse the web, and act on their behalf, attackers can manipulate these agents through the content they read.
    I build defenses for both sides, and I care about turning them into systems that work in practice.
    Our phishing detection systems have been deployed on live traffic at Singtel and integrated into the Huawei HarmonyOS browser.
  </p>
  <p id="research-interests">
    My research aims to protect both people and AI systems, specializing in two areas:
  </p>
  <ol>
    <li><strong>AI Misuse (AI for Security)</strong>: Defending people against AI-powered attacks, such as phishing and online scams.
    I build detection systems that verify whether a website or a message really comes from who it claims to be, and explain the decision to users.</li>
    <li><strong>AI Security (Security for AI)</strong>: Defending AI models and agents against attacks that manipulate them, such as prompt injection.
    I study how to make agents follow their users' instructions while safely handling untrusted content from the web, tools, and memory.</li>
  </ol>
  <p>
    <strong>Contact</strong>: <a href="mailto:liu.ruofan16@u.nus.edu">liu.ruofan16@u.nus.edu</a>
  </p>
</section>

<section class="stats-bar">
  <a class="stat-badge" href="https://scholar.google.com/citations?user=g2M2UwsAAAAJ&amp;hl=en" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Citations-800%2B-0046d5?style=flat-square&amp;labelColor=2d3436&amp;logo=googlescholar&amp;logoColor=white" alt="Google Scholar citations"></a>
</section>

<section class="profile-section openings" id="openings">
  <h2>🎓 Openings</h2>
  <div class="openings-box">
    <p>
      <strong>I will be joining the Global College at Shanghai Jiao Tong University (SJTU) in February 2027.</strong>
      I am looking for self-motivated students to work with me on
      <strong>online anti-fraud</strong> and <strong>AI agent security</strong>
      (see <a href="#research-interests">research areas</a> above).
    </p>
    <p><strong>Positions.</strong> I have openings for:</p>
    <ul>
      <li>Master's students,</li>
      <li>international students,</li>
      <li>Ph.D. students starting in Summer 2027.</li>
    </ul>
    <p><strong>Requirements.</strong></p>
    <ul>
      <li>A major in computer science, cyberspace security, software engineering, automation, communications, mathematics, statistics, or a related field.</li>
      <li>Solid programming skills in Python, and familiarity with machine learning or deep learning.</li>
      <li>Interest in large language models and agent security, and willingness to run hands-on experiments.</li>
      <li>Passion for research, and good English reading and writing skills.</li>
    </ul>
    <p>
      <strong>How to apply.</strong> Please email me at <a href="mailto:liu.ruofan16@u.nus.edu">liu.ruofan16@u.nus.edu</a>
      with the subject line <strong>[Prospective Student] Your Name</strong>, and include your CV, your transcript,
      and a short note on which research area interests you and why.
    </p>
  </div>
</section>

<section class="profile-section news">
  <h2>🔥 News</h2>
  <ul class="news-list">
    <li><em>2026.12</em> &mdash; I will be joining the Global College at Shanghai Jiao Tong University in February 2027, and I am looking for Master's and Ph.D. students. See <a href="#openings">Openings</a>.</li>
    <li><em>2026.12</em> &mdash; I will serve as the Publications Chair of ISSTA 2027 and as a PC member of FSE 2027.</li>
    <li><em>2026.08</em> &mdash; Our paper <em>"PiMRef: Deducing Ever-evolving Spear-phishing Emails with Knowledge Base Invariants"</em> is accepted at ACM CCS 2026!</li>
    <li><em>2026.06</em> &mdash; Our paper <em>"DRIP: Defending Prompt Injection via Token-wise Representation Editing and Residual Fusion"</em> is accepted at ACM CCS 2026!</li>
    <li><em>2026.06</em> &mdash; Our paper <em>"XSearch: Explainable Code Search via Concept-to-Code Alignment"</em> is accepted at ISSTA 2026!</li>
  </ul>
</section>

<section class="profile-section publications">
<h2>📝 Selected Publications</h2>

<h3 class="pub-group">AI Misuse (AI for Security)</h3>
<ul class="pub-list">

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/pimref-thumb.png" class="image-popup" title="PimRef"><img src="images/pimref-thumb.png" alt="PimRef"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">ACM CCS 2026</span>
    <span class="pub-authors"><b>Ruofan Liu</b>, Yun Lin, Yuxin Wang, Xiwen Teoh, Zhenkai Liang, Gongshen Liu, Haojin Zhu, and Jin Song Dong.</span>
    <span class="pub-title">PiMRef: Deducing Ever-evolving Spear-phishing Emails with Knowledge Base Invariants</span>
    <div class="pub-links">
      <a href="{{ base_path }}/files/pimref_paper.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="{{ base_path }}/files/Pimref_Supplementary.pdf"><i class="fa fa-file-pdf"></i>Supplementary Materials</a>
      <a href="https://github.com/lindsey98/PhishEmail"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/lindsey98/PhishEmail/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/lindsey98/PhishEmail?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
    </div>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/halligan-thumb.png" class="image-popup" title="Halligan"><img src="images/halligan-thumb.png" alt="Halligan"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">USENIX Security 2025</span>
    <span class="pub-authors">Xiwen Teoh, Yun Lin, Siqi Li, <b>Ruofan Liu</b>, Avi Sollomoni, Yaniv Harel, and Jin Song Dong.</span>
    <span class="pub-title">Are CAPTCHAs Still Bot-hard? Generalized Visual CAPTCHA Solving with Agentic Vision Language Model</span>
    <div class="pub-links">
      <a href="https://www.usenix.org/system/files/usenixsecurity25-teoh.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="https://zenodo.org/records/15580923"><i class="fa fa-code"></i>Code</a>
    </div>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/phishllm-thumb.png" class="image-popup" title="PhishLLM"><img src="images/phishllm-thumb.png" alt="PhishLLM"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">USENIX Security 2024</span>
    <span class="pub-authors"><b>Ruofan Liu</b>, Yun Lin, Xiwen Teoh, Gongshen Liu, Zhiyong Huang, and Jin Song Dong.</span>
    <span class="pub-title">Less Defined Knowledge and More True Alarms: Reference-based Phishing Detection without a Pre-defined Reference List</span>
    <div class="pub-links">
      <a href="https://www.usenix.org/system/files/usenixsecurity24-liu-ruofan.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="https://github.com/code-philia/PhishLLM/"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/code-philia/PhishLLM/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/code-philia/PhishLLM?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
      <a href="https://youtu.be/FwnLaJ-wglA?si=ruEkPpsR8waWC1Jn"><i class="fa fa-youtube-play" style="color:red"></i>Video</a>
    </div>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/phishdecloaker-thumb.png" class="image-popup" title="PhishDecloaker"><img src="images/phishdecloaker-thumb.png" alt="PhishDecloaker"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">USENIX Security 2024</span>
    <span class="pub-authors">Xiwen Teoh, Yun Lin, <b>Ruofan Liu</b>, Zhiyong Huang and Jin Song Dong.</span>
    <span class="pub-title">PhishDecloaker: Detecting CAPTCHA-cloaked Phishing Websites via Hybrid Vision-based Interactive Models</span>
    <div class="pub-links">
      <a href="https://www.usenix.org/system/files/usenixsecurity24-teoh.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="https://github.com/code-philia/PhishDecloaker"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/code-philia/PhishDecloaker/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/code-philia/PhishDecloaker?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
      <a href="https://x.com/llmhyy/status/1801445397321420979"><i class="fa fa-youtube-play" style="color:red"></i>Video</a>
    </div>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/dynaphish-thumb.png" class="image-popup" title="DynaPhish"><img src="images/dynaphish-thumb.png" alt="DynaPhish"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">USENIX Security 2023</span>
    <span class="pub-authors"><b>Ruofan Liu</b>, Yun Lin, Yifan Zhang, Penn Han Lee, and Jin Song Dong.</span>
    <span class="pub-title">Knowledge Expansion and Counterfactual Interaction for Reference-Based Phishing Detection</span>
    <div class="pub-links">
      <a href="https://www.usenix.org/system/files/usenixsecurity23-liu-ruofan.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="https://github.com/code-philia/Dynaphish"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/code-philia/Dynaphish/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/code-philia/Dynaphish?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
      <a href="https://youtu.be/L-JrFWSnss0?si=eRiHFl5tkAq4VavB"><i class="fa fa-youtube-play" style="color:red"></i>Video</a>
    </div>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/phishintention-thumb.png" class="image-popup" title="PhishIntention"><img src="images/phishintention-thumb.png" alt="PhishIntention"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">USENIX Security 2022</span>
    <span class="pub-authors"><b>Ruofan Liu</b>, Yun Lin, Xianglin Yang, Siang Hwee Ng, Dinil Mon Divakaran, Jin Song Dong.</span>
    <span class="pub-title">Inferring Phishing Intention via Webpage Appearance and Dynamics: A Deep Vision Based Approach</span>
    <div class="pub-links">
      <a href="https://www.usenix.org/system/files/sec22-liu-ruofan.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="https://github.com/lindsey98/PhishIntention"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/lindsey98/PhishIntention/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/lindsey98/PhishIntention?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
      <a href="https://youtu.be/yU7FrlSJ818"><i class="fa fa-youtube-play" style="color:red"></i>Video</a>
    </div>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/phishpedia-thumb.png" class="image-popup" title="Phishpedia"><img src="images/phishpedia-thumb.png" alt="Phishpedia"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">USENIX Security 2021</span>
    <span class="pub-authors">Yun Lin#, <b>Ruofan Liu</b>#, Dinil Mon Divakaran, Jun Yang Ng, Qing Zhou Chan, Yiwen Lu, Yuxuan Si, Fan Zhang, Jin Song Dong.</span>
    <span class="pub-title">Phishpedia: A Hybrid Deep Learning Based Approach to Visually Identify Phishing Webpages</span>
    <div class="pub-links">
      <a href="https://www.usenix.org/system/files/sec21-lin.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="https://github.com/lindsey98/Phishpedia"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/lindsey98/Phishpedia/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/lindsey98/Phishpedia?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
      <a href="https://youtu.be/ZQOH1RW5DmY"><i class="fa fa-youtube-play" style="color:red"></i>Video</a>
    </div>
  </div>
</li>

</ul>

<h3 class="pub-group">AI Security (Security for AI)</h3>
<ul class="pub-list">

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/drip-thumb.png" class="image-popup" title="DRIP"><img src="images/drip-thumb.png" alt="DRIP"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">ACM CCS 2026</span>
    <span class="pub-authors"><b>Ruofan Liu</b>, Yun Lin, Zhiyong Huang, and Jin Song Dong.</span>
    <span class="pub-title">DRIP: Defending Prompt Injection via Token-wise Representation Editing and Residual Fusion</span>
    <div class="pub-links">
      <a href="{{ base_path }}/files/DRIP_paper.pdf"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="{{ base_path }}/files/DRIP_Supplementary.pdf"><i class="fa fa-file-pdf"></i>Supplementary Materials</a>
      <a href="https://github.com/lindsey98/PromptInjection"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/lindsey98/PromptInjection/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/lindsey98/PromptInjection?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
    </div>
  </div>
</li>

</ul>
<p style="font-size: 0.92em;">See the <a href="{{ base_path }}/publications/">full list of publications</a>.</p>
</section>

<section class="profile-section awards">
<h2>🏆 Awards</h2>
  <ul>
  <li><em>2024.</em> Best PhD Thesis Honourable Mention, National University of Singapore</li>
  <li><em>2024.</em> Dean's Graduate Research Excellence Award, National University of Singapore</li>
  <li><em>2021.</em> Research Achievement Award, National University of Singapore</li>
  <li><em>2025.</em> CCF ChinaSoft 2025 Prototype System Competition, First Place (Rank 1/22)</li>
  <li><em>2025.</em> CAICT Outstanding Case, 1st "Intelligent Software Testing Pioneer" Program (中国信息通信研究院首届智能化软件测试领航者典型案例)</li>
  <li><em>2025.</em> China International College Students' Innovation Competition (中国国际大学生创新大赛), National Silver Medal (top 0.01% of 6.19M projects) and First Place in the Southeast Asia region</li>
  <li><em>2024.</em> China International College Students' Innovation Competition (中国国际大学生创新大赛), National Bronze Medal (top 0.04%) and Silver Medal in the Shanghai region</li>
  <li><em>2020.</em> Top student of NUS Statistics Batch 2020, with the Saw Swee Hock Gold Medal, Lijen Industrial Development Medal, NTUC Medal, and SNAS Award</li>
  </ul>
</section>

<section class="profile-section service">
  <h2>💪 Service</h2>
  <ul>
    <li><em>2027.</em> Publications Chair — ISSTA 2027.</li>
    <li><em>2027.</em> Program Committee — FSE 2027.</li>
    <li><em>2026.</em> Program Committee — FSE 2026, NDSS MADWeb 2026, and CIKM 2026.</li>
    <li><em>2025.</em> Senior Program Committee — CIKM 2025.</li>
    <li><em>2023.</em> Program Committee — 28th IEEE Pacific Rim International Symposium on Dependable Computing (PRDC 2023).</li>
    <li>Reviewer — AAAI, NeurIPS, ICLR, CVPR, and IEEE Transactions on Information Forensics &amp; Security (TIFS).</li>
  </ul>
</section>

<section class="profile-section talks">
  <h2>🎤 Talks</h2>
  <ul>
    <li>Invited talk on our Phishpedia and PhishIntention work, hosted by
    <a href="https://www.phanivadrevu.com/">Prof. Phani Vadrevu</a>.
    <a href="https://youtu.be/jw6Y1NbQHDM">[Video]</a></li>
  </ul>
</section>

<footer class="page-footer-note">
  <p>© 2026 Ruofan Liu. All rights reserved.</p>
</footer>
