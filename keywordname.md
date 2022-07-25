Get keyword name for file.

> Similar: [filename], [symbolname], [keywordname].

<br>

```javascript
keywordname(pth)
// pth: file path
```

```javascript
const xpath = require('extra-path');

xpath.keywordname("/home/user/open+source.txt");
// → 'open-source'

xpath.keywordname("/home/user/closedSource.key");
// → 'closed-source'

xpath.keywordname("/home/user/copyleft_licenses.tar.gz");
// → 'copyleft-licenses-tar'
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
