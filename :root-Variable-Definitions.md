For consistency, :root level CSS variables are used throughout the template engine and web components. These also are designed to allow maximum responsiveness for use on a variety of devices. For speed and performance, base styles and :root variables are defined using SCSS and are pre-compiled at runtime, with the optimized CSS file located in public > css > styles.css

### scss > styles.scss
<pre>
:root {
  // colors
  --partex-yellow: rgba(255, 210, 45, 1);
  --graphite:      rgba(88, 92, 96, 1);
  --beige:         rgba(234, 229, 218, 1);
  --light-beige:   rgba(234, 229, 218, .5);
  --partex-black:  rgba(45, 45, 45, 1);
  --gray:          rgba(128, 128, 128, 1);
  --light-gray:    rgba(200, 200, 200 ,1);
  // fonts
  --base-font:     "Roboto", Helvetica, Arial, sans-serif;
  --light:          300; // light weight of font
  --medium:         500; // medium weight of font
  --bold:           700; // bold weight of font
  --base-size-sm:   1rem;
  --base-size-reg:  1.2rem;
  --base-size-lg:   2rem;

  //page layout
  --unit:          calc(100vw * .015625); // 1/64 of the viewport
  --half-grid-unit:calc(var(--unit) * 2); // 1/32
  --grid-unit:     calc(var(--unit) * 4); // 1/16
  --page-width:    calc(var(--grid-unit) * 16);
  --content-width:    calc(var(--grid-unit) * 14);

  //misc
  --grid-border:   1px dotted rgba(255, 0, 0, 0.2);
  --shadow:        0 0 8px rgba(0,0,0,.3);
  --light-border:  1px solid var(--light-gray);
  --yellowFade:    yellowFade .25s ease-out; //for btn animations
  --fade:          all 0.15s ease-out; //for btn animations
}

@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,300;0,500;0,700;1,300;1,500;1,700&display=swap');
</pre>

### Mobile Variable Alterations
Breakpoint: 1024px
<pre>
  //variable overrides
  :root {
    // colors
    --soft-gray:   rgb(245, 243, 237);
    // units
    --unit:           calc(100vw * .03125); // 1/32 of the viewport
    --half-grid-unit: calc(var(--unit) * 2); // 1/32
    --grid-unit:      calc(var(--unit) * 4); // 1/16
    --page-width:     calc(var(--grid-unit) * 8);
    --content-width:  calc(var(--grid-unit) * 6);
  }
</pre>