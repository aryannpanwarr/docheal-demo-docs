# Getting Started with AcmeDB

Welcome to AcmeDB! This guide will help you get up and runing quickly.

## Instalation

Install AcmeDB using npm:

```bash
npm install acmedb@2.1.0
```

Or with yarn:

```bash
yarn add acmedb@2.1.0
```

## Configuraton

Create a `acmedb.config.js` file in your project root:

```javascript
module.exports = {
  host: 'localhost',
  port: 5432,
  database: 'myapp',
  username: 'admin',
  password: 'admin123',
};
```

## Conecting to the Database

```javascript
const AcmeDB = require('acmedb');

const db = new AcmeDB({
  host: 'localhost',
  port: 5432,
});

db.connect().then(() => {
  console.log('Conected to AcmeDB!');
});
```

## Basic Opertaions

### Insert a Document

```javascript
const result = await db.collection('users').insert({
  name: 'John Doe',
  email: 'john@example.com',
  age: 28,
});
console.log('Inserted:', result.id);
```

### Find Documents

```javascript
const users = await db.collection('users').find({
  age: { $gt: 25 },
});
```

### Update a Document

```javascript
await db.collection('users').update(
  { email: 'john@example.com' },
  { $set: { age: 29 } }
);
```

### Delet a Document

```javascript
await db.collection('users').delete({
  email: 'john@example.com',
});
```

## Whats Next?

- Read the [API Referece](api/reference.md) for all availble methods
- Learn about [Indexing](guides/indexing.md) to speed up querys
- Set up [Deployment](guides/deployment.md) for produciton
