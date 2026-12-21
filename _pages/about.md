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
    I am a Research Fellow at the National University of Singapore (NUS), where I also completed my Ph.D.
    under the supervision of <a href="https://www.comp.nus.edu.sg/~dongjs/">Prof. Jin Song Dong</a>.
    My research lies at the intersection of <strong>AI and security</strong>, covering both
    <strong>AI for Security</strong> and <strong>Security for AI</strong>.
  </p>
  <p>
    People and machines act on claims. A web page claims to come from a bank, an automated visitor claims to be human,
    and a tool output claims to be plain data. Attackers win when a claim does not match the facts and nobody checks.
    My research turns security defense into <strong>claim verification</strong>. Instead of learning what attacks look like,
    I check what is claimed against what can be verified. Attackers can reword a lure, but they cannot hide a claim
    that contradicts the facts.
  </p>
  <p>
    I have published 13 CCF-A papers (9 as first author), including 8 papers at USENIX Security and ACM CCS (6 as first author).
    Our phishing detectors are deployed on live traffic at Singtel, where they find more than 500 zero-day phishing sites
    per day at 98% precision, and are integrated into the Huawei HarmonyOS browser. I am the lead author of several widely used
    open-source systems, including
    <a href="https://github.com/lindsey98/Phishpedia">Phishpedia</a> and
    <a href="https://github.com/code-philia/PhishLLM">PhishLLM</a>.
  </p>
</section>

<section class="stats-bar">
  <a class="stat-badge" href="https://scholar.google.com/citations?user=g2M2UwsAAAAJ&amp;hl=en" target="_blank" rel="noopener"><img src="https://img.shields.io/badge/Citations-800%2B-0046d5?style=flat-square&amp;labelColor=2d3436&amp;logo=googlescholar&amp;logoColor=white" alt="Google Scholar citations"></a>
</section>

<section class="profile-section openings">
  <h2>🎓 Openings</h2>
  <div class="openings-box">
    <p>
      <strong>I am looking for self-motivated students to work with me</strong> on
      <strong>online anti-fraud</strong> and <strong>AI agent security</strong>
      (see <a href="#research-interests">Research Interests</a> below).
      Students with a background in security, machine learning, or software engineering are all welcome.
    </p>
    <p>
      If you are interested, please email me at <a href="mailto:liu.ruofan16@u.nus.edu">liu.ruofan16@u.nus.edu</a>
      with your CV and transcript, and a short note on the topics you would like to work on.
    </p>
  </div>
</section>

