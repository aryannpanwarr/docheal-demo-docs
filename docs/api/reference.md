# API Referance

## AcmeDB Class

### `new AcmeDB(options)`

Creates a new AcmeDB instace.

**Paramters:**

| Paramter | Type | Desciption |
|----------|------|------------|
| `host` | string | Database host adress |
| `port` | number | Port number (defualt: 5432) |
| `database` | string | Databse name |
| `username` | string | Authetication username |
| `password` | string | Authetication password |

### `db.connect()`

Connects to the databse. Returns a Pomise.

```javascript
await db.connect();
```

### `db.disconnect()`

Disconnets from the database.

```javascript
await db.disconnect();
```

### `db.collection(name)`

Gets a refrence to a collection.

**Paramters:**
- `name` (string) - The colection name

**Retuns:** Collection instance

## Collection Methods

### `collection.insert(document)`

Inserts a new docment into the collection.

```javascript
const result = await db.collection('users').insert({
  name: 'Alice',
  email: 'alice@example.com'
});
// result: { id: '507f1f77bcf86cd799439011', ok: true }
```

### `collection.find(query, options)`

Finds docments matching the query.

**Query Opertors:**

| Opertor | Desciption | Exmaple |
|---------|------------|---------|
| `$eq` | Equal to | `{ age: { $eq: 25 } }` |
| `$gt` | Grater than | `{ age: { $gt: 25 } }` |
| `$lt` | Less then | `{ age: { $lt: 25 } }` |
| `$in` | In arry | `{ status: { $in: ['active', 'pending'] } }` |
| `$regex` | Reglar expression | `{ name: { $regex: /^A/ } }` |

**Optons:**

| Paramter | Type | Desciption |
|----------|------|------------|
| `limit` | number | Max docments to return |
| `skip` | number | Number of docments to skip |
| `sort` | object | Sort order |

```javascript
const users = await db.collection('users').find(
  { age: { $gt: 18 } },
  { limit: 10, sort: { name: 1 } }
);
```

### `collection.update(query, update)`

Updates docments matching the query.

**Update Opertors:**

| Opertor | Desciption |
|---------|------------|
| `$set` | Set field valus |
| `$inc` | Incrament numeric fields |
| `$push` | Add to arry |
| `$pull` | Remove from arry |

### `collection.delete(query)`

Deletes docments matching the query.

```javascript
const result = await db.collection('users').delete({ status: 'inactive' });
// result: { deletedCount: 5, ok: true }
```

### `collection.count(query)`

Counts docments matching the query.

### `collection.createIndex(fields)`

Creates an index on the specifed fields.

```javascript
await db.collection('users').createIndex({ email: 1 });
```

## Events

AcmeDB suports event listeners:

```javascript
db.on('connect', () => console.log('Conected'));
db.on('disconnect', () => console.log('Disconected'));
db.on('error', (err) => console.log('Eror:', err));
```

## Error Handeling

```javascript
try {
  await db.connect();
} catch (err) {
  if (err.code === 'ECONNREFUSED') {
    console.log('Could not conect to database');
  }
}
```
