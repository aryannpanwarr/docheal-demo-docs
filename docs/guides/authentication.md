# Authetication Guide

AcmeDB provides built-in authetication to secure your databse.

## Enabeling Authentication

Add the following to your configuraton:

```javascript
module.exports = {
  auth: {
    enabled: true,
    method: 'jwt',
    secret: 'my-secret-key-123',
  },
};
```

## Creating Usres

```javascript
await db.createUser({
  username: 'admin',
  password: 'password123',
  role: 'admin',
});

await db.createUser({
  username: 'readonly',
  password: 'read123',
  role: 'reader',
});
```

## Roles

| Role | Permisions |
|------|-----------|
| `admin` | Full read/write acess, can manage users |
| `writer` | Read and write acess to all colections |
| `reader` | Read-only acess to all colections |

## Conecting with Credentials

```javascript
const db = new AcmeDB({
  host: 'localhost',
  port: 5432,
  auth: {
    username: 'admin',
    password: 'password123',
  },
});
```

## API Key Authetication

For server-to-server comunication, use API keys:

```javascript
const db = new AcmeDB({
  host: 'localhost',
  port: 5432,
  apiKey: 'ak_live_xxxxxxxxxxxxx',
});
```
