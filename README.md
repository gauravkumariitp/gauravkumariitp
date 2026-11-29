from pathlib import Path
import zipfile, textwrap

root = Path("/mnt/data/gaurav-github-profile")
assets = root / "assets"
assets.mkdir(parents=True, exist_ok=True)

hero = r'''<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="270" viewBox="0 0 1000 270">
<defs>
 <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1"><stop stop-color="#071426"/><stop offset="1" stop-color="#142d4c"/></linearGradient>
 <linearGradient id="line" x1="0" x2="1"><stop stop-color="#39d0ff"/><stop offset="1" stop-color="#9b7bff"/></linearGradient>
 <filter id="glow"><feGaussianBlur stdDeviation="4" result="b"/><feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
</defs>
<rect width="1000" height="270" rx="22" fill="url(#bg)"/>
<g fill="none" stroke="#2e5c83" opacity=".35"><path d="M0 55H1000M0 110H1000M0 165H1000M0 220H1000M100 0V270M200 0V270M300 0V270M400 0V270M500 0V270M600 0V270M700 0V270M800 0V270M900 0V270"/></g>
<circle cx="835" cy="130" r="82" fill="none" stroke="#2c6a91" stroke-width="1.5"><animate attributeName="r" values="72;91;72" dur="5s" repeatCount="indefinite"/></circle>
<circle cx="835" cy="130" r="59" fill="none" stroke="#6b69d9" stroke-width="1.5" stroke-dasharray="8 8"><animateTransform attributeName="transform" type="rotate" from="0 835 130" to="360 835 130" dur="24s" repeatCount="indefinite"/></circle>
<g filter="url(#glow)" fill="none" stroke="url(#line)" stroke-width="3" stroke-linecap="round"><path d="M800 108L770 130L800 152M870 108L900 130L870 152M850 98L820 162"/></g>
<g fill="#70d8ff"><circle cx="835" cy="48" r="4"><animate attributeName="opacity" values=".2;1;.2" dur="2s" repeatCount="indefinite"/></circle><circle cx="917" cy="130" r="4"><animate attributeName="opacity" values="1;.2;1" dur="2.4s" repeatCount="indefinite"/></circle><circle cx="835" cy="212" r="4"><animate attributeName="opacity" values=".2;1;.2" dur="1.8s" repeatCount="indefinite"/></circle></g>
<text x="58" y="91" fill="#8ce4ff" font-family="monospace" font-size="17" letter-spacing="4">HELLO, WORLD! 👋</text>
<text x="55" y="143" fill="#ffffff" font-family="Arial,sans-serif" font-size="39" font-weight="700">GAURAV KUMAR VERMA</text>
<text x="58" y="179" fill="#b8cde3" font-family="Arial,sans-serif" font-size="19">AI &amp; Cybersecurity Student · IIT Patna</text>
<text x="58" y="222" fill="#61d6ff" font-family="monospace" font-size="14">LEARN  •  BUILD  •  SECURE</text>
<rect x="55" y="235" width="220" height="3" rx="2" fill="url(#line)"><animate attributeName="width" values="40;220;40" dur="4s" repeatCount="indefinite"/></rect>
</svg>'''

terminal = r'''<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="210" viewBox="0 0 1000 210">
<rect width="1000" height="210" rx="18" fill="#0b1220" stroke="#28415e"/>
<path d="M0 45H1000" stroke="#28415e"/>
<circle cx="27" cy="23" r="6" fill="#ff6b6b"/><circle cx="49" cy="23" r="6" fill="#ffd166"/><circle cx="71" cy="23" r="6" fill="#06d6a0"/>
<text x="95" y="28" fill="#9db4cc" font-family="monospace" font-size="13">gaurav@iitp: ~/profile</text>
<g font-family="monospace" font-size="18">
<text x="38" y="83" fill="#68d9ff">$ whoami</text><text x="175" y="83" fill="#e8f1ff">Gaurav Kumar Verma</text>
<text x="38" y="119" fill="#68d9ff">$ focus --current</text><text x="245" y="119" fill="#e8f1ff">Artificial Intelligence &amp; Cybersecurity</text>
<text x="38" y="155" fill="#68d9ff">$ skills --list</text><text x="195" y="155" fill="#e8f1ff">C · C++ · Python · Java · HTML · CSS · JavaScript</text>
<text x="38" y="188" fill="#68d9ff">$ </text><rect x="62" y="172" width="10" height="19" fill="#68d9ff"><animate attributeName="opacity" values="1;0;1" dur="1s" repeatCount="indefinite"/></rect>
</g></svg>'''

