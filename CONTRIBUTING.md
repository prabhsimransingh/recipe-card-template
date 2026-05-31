# Contributing to Recipe Card Template

We'd love your help! Whether you're a cook, designer, developer, or translator, there are many ways to contribute.

## 🍴 Ways to Contribute

### 1. **Share Recipe Examples** ⭐ (Easiest!)
- Create a recipe card for a recipe you love
- Add it to the `examples/` folder
- Submit a pull request with the HTML file
- Include a brief description of the recipe

**Steps:**
1. Copy `templates/blank_template.html`
2. Fill in your recipe details
3. Test by opening in browser and printing to PDF
4. Save as `examples/[recipe_name]_[language].html`
5. Create a pull request

### 2. **Report Bugs**
Found an issue? Let us know!
- Create an issue with a clear description
- Include steps to reproduce
- Mention your browser/OS
- Attach a screenshot if applicable

### 3. **Suggest Features**
Have an idea to improve the template?
- Describe the feature you'd like
- Explain the use case
- Suggest implementation if possible
- Include mockups/sketches if helpful

### 4. **Add Language Support**
Help us reach more people!
- Create examples in new languages
- Provide translations of documentation
- Suggest language-specific design tweaks

### 5. **Improve Documentation**
- Fix typos
- Clarify instructions
- Add more examples
- Improve screenshots/visuals

### 6. **Design Improvements**
- Suggest color variations
- Propose layout alternatives
- Design new templates
- Create visual mockups

### 7. **Code Quality**
- Refactor HTML/CSS
- Improve browser compatibility
- Optimize file sizes
- Add helpful comments

## 📝 Submission Process

### Before You Start
1. Check existing issues/PRs to avoid duplicates
2. Fork the repository
3. Create a new branch: `git checkout -b feature/your-feature-name`

### Making Changes
- Keep changes focused and clean
- Test thoroughly before submitting
- For HTML files: ensure print preview looks perfect on single page
- For documentation: check spelling and grammar

### Submitting a Pull Request
1. **Clear title:** "Add Biryani recipe (Hindi)" or "Fix ingredient table alignment"
2. **Description:** Explain what you've added/changed and why
3. **Screenshot:** For visual changes, include before/after
4. **Testing:** Confirm it works in multiple browsers

**Example PR Description:**
```
## Description
Added a classic Butter Chicken recipe card in Hindi with step-by-step instructions.

## Changes
- Created `examples/butter_chicken_hindi.html`
- Verified single-page print layout on Letter and A4
- Tested in Chrome, Firefox, and Safari

## Screenshots
[Print preview image showing the recipe card]

## Checklist
- [x] Recipe card prints on single page
- [x] All text is readable
- [x] Colors display correctly
- [x] Followed naming conventions
```

### Code Style Guidelines

#### HTML
- Use semantic HTML5 tags
- Indent with 4 spaces
- Keep class names clear and descriptive
- Comment complex sections

#### CSS
- Use modern CSS Grid for layout
- Define colors as CSS variables when possible
- Keep font sizes consistent with spec
- Test print preview before submitting

#### Naming
- Recipe files: `[recipe_name]_[language].html`
  - Example: `chicken_tikka_english.html`, `paneer_korma_hindi.html`
- Keep filenames lowercase with underscores
- Be descriptive (not `test.html`, but `butter_chicken_english.html`)

## 📚 Recipe Card Specifications

Before submitting, ensure your recipe card follows these guidelines:

### Layout
- [ ] 2-column layout (38% ingredients, 62% instructions)
- [ ] Fits on single page (Letter or A4)
- [ ] Dark burgundy border/header (#d32f2f, #b71c1c)
- [ ] Professional appearance

### Ingredients
- [ ] 2-3 ingredient sections maximum
- [ ] Quantity and ingredient name in table format
- [ ] Tips box at bottom of left column
- [ ] 4-5 helpful tips included

### Instructions
- [ ] 9 steps total (6-12 adjustable)
- [ ] 2-column grid layout
- [ ] 4-5 sentences per step
- [ ] Alternating color-coded steps
- [ ] Numbered badges (1-9)
- [ ] Clear, imperative language

### Quality Check
- [ ] No overlapping text
- [ ] All content fits on page
- [ ] Colors display correctly
- [ ] Font sizes are readable
- [ ] Borders are visible
- [ ] Spacing is consistent

## 🌍 Translating Documentation

Want to translate the README or guides?

1. Create a new file: `docs/README.[language-code].md`
2. Translate the content accurately
3. Include cultural context where relevant
4. Submit as a pull request

Example: `docs/README.hi.md` for Hindi

## 🐛 Issue Template

When reporting a bug, please include:

```markdown
## Issue
Brief description of the problem

## Steps to Reproduce
1. Open [which file]
2. [Action taken]
3. [Expected result vs actual result]

## Environment
- Browser: [Chrome/Firefox/Safari]
- OS: [Windows/Mac/Linux]
- File: [Which recipe card HTML]

## Screenshots
[Add images if applicable]
```

## 💡 Feature Request Template

```markdown
## Feature Request
Brief description of the feature

## Use Case
Why would this be useful? Who would benefit?

## Suggested Implementation
How might this work? Any technical details?

## Mockup/Example
Sketch or example of what you envision
```

## 🎯 Good First Issues

Looking for a place to start?
- Add a new recipe example (any cuisine, any language)
- Fix typos in documentation
- Create translations
- Improve README clarity
- Suggest color variations

## Questions?

- 📖 Check [README.md](README.md) first
- 💬 Ask in an issue
- 📧 Reach out to the maintainers

## Code of Conduct

### Our Pledge
We're committed to providing a welcoming and inclusive environment.

### Our Standards
- Use welcoming and inclusive language
- Be respectful of different opinions
- Accept constructive criticism
- Focus on what's best for the community
- Show empathy toward others

### Enforcement
Instances of harassment or disrespectful behavior are not tolerated. Please report concerns to the maintainers.

---

## Recognition

Contributors will be recognized in:
- `CONTRIBUTORS.md` file
- Changelog entries
- GitHub contributor graph
- Community updates

---

Thank you for making Recipe Card Template better! 🙏❤️

**Happy contributing!** 🍳✨
