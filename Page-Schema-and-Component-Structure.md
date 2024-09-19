### JSON Templates
Page templates are defined by JSON files in the <pre>layouts</pre> directory. Each of the root components are found in their accompanying HTML files in <pre>public > components</pre>.
<pre>
{
  "template"  : "homePage",
  "components": {
      "header": {
        "megamenu" :  {
          "megamenu-panel-content" : {},
          "megamenu-subpanel" : {}
        },
        "search" :    {},
        "iconsmenu" : {}
      },
      "home": {
      },
      "footer": {}
    }
}
</pre>


***


### HTML Components
Found in <pre>public > components</pre>
<pre>
`<!-- Home page content -->`
`<content>`
        `<!-- insert page content hooks here -->`
         `{{ home-hero-carousel }}`
         `{{ quick-links }}`
         `{{ product-line-up }}`
         `{{ mark-online-promo-section }}`
         `{{ featured-products }}`
         `{{ solutions-section }}`
         `{{ who-we-are-section }}`
`</content>`
`<link rel="stylesheet" href="../css/home.css" type="text/css">`
</pre>

***


### CSS Components
These plain CSS stylesheets are named exactly as their matching HTML components, and are found in <pre>public > css</pre> directory. Links to them are included in the HTML component.


***


### Associated JavaScript files
IF JavasScript is needed for a particular component or sub-component, links to those files will appear below the stylesheet links in the HTML component that is invoking them. Javascript is written in plain ES6 form, and does not make use of additional libraries such as jQuery, React or Angular. They are encapsulated in anonymous functions that execute upon loading the component where possible, to help ensure maximum portability and compatibility with back-end integration.

