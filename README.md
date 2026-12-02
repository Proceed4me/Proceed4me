from pathlib import Path

content = """<div align="center">

# `JUST KEEPING PROCEED!!!`

**Cybersecurity Enthusiast · Pentesting · Offensive Security**

<br>

![Focus](https://img.shields.io/badge/FOCUS-PENETRATION%20TESTING-202020?style=flat-square&logo=kalilinux&logoColor=white)
![Field](https://img.shields.io/badge/FIELD-OFFENSIVE%20SECURITY-202020?style=flat-square&logo=hackthebox&logoColor=white)

</div>

---

## 01 / About 

```bash
$: whoami
Proceed4me

$: cat aboutme.txt
Cybersecurity enthusiast focused on offensive security
penetration testing, and exploring vulnerabilities

Sometimes I build useful tools
Sometimes I create random stuff just 4 fun LOL
```

## 02 / Interests

- Offensive Security
- Penetration Testing
- Vulnerability Research
- Security Tools Development
- Random Projects & Experiments

## 03 / Languages & Technologies

<p>
  <img src="https://img.shields.io/badge/BASH-202020?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/HTML5-202020?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-202020?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JAVASCRIPT-202020?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">
</p>

## 04 / Contact

[![Telegram](https://img.shields.io/badge/Telegram-@Proceed4me-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Proceed4me)

---

<div align="center">
  <sub>Learning, building, and experimenting — one project at a time.</sub>
</div>
"""

out = Path("/mnt/data/README_refined.md")
out.write_text(content, encoding="utf-8")
print(f"Created: {out}")
