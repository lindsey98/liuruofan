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
    {% comment %}<p class="site-hero__subtitle">Incoming Tenure-track Associate Professor, Global College, Shanghai Jiao Tong University</p>{% endcomment %}
    <p class="site-hero__links">
      <a href="{{ base_path }}/files/Ruofan_Liu_CV.pdf"><i class="fa fa-file-pdf"></i> Curriculum Vitae</a>
      &nbsp;·&nbsp;
      <a href="{{ base_path }}/files/Ruofan_Liu_Research_Statement.pdf"><i class="fa fa-file-pdf"></i> Research Statement</a>
    </p>
</header>

<section class="intro">
  <p>
    I am a Research Fellow in Computer Science at the National University of Singapore (NUS).
    {% comment %}
    I will be joining the <a href="https://gc.sjtu.edu.cn/">Global College at Shanghai Jiao Tong University (SJTU)</a>
    as a tenure-track Associate Professor in February 2027.
    {% endcomment %}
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
  <div class="vision-figs">
    <img loading="lazy" src="images/vision-ai-misuse.png" alt="AI Misuse: attackers use the agent as a weapon">
    <img loading="lazy" src="images/vision-ai-security.png" alt="AI Security: attackers target the agent">
  </div>
  <p>
    I also work on <strong>AI for Software Engineering</strong>, such as GUI testing and code search,
    and <strong>Explainable AI</strong>, such as debugging and visualizing how deep models learn.
  </p>
  <p>
    <strong>Contact</strong>: liu.ruofan16@u[dot]nus[dot]edu
  </p>
</section>

{% comment %}
<section class="profile-section openings" id="openings">
  <h2>🎓 Openings</h2>
  <div class="openings-box">
    <p>
      <strong>I will be joining the Global College at Shanghai Jiao Tong University (SJTU) as a tenure-track Associate Professor in February 2027.</strong>
      I am looking for self-motivated students to work with me on
      <strong>online anti-fraud</strong> and <strong>AI agent security</strong>
      (see <a href="#research-interests">research areas</a> above).
    </p>
    <p>
      <strong>Positions.</strong> I have openings for <strong>Master's students</strong> and <strong>Ph.D. students</strong> (Ph.D. admission starts from Summer 2027).
      International students are welcome.
    </p>
    <p><strong>Requirements.</strong></p>
    <ul>
      <li>A major in computer science, cyberspace security, software engineering, automation, communications, mathematics, statistics, or a related field.</li>
      <li>Solid programming skills in Python, and familiarity with machine learning or deep learning.</li>
      <li>Interest in large language models and agent security, and willingness to run hands-on experiments.</li>
      <li>Passion for research, and good English reading and writing skills.</li>
    </ul>
    <p>
      <strong>How to apply.</strong> Please email me at liu.ruofan16@u[dot]nus[dot]edu
      with the subject line <strong>[Prospective Student] Your Name</strong>, and include your CV, your transcript,
      and a short note on which research area interests you and why.
      Admission itself goes through SJTU Global College. Please see its official
      <a href="https://gc.sjtu.edu.cn/?p=69963">graduate admissions page</a> for the application process and deadlines.
    </p>
    <hr class="openings-divider">
    <p lang="zh-CN">
      <strong>招生信息。</strong>我将于 2027 年 2 月加入上海交通大学 Global College，担任长聘教轨副教授，
      招收<strong>硕士生</strong>和<strong>博士生</strong> (博士生自 2027 年夏季入学)，研究方向为网络反诈和 AI agent 安全，欢迎留学生申请。
      希望你来自计算机、网络空间安全、软件工程、数学统计等相关专业，有扎实的 Python 编程基础，了解机器学习，并对大模型和 Agent 安全有兴趣。
      有意者请将简历和成绩单发至 liu.ruofan16@u[dot]nus[dot]edu，标题写 [Prospective Student] 姓名。
      录取流程见 Global College 官网的<a href="https://gc.sjtu.edu.cn/?p=69963">研究生招生页面</a>。
    </p>
  </div>
</section>
{% endcomment %}

