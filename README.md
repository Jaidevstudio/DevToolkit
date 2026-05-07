<p align="center">
  <img src="./assets/banner.svg" alt="DevToolkit" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/Jaidevstudio/DevToolkit/stargazers"><img src="https://img.shields.io/github/stars/Jaidevstudio/DevToolkit?style=for-the-badge&color=6d28d9&labelColor=f0f4f8" alt="Stars"/></a>
  <a href="https://github.com/Jaidevstudio/DevToolkit/network/members"><img src="https://img.shields.io/github/forks/Jaidevstudio/DevToolkit?style=for-the-badge&color=2563eb&labelColor=f0f4f8" alt="Forks"/></a>
  <a href="https://github.com/Jaidevstudio/DevToolkit/issues"><img src="https://img.shields.io/github/issues/Jaidevstudio/DevToolkit?style=for-the-badge&color=0891b2&labelColor=f0f4f8" alt="Issues"/></a>
  <a href="https://github.com/Jaidevstudio/DevToolkit/contributors"><img src="https://img.shields.io/github/contributors/Jaidevstudio/DevToolkit?style=for-the-badge&color=059669&labelColor=f0f4f8" alt="Contributors"/></a>
</p>

<p align="center">
  <strong>A collection of free, open-source developer utilities.</strong><br/>
  Each tool is a standalone project -- contribute one in a single PR.
</p>

<img src="./assets/divider.svg" width="100%"/>

<br/>

## About

DevToolkit is a web-based collection of developer utilities built with pure HTML, CSS, and JavaScript. No frameworks, no build tools, no dependencies -- just open `index.html` and start using the tools.

**Why contribute here?**
- Each tool is a **standalone project** in its own folder
- You can build and submit a complete tool in a **single pull request**
- Perfect for **beginners** learning HTML/CSS/JS
- Your tool gets **showcased on the homepage** with your name
- Ideal for **Hacktoberfest** contributions

<br/>

<img src="./assets/divider.svg" width="100%"/>

<br/>

## Tools

| Tool | Status | Description |
|:-----|:-------|:------------|
| [JSON Formatter](tools/json-formatter/) | Ready | Format, validate, and minify JSON |
| Base64 Encoder/Decoder | Needs contributor | Encode and decode Base64 strings |
| Color Palette Generator | Needs contributor | Generate harmonious color palettes |
| Password Generator | Needs contributor | Create secure passwords |
| Markdown Previewer | Needs contributor | Live markdown preview |
| Regex Tester | Needs contributor | Test regex with real-time matching |
| CSS Gradient Generator | Needs contributor | Visual CSS gradient builder |
| Unit Converter | Needs contributor | px, rem, em, vh conversions |
| Lorem Ipsum Generator | Needs contributor | Placeholder text generator |
| QR Code Generator | Needs contributor | Generate QR codes from text |

**Want to add a tool not on this list?** Open an issue or just submit a PR.

<br/>

<img src="./assets/divider.svg" width="100%"/>

<br/>

## How to Contribute

### Building a new tool

1. **Fork** this repository
2. **Create a folder** under `tools/your-tool-name/`
3. **Build your tool** with a single `index.html` file (CSS and JS can be inline or separate files)
4. **Add a link** to `index.html` in the root homepage
5. **Submit a PR**

### Tool requirements

- Must be a standalone HTML/CSS/JS project
- No external frameworks or build tools required
- Must work by opening the HTML file directly in a browser
- Should follow the existing visual style (see JSON Formatter as reference)
- Include a back link to the homepage

### Folder structure

```
tools/
  your-tool-name/
    index.html      # Main tool page (required)
    style.css       # Optional separate stylesheet
    script.js       # Optional separate script
    README.md       # Brief description of the tool
```

<br/>

<img src="./assets/divider.svg" width="100%"/>

<br/>

## Running Locally

```bash
git clone https://github.com/Jaidevstudio/DevToolkit.git
cd DevToolkit
open index.html
# or use a local server:
python3 -m http.server 8000
```

<br/>

<img src="./assets/divider.svg" width="100%"/>

<br/>

<p align="center">
  <a href="https://github.com/Jaidevstudio/support/issues/new?template=invitation.yml"><img src="https://img.shields.io/badge/Join_Jaidevstudio-Apply-6d28d9?style=for-the-badge&labelColor=f0f4f8" alt="Join"/></a>
  <a href="https://discord.gg/wXFWgsAuzR"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=f0f4f8" alt="Discord"/></a>
  <a href="https://jaidevstudio.github.io"><img src="https://img.shields.io/badge/Website-Visit-0891b2?style=for-the-badge&labelColor=f0f4f8" alt="Website"/></a>
</p>

<p align="center"><sub>Part of the Jaidevstudio open-source community</sub></p>
