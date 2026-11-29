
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
