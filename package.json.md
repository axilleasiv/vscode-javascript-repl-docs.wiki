### Alias

One common problem that maybe occurs, is for projects in which users are using an alias for a path. Maybe they are using webpack and they handle their aliases in a webpack.config file. So, if they run the project through the Javascript-Repl, they will see an error of not resolved path. In this situation, at this first release, users need to set these aliases in their package.json file. An example is the following: 

```json

"alias": {
    "@app": "src/app",
    "@env": "src/environments"
 },

```

### HTML content

Most of the front-end frameworks, they are trying to render, inside a div with id#root. But if users, want to render their SPA to a different div#id than the default, they need to set an HTML content or a relative path to the HTML file, in their package.json. An example is the following.


simple HTML content
```
"jsRepl": {
    "html": {
      "content": "<div id='myId'>This is my content</div>"
    }
},
```

or a relative path inside their project
```
"jsRepl": {
    "html": {
      "path": "a relative path..."
    }
},
```
