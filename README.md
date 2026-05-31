# 🍳 Recipe Card Template

**Create beautiful, professional single-page recipe cards in HTML** - perfect for kitchens, restaurants, cooking guides, and YouTube creators.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Languages](https://img.shields.io/badge/Languages-English%20%7C%20Hindi%20%7C%20Punjabi%20%2B%20More-blue)](#-multilingual-support)

## ✨ Features

- 📄 **Single-page format** - Professional recipe cards that print perfectly on Letter (8.5×11") or A4 paper
- 🎨 **Beautiful design** - 2-column layout with alternating color-coded instruction steps
- 🌍 **Multilingual** - Support for English, Hindi, Punjabi, and any language
- 🎬 **YouTube-ready** - Extract recipes directly from YouTube video links
- 🖨️ **Print-optimized** - Ready to print with perfect margins and spacing
- ⚡ **Easy to use** - Just provide a recipe name, link, and language
- 🎯 **Professional styling** - Dark burgundy theme with color-coded steps

## 🚀 Quick Start

### Prerequisites
- Any text editor or IDE
- A web browser (to view HTML files)
- (Optional) Claude AI for automatic recipe extraction

### Basic Usage

1. **Download an example** from the `examples/` folder
2. **Open the HTML file** in your browser
3. **Print to PDF** or print directly (Ctrl+P / Cmd+P)
4. **Customize** by editing the HTML file with your own recipe

### Create Your Own

#### Option 1: Using Claude AI (Recommended)
Use the Claude Code **Recipe Card Template** skill to automatically:
- Extract ingredients from a YouTube video
- Extract detailed cooking instructions
- Generate a professionally formatted HTML card

Simply ask:
```
Create a recipe card for: [YouTube URL]
Recipe: [Name]
Language: [English/Hindi/Punjabi/etc]
Chef: [Name - Optional]
```

#### Option 2: Manual HTML Editing
1. Copy an example file from `examples/`
2. Edit the HTML directly:
   - Update `<title>` with recipe name
   - Replace ingredients in the left column
   - Replace steps in the right column
   - Change colors/fonts as needed
3. Save and view in browser

## 📁 Project Structure

```
recipe-card-template/
├── README.md                 # This file
├── LICENSE                   # MIT License
├── CONTRIBUTING.md           # How to contribute
├── examples/
│   ├── chicken_changezi_hindi.html
│   ├── butter_chicken_english.html
│   └── paneer_tikka_punjabi.html
├── docs/
│   ├── TEMPLATE_SPECS.md    # Detailed template specifications
│   ├── USAGE_GUIDE.md       # Complete usage guide
│   ├── COLOR_PALETTE.md     # Color options and customization
│   └── FAQMD               # Frequently asked questions
└── templates/
    └── blank_template.html  # Blank template to customize
```

## 🎨 Template Specifications

### Layout
- **Format:** Professional 2-column design
  - **Left column (38%):** Ingredients list
  - **Right column (62%):** Cooking instructions
- **Page size:** Letter (8.5" × 11") or A4 (210mm × 297mm)
- **Output:** Single HTML file ready to print

### Colors
- **Theme:** Dark burgundy/red (#d32f2f, #b71c1c)
- **Steps:** 9 color-coded instruction steps with alternating colors
  - Green, Blue, Orange, Pink, Purple, Teal, Indigo, Deep Orange, Light Green

### Typography
- **Font:** Arial, sans-serif
- **Title:** 28px bold, dark burgundy
- **Sections:** 12-14px for headers
- **Body text:** 11-13px for readability
- **Print-optimized** line-height and spacing

## 📋 Example Recipe Card

Here's what a finished recipe card looks like:

### Chicken Changezi (Hindi)
```
Title: चिकन चांजेजी
Subtitle: Traditional Indian Cuisine

Left Column:
├── मैरिनेड (Marination)
│   ├── दही (ताजा)
│   ├── अदरक-लहसुन पेस्ट
│   └── हरी मिर्च
├── पेस्ट (Paste)
│   ├── प्याज़ (बारीक)
│   └── टमाटर पेस्ट
└── टिप्स (Tips)
    ├── अच्छी तरह मैरिनेट करें
    └── ...

Right Column:
├── विधि (Instructions)
│   ├── Step 1: मैरिनेशन (Green)
│   ├── Step 2: प्याज़ तैयार करें (Blue)
│   ├── Step 3: पेस्ट बनाएं (Orange)
│   └── ... (9 steps total)
```

## 🌍 Multilingual Support

The template supports recipes in any language. Built-in examples include:
- 🇬🇧 **English** - Western and International cuisines
- 🇮🇳 **Hindi** - Indian recipes with Devanagari script
- 🇵🇦 **Punjabi** - Punjabi/North Indian cuisines
- ➕ **Any language** - Unicode support for all scripts

### Language Examples
- English: `Butter Chicken`
- Hindi: `बटर चिकन`
- Punjabi: `ਮਖਣ ਚਿਕਨ`

## 🎬 For YouTube Creators

Perfect for food YouTube channels:
- **Quick reference cards** for viewers
- **Link in description** to downloadable recipe cards
- **Multilingual versions** to reach global audiences
- **Print-friendly** for viewers to save and use
- **Professional appearance** that matches your brand

### How to Use:
1. Record your recipe video
2. Extract ingredients and instructions
3. Generate a recipe card using Claude AI or manually
4. Upload to your website or Patreon
5. Share the link in your YouTube video description

## 📖 Documentation

Detailed guides for advanced usage:

- **[TEMPLATE_SPECS.md](docs/TEMPLATE_SPECS.md)** - Complete technical specifications, CSS classes, color values
- **[USAGE_GUIDE.md](docs/USAGE_GUIDE.md)** - Step-by-step guide to creating cards
- **[COLOR_PALETTE.md](docs/COLOR_PALETTE.md)** - Customization options and color variations
- **[FAQ.md](docs/FAQ.md)** - Common questions and troubleshooting

## 🔧 Customization

### Change Colors
Edit the `<style>` section in the HTML to modify:
- Main theme color
- Step background colors
- Border colors
- Ingredient section colors

### Change Fonts
Edit font declarations:
```css
font-family: 'Your Font Name', Arial, sans-serif;
```

### Adjust Layout
Modify grid columns, padding, and gaps in CSS:
```css
grid-template-columns: 38% 62%;  /* Adjust column widths */
gap: 2px;                         /* Adjust spacing */
```

### Add More Steps
The template is designed for 9 steps, but can be adjusted to 6-12 steps while maintaining single-page format.

## 🖨️ Print Settings

### For Perfect Results:
1. Open the HTML file in your browser
2. Press **Ctrl+P** (Windows) or **Cmd+P** (Mac)
3. Choose printer and settings:
   - **Paper:** Letter or A4
   - **Orientation:** Portrait
   - **Margins:** Default (0.5")
   - **Background graphics:** ✓ Enabled
   - **Scale:** 100%
4. Preview to confirm single page
5. Print or Save as PDF

## 📝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for:
- How to submit recipe examples
- How to report bugs
- How to suggest improvements
- Code style guidelines

### Quick Contributions:
- 📸 **Share your recipe cards** - Create an example and submit a PR
- 🐛 **Report issues** - Found a bug? Let us know
- 💡 **Suggest features** - Ideas for improvements?
- 🌍 **Add languages** - Examples in new languages welcome

## 💡 Use Cases

- 👨‍🍳 **Home cooks** - Organize and print favorite recipes
- 📺 **YouTube creators** - Share downloadable recipe cards with viewers
- 🍽️ **Restaurants** - Professional menu cards and recipe documentation
- 📚 **Cookbook authors** - Format recipes for publications
- 👨‍🏫 **Cooking instructors** - Teaching materials for classes
- 🏠 **Food blogs** - Downloadable recipe cards for readers
- 👨‍👩‍👧‍👦 **Family recipes** - Preserve recipes with beautiful formatting

## ❓ FAQ

**Q: Can I use this for commercial purposes?**
A: Yes! The MIT license allows commercial use. See [LICENSE](LICENSE) for details.

**Q: Can I modify the template?**
A: Absolutely! Edit the HTML/CSS to match your branding and style.

**Q: What if I have more than 9 steps?**
A: The template can be adjusted to 6-12 steps. See [TEMPLATE_SPECS.md](docs/TEMPLATE_SPECS.md) for details.

**Q: Will it print correctly on A4 paper?**
A: Yes! The template supports both Letter (8.5×11") and A4 (210×297mm) formats.

**Q: Can I add images?**
A: Yes! You can add images by modifying the HTML. See [USAGE_GUIDE.md](docs/USAGE_GUIDE.md) for instructions.

**Q: Is there a web version?**
A: The HTML files work in any modern browser. No installation needed!

**Q: Can I use this offline?**
A: Yes! Everything is self-contained in a single HTML file.

## 📜 License

This project is licensed under the **MIT License** - see [LICENSE](LICENSE) file for details.

**You are free to:**
- ✅ Use commercially
- ✅ Modify the template
- ✅ Distribute copies
- ✅ Use in private projects

**You must:**
- 📋 Include the license and copyright notice

## 🤝 Support & Community

- 📖 **Read the docs** - Check [docs/](docs/) folder for detailed guides
- 💬 **Ask questions** - Submit an issue for questions or problems
- 🌟 **Star the project** - If you find it useful!
- 📢 **Share your creations** - Show us what you make!

## 🙏 Credits

Created with ❤️ for food lovers, home cooks, and culinary professionals.

**Version:** 1.0  
**Last Updated:** May 2026

---

**Ready to create beautiful recipe cards?** 
- 👉 Check out the [examples/](examples/) folder
- 👉 Read the [USAGE_GUIDE.md](docs/USAGE_GUIDE.md)
- 👉 Customize the [blank_template.html](templates/blank_template.html)

Happy cooking! 🍴✨
