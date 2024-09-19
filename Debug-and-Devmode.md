To aid front-end development, some features of the can be activated by adding a parameter to the URL of any page: <pre> ?debug=true </pre>

This will display the page grid and activate a number of logging features. For efficiency, these features do no load in production-mode, but only in "devmode" which is activated on the prototype by starting the application with: <pre> npm run devmode </pre>