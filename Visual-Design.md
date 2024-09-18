The visual design of the Partex website follows the Partex branding standards document found here.

Page layouts are designed on a 16-unit grid, which flexes based on screen resolution and device. The grid units are defined in the root SCSS file: **partex-framework > scss > styles.scss** at the ::root level of the design. All other units are defined based on a base measurement which is 1/64 of the width of the screen. Each page grid element is 4x the base measurement. All padding, margins and grid gaps are also defined in the base stylesheets referencing the var(--unit) measurement in the ::root of the documents.

Home Page Template


