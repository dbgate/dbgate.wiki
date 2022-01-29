DbGate supports creating plugins. Thanks plugin to wizard, it is really simple to create masic plugin. DbGate plugins are NPM (JavaScript) packages, they can have dependencies. (but not native dependencies)

Now there are 3 types of plugins:
- Theme plugin
- File format plugin
- Database driver plugin

## Creating plugin
You need node.js installed. 

Also you will need [Yeoman](https://yeoman.io/) and yeoman [DbGate plugin generator](https://www.npmjs.com/package/generator-dbgate):

```sh
npm install -g yo
npm install -g generator-dbgate
```


