The visual design of the Partex website follows the [Brand Standards PDF](https://github.com/jonwretlind/partex-framework/blob/94fcd9a6c50cc66d331e461c3815e37173984e70/public/documents/PARTEX%20Brand%20Manual_Digital_240207.pdf)

### Branding Standards
Page layouts are designed on a 16-unit grid, which flexes based on screen resolution and device. The grid units are defined in the root SCSS file: **partex-framework > scss > styles.scss** at the ::root level of the design. All other units are defined based on a base measurement which is 1/64 of the width of the screen. Each page grid element is 4x the base measurement. All padding, margins and grid gaps are also defined in the base stylesheets referencing the var(--unit) measurement in the ::root of the documents.

### Home Page Template
![Home](https://github.com/jonwretlind/partex-framework/blob/9b0df9aa28336e9fd53a63946dda4aefe84e43a1/public/images/static/A1%20_%20Home.jpg)