<section class="profile-section news">
  <h2>🔥 News</h2>
  <ul class="news-list">
    {% comment %}<li><em>2026.12</em> &mdash; I will be joining the Global College at Shanghai Jiao Tong University as a tenure-track Associate Professor in February 2027, and I am looking for Master's and Ph.D. students. See <a href="#openings">Openings</a>.</li>{% endcomment %}
    <li><em>2026.12</em> &mdash; I will serve as the Publications Chair of ISSTA 2027 and as a PC member of FSE 2027 and ASE 2027.</li>
    <li><em>2026.08</em> &mdash; Our paper <em>"PiMRef: Deducing Ever-evolving Spear-phishing Emails with Knowledge Base Invariants"</em> is accepted at ACM CCS 2026!</li>
    <li><em>2026.06</em> &mdash; Our paper <em>"DRIP: Defending Prompt Injection via Token-wise Representation Editing and Residual Fusion"</em> is accepted at ACM CCS 2026!</li>
    <li><em>2026.06</em> &mdash; Our paper <em>"XSearch: Explainable Code Search via Concept-to-Code Alignment"</em> is accepted at ISSTA 2026!</li>
  </ul>
</section>

<section class="profile-section publications">
<h2>📝 Research Works</h2>

<ul class="pub-list">

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/drip-teaser.gif" class="image-popup" title="Prompt injection defense"><img loading="lazy" src="images/drip-teaser.gif" alt="Prompt injection defense"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">AI Security</span>
    <span class="pub-title work-title">LLM Prompt Injection Defense</span>
    <p class="work-desc">LLM agents read emails, web pages, and tool outputs on behalf of their users. An attacker can hide an instruction in that content and take control of the agent. We build model-level defenses that teach the model to tell the user's instruction apart from instruction-like text inside the data, so the agent stays useful and still follows only its user.</p>
    <p class="work-refs">See <a href="{{ base_path }}/files/DRIP_paper.pdf">DRIP (CCS'26)</a>.</p>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/antiscam-teaser.gif" class="image-popup" title="Anti-Scam"><img loading="lazy" src="images/antiscam-teaser.gif" alt="Anti-Scam"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">AI Misuse</span>
    <span class="pub-title work-title">Anti-Scam</span>
    <p class="work-desc">Phishing pages, emails, and online scams borrow the identity of a trusted brand. Instead of learning what past attacks look like, we check the claimed identity against a knowledge base of real brands and their domains, and explain every alert. Our systems have been deployed on live traffic at Singtel and integrated into the Huawei HarmonyOS browser. We are extending the same claim-checking principle from phishing to broader online scams.</p>
    <p class="work-refs">See <a href="https://www.usenix.org/system/files/sec21-lin.pdf">Phishpedia (USENIX Security'21)</a>, <a href="https://www.usenix.org/system/files/sec22-liu-ruofan.pdf">PhishIntention (USENIX Security'22)</a>, <a href="https://www.usenix.org/system/files/usenixsecurity23-liu-ruofan.pdf">DynaPhish (USENIX Security'23)</a>, <a href="https://www.usenix.org/system/files/usenixsecurity24-liu-ruofan.pdf">PhishLLM (USENIX Security'24)</a>, <a href="{{ base_path }}/files/pimref_paper.pdf">PiMRef (CCS'26)</a>.</p>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/halligan-teaser.gif" class="image-popup" title="Computer Use Agent"><img loading="lazy" src="images/halligan-teaser.gif" alt="Computer Use Agent"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">AI Misuse</span>
    <span class="pub-title work-title">Computer Use Agent</span>
    <p class="work-desc">We build vision-language agents that operate a graphical interface the way a human does: they look at the screen, reason about the goal, and click, drag, and type. As a testbed, our agents solve visual CAPTCHAs in a general way. They unmask phishing sites hidden behind CAPTCHAs, and they show that visual puzzles alone no longer separate humans from bots.</p>
    <p class="work-refs">See <a href="https://www.usenix.org/system/files/usenixsecurity24-teoh.pdf">PhishDecloaker (USENIX Security'24)</a>, <a href="https://www.usenix.org/system/files/usenixsecurity25-teoh.pdf">Halligan (USENIX Security'25)</a>.</p>
  </div>
</li>

<li class="pub-item">
  <div class="pub-thumb">
    <a href="images/xsearch.png" class="image-popup" title="Explainable AI"><img loading="lazy" src="images/xsearch.png" alt="Explainable AI"></a>
  </div>
  <div class="pub-info">
    <span class="pub-venue">Other Directions</span>
    <span class="pub-title work-title">Explainable AI and Its Applications</span>
    <p class="work-desc">We build visual and interactive tools that explain how a deep model is trained and how the training data affects its predictions, and we apply these insights to software engineering tasks such as code search and GUI testing.</p>
    <p class="work-refs">See <a href="https://arxiv.org/pdf/2605.16046">XSearch (ISSTA'26)</a>, <a href="https://openreview.net/pdf?id=jSs8CDsF0A">TrainRef (ICLR'26)</a>, <a href="https://conf.researchr.org/details/issta-2025/issta-2025-papers/34/GUIPilot-A-Consistency-based-Mobile-GUI-Testing-Approach-for-Detecting-Application-s">GUIPilot (ISSTA'25)</a>, <a href="https://papers.neurips.cc/paper_files/paper/2022/file/3322a9a72a1707de14badd5e552ff466-Paper-Conference.pdf">Empirical Influence Function (NeurIPS'22)</a>, <a href="https://ojs.aaai.org/index.php/AAAI/article/view/20473">DeepVisualInsight (AAAI'22)</a>.</p>
  </div>
</li>

</ul>

<p style="font-size: 0.92em;">See the <a href="{{ base_path }}/publications/">full list of publications</a>.</p>

</section>

<section class="profile-section advice">
  <h2>💡 Advice for Students</h2>
  <p>How I do research, and what I hope students will learn to do:</p>
  <ul>
    <li><strong>Find the invariant.</strong> Attackers keep changing their strategies. Look for what the attacker cannot change, and build the defense on it.</li>
    <li><strong>Build systems that work in practice.</strong> Security research matters only when it protects real users. Each project should come with a working system and an open-source release.</li>
    <li><strong>Grow through collaboration.</strong> Good ideas are often sparked by discussions with people from different fields, and they should withstand the test of real deployment.</li>
  </ul>
  <p>Recommended reading:</p>
  <ul>
    <li>How to read a paper: <a href="http://ccr.sigcomm.org/online/files/p83-keshavA.pdf">How to Read a Paper</a> by S. Keshav.</li>
    <li>Why you would like to start (or not start) a Ph.D.: <a href="http://www.pgbovine.net/PhD-memoir.htm">The Ph.D. Grind</a> by Philip J. Guo.</li>
  </ul>
</section>

<section class="profile-section awards">
<h2>🏆 Awards</h2>
  <h3 class="pub-group">Academic</h3>
  <ul>
  <li><em>2024.</em> Best PhD Thesis Honourable Mention, National University of Singapore</li>
  <li><em>2024.</em> Dean's Graduate Research Excellence Award, National University of Singapore</li>
  <li><em>2021.</em> Research Achievement Award, National University of Singapore</li>
  <li><em>2020.</em> Top student of NUS Statistics Batch 2020, with the Saw Swee Hock Gold Medal, Lijen Industrial Development Medal, NTUC Medal, and SNAS Award</li>
  </ul>
  <h3 class="pub-group">Competitions</h3>
  <ul>
  <li><em>2025.</em> CCF ChinaSoft 2025 Prototype System Competition, First Place (Rank 1/22)</li>
  <li><em>2025.</em> CAICT Outstanding Case, 1st "Intelligent Software Testing Pioneer" Program (中国信息通信研究院首届智能化软件测试领航者典型案例)</li>
  <li><em>2025.</em> China International College Students' Innovation Competition (中国国际大学生创新大赛), National Silver Medal (top 0.01% of 6.19M projects) and First Place in the Southeast Asia region</li>
  <li><em>2024.</em> China International College Students' Innovation Competition (中国国际大学生创新大赛), National Bronze Medal (top 0.04%) and Silver Medal in the Shanghai region</li>
  </ul>
</section>

<section class="profile-section service">
  <h2>💪 Service</h2>
  <ul>
    <li><em>2027.</em> Publications Chair — ISSTA 2027.</li>
    <li><em>2027.</em> Program Committee — FSE 2027 and ASE 2027.</li>
    <li><em>2026.</em> Senior Program Committee — CIKM 2026.</li>
    <li><em>2026.</em> Program Committee — FSE 2026, NDSS MADWeb 2026, and HumSec 2026.</li>
    <li><em>2025.</em> Senior Program Committee — CIKM 2025.</li>
    <li><em>2023.</em> Program Committee — 28th IEEE Pacific Rim International Symposium on Dependable Computing (PRDC 2023).</li>
    <li>Reviewer — AAAI, NeurIPS, ICLR, CVPR, and IEEE Transactions on Information Forensics &amp; Security (TIFS).</li>
  </ul>
</section>
