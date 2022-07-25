Get symbol name for file.

> Similar: [filename], [symbolname], [keywordname].

<br>

```javascript
symbolname(pth)
// pth: file path
```

```javascript
const xpath = require('extra-path');

xpath.symbolname("/home/user/open+source.txt");
// → 'open_source'

xpath.symbolname("/home/user/closedSource.key");
// → 'closedSource'

xpath.symbolname("/home/user/copyleft_licenses.tar.gz");
// → 'copyleft_licenses_tar'
```

<br>
<br>


## References

- [path.dirname() : Node.js](https://nodejs.org/api/path.html#pathdirnamepath)
- [path.basename() : Node.js](https://nodejs.org/api/path.html#pathbasenamepath-ext)
- [path.extname() : Node.js](https://nodejs.org/api/path.html#pathextnamepath)

[filename]: https://github.com/nodef/extra-path/wiki/filename
[symbolname]: https://github.com/nodef/extra-path/wiki/symbolname
[keywordname]: https://github.com/nodef/extra-path/wiki/keywordname