<section class="profile-section research" id="research-interests">
  <h2>🔬 Research Interests</h2>
  <p>
    I study security at the meeting point of three parties: attackers, users, and AI agents.
    Each edge of the triangle is one research direction.
  </p>
  <figure class="research-figure">
    <a href="images/research-landscape.png" class="image-popup" title="Research landscape"><img src="images/research-landscape.png" alt="Research landscape: attackers, users, and AI agents"></a>
  </figure>
  <ul class="research-list">
    <li>
      <span class="research-title">Reference-based Phishing and Scam Detection</span>
      <span class="research-tag">AI misuse</span>
      <p>Detecting phishing websites and emails by checking the identity they claim against reference facts.
      A page that shows a bank logo but is hosted on an unrelated domain exposes a contradiction that no rewording can hide.</p>
      <p class="research-works">Phishpedia (USENIX Security'21), PhishIntention (USENIX Security'22), DynaPhish (USENIX Security'23), PhishLLM (USENIX Security'24), PiMRef (ACM CCS'26)</p>
    </li>
    <li>
      <span class="research-title">Human-like GUI Agents at the Human/Bot Boundary</span>
      <span class="research-tag">AI as a human-like actor</span>
      <p>Building vision-language agents that solve CAPTCHAs, both to unmask phishing hidden behind them
      and to test whether visual puzzles still separate humans from bots.</p>
      <p class="research-works">PhishDecloaker (USENIX Security'24), Halligan (USENIX Security'25)</p>
    </li>
    <li>
      <span class="research-title">Security of LLM Agents</span>
      <span class="research-tag">AI under attack</span>
      <p>Defending LLM agents against indirect prompt injection by separating the user's instruction
      from untrusted data inside the model, so that data informs the task but never commands it.</p>
      <p class="research-works">DRIP (ACM CCS'26)</p>
    </li>
  </ul>
  <h3>Ongoing and Future Directions</h3>
  <ul class="research-list">
    <li>
      <span class="research-title">Online Anti-Fraud</span>
      <span class="research-tag">protecting people</span>
      <p>Moving from single pages and emails to the whole scam process: multi-turn scams such as investment and romance scams,
      human factors behind why people trust a scam, and crypto and interface deception where what a user sees differs from what they sign.</p>
    </li>
    <li>
      <span class="research-title">Agent Security</span>
      <span class="research-tag">protecting AI agents</span>
      <p>Protecting agents that shop, log in, and operate computers for their users: scams against agents such as fake shops and payment pages,
      poisoned tools and long-term memory, and injection beyond text through screens and physical signs.</p>
    </li>
  </ul>
  <p style="font-size: 0.92em;">
    I have also worked on trustworthy and explainable deep learning (NeurIPS'22, ICLR'26, AAAI'22, IJCAI'22, ICSE'23)
    and software engineering (ISSTA'25, ISSTA'26).
  </p>
</section>

<section class="profile-section education">
<h2>📚 Education</h2>
  <ul>
  <li><em>2024.10 – Present.</em> Research Fellow in Computer Science, National University of Singapore (NUS). Research interest: AI for Web Security and LLM Security.</li>
  <li><em>2021.01 – 2024.10.</em> Ph.D. in Computer Science, National University of Singapore (NUS). Supervisor: <a href="https://www.comp.nus.edu.sg/~dongjs/">Prof. Jin Song Dong</a>. Best PhD Thesis Honourable Mention.</li>
  <li><em>2016.08 – 2020.06.</em> B.S. in Statistics, National University of Singapore (NUS). GPA 4.98/5.0, ranked 1st in the cohort. FYP Supervisor: <a href="https://alexxthiery.github.io/">Prof. Alexandre Thiéry</a>.</li>
  </ul>
</section>

<section class="profile-section news">
  <h2>🔥 News</h2>
  <ul class="news-list">
    <li><em>2026</em> &mdash; I am looking for self-motivated students to work on online anti-fraud and AI agent security. See <a href="#research-interests">Research Interests</a>.</li>
    <li><em>2026</em> &mdash; I will serve as the Publications Chair of ISSTA 2027 and as a PC member of FSE 2027.</li>
    <li><em>2026</em> &mdash; Our paper <em>"PiMRef: Deducing Ever-evolving Spear-phishing Emails with Knowledge Base Invariants"</em> is accepted at ACM CCS 2026!</li>
    <li><em>2026</em> &mdash; Our paper <em>"DRIP: Defending Prompt Injection via Token-wise Representation Editing and Residual Fusion"</em> is accepted at ACM CCS 2026!</li>
    <li><em>2026</em> &mdash; Our paper <em>"XSearch: Explainable Code Search via Concept-to-Code Alignment"</em> is accepted at ISSTA 2026!</li>
  </ul>
</section>

<section class="profile-section publications">
<h2>📝 Selected Publications</h2>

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

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/guipilot.png" class="image-popup" title="GUIPilot"><img src="images/guipilot.png" alt="GUIPilot"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">ISSTA 2025</span>
    <span class="pub-authors"><b>Ruofan Liu</b>, Xiwen Teoh, Yun Lin, Guanjie Chen, Ruofei Ren, Denys Poshyvanyk, and Jin Song Dong.</span>
    <span class="pub-title">GUIPilot: A Consistency-based Mobile GUI Testing Approach for Detecting Application-specific Bugs</span>
    <div class="pub-links">
      <a href="https://conf.researchr.org/details/issta-2025/issta-2025-papers/34/GUIPilot-A-Consistency-based-Mobile-GUI-Testing-Approach-for-Detecting-Application-s"><i class="fa fa-file-pdf"></i>Paper</a>
      <a href="https://github.com/code-philia/GUIPilot"><i class="fa fa-github"></i>Code</a>
      <a class="star-badge-link" href="https://github.com/code-philia/GUIPilot/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/code-philia/GUIPilot?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a>
      <a href="https://www.youtube.com/watch?v=V-MmsoIis_U"><i class="fa fa-youtube-play" style="color:red"></i>Video</a>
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
<p style="font-size: 0.92em;">See the <a href="{{ base_path }}/publications/">full list of publications</a>.</p>
</section>

<section class="profile-section service">
   <h2>⚒️ Tools and Systems</h2>
        <ul>
            <li><a href="https://github.com/lindsey98/Phishpedia" class="tool-name">Phishpedia</a>: the first reference-based phishing website detector. <a class="star-badge-link" href="https://github.com/lindsey98/Phishpedia/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/lindsey98/Phishpedia?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a></li>
            <li><a href="https://github.com/lindsey98/PhishIntention" class="tool-name">PhishIntention</a>: a reference-based phishing detector modelling both brand intention and credential-taking intention. <a class="star-badge-link" href="https://github.com/lindsey98/PhishIntention/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/lindsey98/PhishIntention?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a></li>
            <li><a href="https://github.com/code-philia/Dynaphish" class="tool-name">DynaPhish</a>: a complementary module for reference-based phishing detectors with brand knowledge expansion and counterfactual interaction. <a class="star-badge-link" href="https://github.com/code-philia/Dynaphish/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/code-philia/Dynaphish?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a></li>
            <li><a href="https://github.com/code-philia/PhishLLM" class="tool-name">PhishLLM</a>: an LLM-empowered phishing detector. <a class="star-badge-link" href="https://github.com/code-philia/PhishLLM/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/code-philia/PhishLLM?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a></li>
            <li><a href="https://github.com/lindsey98/Influence_function_metric_learning" class="tool-name">Influence4Metric</a>: an influence-function-based explanation and debugging tool for deep metric learning tasks. <a class="star-badge-link" href="https://github.com/lindsey98/Influence_function_metric_learning/stargazers" target="_blank" rel="noopener"><img class="star-badge" src="https://img.shields.io/github/stars/lindsey98/Influence_function_metric_learning?style=flat-square&amp;logo=github&amp;logoColor=white&amp;label=stars&amp;color=0046d5" alt="GitHub stars"></a></li>
        </ul>
</section>

<section class="profile-section awards">
<h2>🏆 Awards</h2>
  <ul>
  <li><em>2025.</em> CAICT (China Academy of Information and Communications Technology) — Outstanding Case, 1st "Intelligent Software Testing Pioneer" Program <br> 中国信息通信研究院"首届智能化软件测试领航者典型案例"</li>
  <li><em>2025.</em> CCF ChinaSoft 2025 Prototype System Competition — First Place (Rank 1/22)</li>
  <li><em>2025.</em> China International College Students' Innovation Competition 2025 (Higher-Education Main Track) — National Silver Medal (top 0.01% of 6.19M projects) <br> 中国国际大学生创新大赛2025（互联网+）高教主赛道全国银奖（全国前0.01%，共619万参赛项目）</li>
  <li><em>2025.</em> China International College Students' Innovation Competition 2025 (SEA) First Place <br> 中国国际大学生创新大赛2025（互联网+）国际项目东南亚赛区第一名</li>
  <li><em>2024.</em> China International College Students' Innovation Competition 2024 Bronze Medal <br> 中国国际大学生创新大赛2024（互联网+）国际项目全国铜奖（全国前0.04%）</li>
  <li><em>2024.</em> China International College Students' Innovation Competition 2024 (Shanghai) Silver Medal <br> 中国国际大学生创新大赛2024（互联网+）国际项目（上海赛区）专项赛银奖</li>
  <li><em>2024.</em> National University of Singapore Best PhD Thesis Honourable Mention</li>
  <li><em>2024.</em> National University of Singapore Dean's Graduate Research Excellence Award</li>
  <li><em>2021.</em> National University of Singapore Research Achievement Award in 2021/2022 Sem 1</li>
  <li><em>2020.</em> Top 1 student in NUS Statistics Batch 2020</li>
  <li><em>2020.</em> Lijen Industrial Development Medal (Best Academic Exercise/Projects in the Discipline) in Academic Year 2019</li>
  <li><em>2020.</em> NTUC Medal in Academic Year 2019</li>
  <li><em>2020.</em> Saw Swee Hock Gold Medal in the Academic Year 2019</li>
  <li><em>2020.</em> SNAS Award 2020 (Singapore National Academy of Science)</li>
  </ul>
</section>

<section class="profile-section patent">
<h2>🏷 Patents</h2>
<ul>
  <li><em>2025.</em> Yun Lin, Guanjie Chen, Ruofei Ren, <b>Ruofan Liu</b>, Xiwen Teoh, Yuting Chen, Feng Yu, We Huang, Jinming Li, Liuhua Gong, Lili Gu. <em>GUI Software Testing System and Method Based on Requirement Design Drafts.</em> <b>CN202510267792.7</b></li>
  <li><em>2020.</em> Yun Lin, <b>Ruofan Liu</b>, Dinil Mon Divakaran, Jun Yang Ng, and Jin Song Dong. <em>Phishpedia: Towards an Approach of Phishing Identification with Visual Explanation.</em> Provisional patent filed in Singapore (Trustwave, Singtel). <b>NO. 10202011155P</b></li>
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

<section class="profile-section contact">
    <h2>📞 Contact</h2>
    <ul>
      <li>Email: <a href="mailto:liu.ruofan16@u.nus.edu">liu.ruofan16@u.nus.edu</a></li>
      <li>ORCID: <a href="https://orcid.org/0009-0002-9440-3152">0009-0002-9440-3152</a></li>
      <li>CV: <a href="{{ base_path }}/files/Ruofan_Liu_CV.pdf">Ruofan_Liu_CV.pdf</a></li>
      <li>GitHub: <a href="https://github.com/lindsey98/">github.com/lindsey98</a></li>
      <li>Google Scholar: <a href="https://scholar.google.com/citations?user=g2M2UwsAAAAJ&hl=en">scholar.google.com</a></li>
    </ul>
</section>

<footer class="page-footer-note">
  <p>© 2026 Ruofan Liu. All rights reserved.</p>
</footer>
