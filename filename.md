Get file name without extension.

> Similar: [filename], [symbolname], [keywordname].

<br>

```javascript
filename(pth)
// pth: file path
```

```javascript
const xpath = require('extra-path');

xpath.filename("/home/user/open+source.txt");
// → 'open+source'

xpath.filename("/home/user/closedSource.key");
// → 'closedSource'

xpath.filename("/home/user/copyleft_licenses.tar.gz");
// → 'copyleft_licenses.tar'
```

<br>
<br>


## References

- [path.dirname() : Node.js](https://nodejs.org/api/path.html#pathdirnamepath)
- [path.basename() : Node.js](https://nodejs.org/api/path.html#pathbasenamepath-ext)
- [path.extname() : Node.js](https://nodejs.org/api/path.html#pathextnamepath)
- [filenamify package by Sindre Sorhus](https://www.npmjs.com/package/filenamify)

[filename]: https://github.com/nodef/extra-path/wiki/filename
[symbolname]: https://github.com/nodef/extra-path/wiki/symbolname
[keywordname]: https://github.com/nodef/extra-path/wiki/keywordname
