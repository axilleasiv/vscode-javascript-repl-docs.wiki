### Alias

One common problem that maybe occurs, is for projects in which users are using an alias for a path. Maybe they are using webpack and they handle their aliases in a webpack.config file. So, if they run the project through the Javascript-Repl, they will see an error of not resolved path. In this situation, at this first release, users need to set these aliases in their package.json file. An example is the following: 

```json
...
"alias": {
    "@app": "src/app",
    "@env": "src/environments"
  },
...
```