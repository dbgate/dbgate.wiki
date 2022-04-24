## DbGate documentation was moved
DbGate documentation has moved to [dbgate.org/docs](https://dbgate.org/docs)

## Checklist - what to check, when upgrading electron
1. try linux snap, linux appimage, windows executable (after upgrading to electron 11.2.1, windows installer was broken)
2. check saving to local storage and indexed DB (opened tabs, query texts remains after restart app)

## Packages
Some dbgate packages can be used also without DbGate. You can find them on [NPM repository](https://www.npmjs.com/search?q=keywords:dbgate)

* [api](https://github.com/dbgate/dbgate/tree/master/packages/api) - backend, Javascript, ExpressJS 
* [datalib](https://github.com/dbgate/dbgate/tree/master/packages/datalib) - TypeScript library for utility classes
* [app](https://github.com/dbgate/dbgate/tree/master/app) - application (JavaScript) structure, creating specific queries (JavaScript)
* [filterparser](https://github.com/dbgate/dbgate/tree/master/packages/filterparser) - TypeScript library for parsing data filter expressions using parsimmon
* [sqltree](https://github.com/dbgate/dbgate/tree/master/packages/sqltree) - JSON representation of SQL query, functions converting to SQL (TypeScript)
* [types](https://github.com/dbgate/dbgate/tree/master/packages/types) - common TypeScript definitions
* [web](https://github.com/dbgate/dbgate/tree/master/packages/web) - frontend in Svelte (JavaScript)
* [tools](https://github.com/dbgate/dbgate/tree/master/packages/tools) - various tools

## How to genetate icon
Icon source is stored as SVG in repo root (icon.svg)
* Ensure, that width and height of SVG are 1024
* https://svgtopng.com/ - convert to PNG
* https://appicon.co/ - generate smaller versions
* https://convertico.com/ - create ICO from png