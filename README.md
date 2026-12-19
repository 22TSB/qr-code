# Frontend Mentor - QR code component solution

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshots

![QR code component displayed at 320px width](./screenshots/320px.png)
![QR code component displayed at 1440px width](./screenshots/1440px.png)

### Links

- Solution URL: [github.com/22TSB/qr-code](https://github.com/22TSB/qr-code)
- Live Site URL: [22tsb.github.io/qr-code](https://22tsb.github.io/qr-code)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties with primitive and semantic design tokens
- CSS cascade layers
- Flexbox
- CSS Grid

### What I learned

Building this project helped me understand how to organize my CSS using cascade layers. I separated my styles into reset, base, layout, components, and utilities layers. I also learned how to use CSS custom properties as design tokens: primitive tokens store the raw values, while semantic tokens describe how those values are used. This helped me create reusable values and give them more meaningful names.

```css
:root {
    /* Primitive token */
    --clr-slate-900: hsl(218, 44%, 22%);

    /* Semantic token */
    --text-color-heading: var(--clr-slate-900);
}
```

### Continued development

Areas I want to improve:

- Responsive layouts: become more confident with sizing, spacing, and how layouts adapt to different screen sizes.
- Reusable CSS: understand when to use component-specific classes and when a reusable utility class makes sense.
- Naming conventions: develop more consistent and descriptive names for CSS classes and custom properties.

### Useful resources

- [Build a Modern Website from Scratch course](https://master.dev/courses/pro-css/) - This course helped me think more systematically about code organization and apply best practices, such as code reusability. It also encouraged me to consider the bigger picture when analyzing a design.

### AI Collaboration

- Q: What tools did you use (e.g., ChatGPT, Claude, GitHub Copilot)?
- A: I used ChatGPT and Gemini during this project.

- Q: How did you use them (e.g., debugging, generating boilerplate, brainstorming solutions)?
- A: I used them to help debug issues, brainstorm solutions, and understand how to apply best practices I had learned in a previous course to this project.

- Q: What worked well?
- A: They helped me identify unclear or inconsistent class names and understand why some naming choices could be improved.

## Author

- Frontend Mentor - [@22TSB](https://www.frontendmentor.io/profile/22TSB)
