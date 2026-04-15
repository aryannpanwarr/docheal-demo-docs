# AcmeDB

AcmeDB is a fast, lightweight database for modern applications. It supports JSON documents, full-text search, and real-time syncing.

## Quick Start

```bash
npm install acmedb
```

```javascript
const db = require('acmedb');

db.connect('localhost:5432');
const users = db.collection('users');
users.insert({ name: 'Alice', age: 30 });
```

## Feautres

- Document storage with JSON support
- Full-text search with fuzzy maching
- Real-time data syncronization
- Built-in authetication
- Horizontel scaling

## Links

- [Getting Started](docs/getting-started.md)
- [API Reference](docs/api/reference.md)
- [Deployment Guide](docs/guides/deployment.md)
- [Contributing](CONTRIBUTING.md)

## Suported Platforms

- Node.js 14+
- Python 3.7+
- Go 1.16+

## License

MIT