footer = r'''<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="105" viewBox="0 0 1000 105">
<defs><linearGradient id="g"><stop stop-color="#42d5ff"/><stop offset="1" stop-color="#a78bfa"/></linearGradient></defs>
<rect width="1000" height="105" rx="18" fill="#0b1728"/>
<path d="M0 2H1000" stroke="url(#g)" stroke-width="3"/>
<text x="500" y="48" text-anchor="middle" fill="#eaf4ff" font-family="Arial,sans-serif" font-size="22" font-weight="bold">Thanks for visiting my profile!</text>
<text x="500" y="76" text-anchor="middle" fill="#80dfff" font-family="monospace" font-size="14">Keep learning. Keep building. Keep exploring.</text>
<circle cx="150" cy="52" r="4" fill="#70d8ff"><animate attributeName="cy" values="52;35;52" dur="2s" repeatCount="indefinite"/></circle>
<circle cx="850" cy="52" r="4" fill="#a78bfa"><animate attributeName="cy" values="52;69;52" dur="2.3s" repeatCount="indefinite"/></circle>
</svg>'''

(assets/"hero.svg").write_text(hero)
(assets/"terminal.svg").write_text(terminal)
(assets/"footer.svg").write_text(footer)

readme = r'''<div align="center">

<img src="assets/hero.svg" width="100%" alt="Animated profile banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=61D6FF&center=true&vCenter=true&width=700&lines=Artificial+Intelligence+%26+Cybersecurity;Learning+to+build+useful+things;Curious+mind+%7C+Consistent+learner" alt="Typing animation"/>

</div>

## 👨‍💻 About Me

- 🎓 Student at **Indian Institute of Technology Patna**
- 🧠 Branch: **Artificial Intelligence and Cybersecurity**
- 🔐 Interested in AI, cybersecurity, software development and problem-solving.
- 🌱 Exploring programming, web technologies and practical project building.
- 🤝 Always ready to learn, collaborate and improve.

<img src="assets/terminal.svg" width="100%" alt="Animated terminal introduction"/>

## 🛠️ Languages & Technologies

<div align="center">
<img src="https://skillicons.dev/icons?i=c,cpp,python,java,html,css,js,git,github,vscode&theme=dark" alt="C, C++, Python, Java, HTML, CSS, JavaScript, Git, GitHub and VS Code"/>
</div>

## 🚀 Featured Project

### 🩺 Health Guide
A college group project designed to provide accessible health-related guidance and information.

- **Team:** 5 students
- **Project type:** College group project
- **My contribution:** Add your exact contribution here.
- **Repository:** Add your Health Guide repository URL here.

## 🎯 Current Focus

- Strengthening programming fundamentals in C, C++, Python and Java.
- Learning web development with HTML, CSS and JavaScript.
- Exploring Artificial Intelligence and Cybersecurity.
- Building projects and improving problem-solving skills.

## 📊 GitHub Analytics

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=gauravkumariitp&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=gauravkumariitp&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
<br/>
<img src="https://streak-stats.demolab.com?user=gauravkumariitp&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
<br/>
<img src="https://github-profile-trophy.vercel.app/?username=gauravkumariitp&theme=tokyonight&no-frame=true&no-bg=true&margin-w=8" alt="GitHub trophies"/>
</div>

## 🤝 Connect With Me

- 🐙 GitHub: [@gauravkumariitp](https://github.com/gauravkumariitp)
- 💼 LinkedIn: [Gaurav Kumar Verma](https://www.linkedin.com/in/gaurav-kumar-verma-606a60375/)

<div align="center">
<img src="assets/footer.svg" width="100%" alt="Animated closing banner"/>
<img src="https://komarev.com/ghpvc/?username=gauravkumariitp&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views"/>
</div>
'''
(root/"README.md").write_text(readme, encoding="utf-8")

# Include simple setup notes.
(root/"UPLOAD-INSTRUCTIONS.txt").write_text(
"""Upload the README.md file and the entire assets folder to the root of your
gauravkumariitp/gauravkumariitp profile repository.

Keep this structure:
  README.md
  assets/
    hero.svg
    terminal.svg
    footer.svg

Important: Replace the Health Guide contribution and repository placeholders
with your real details before publishing. GitHub README images use relative
paths, so do not rename or move the assets folder.
""", encoding="utf-8")

zip_path = Path("/mnt/data/Gaurav_Animated_GitHub_Profile.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))
print(f"Created {zip_path} with README.md and 3 animated SVG assets.")
