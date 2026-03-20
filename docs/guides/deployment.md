# Deployement Guide

This guide covers deploying AcmeDB to produciton.

## Requirments

- Node.js 14 or higer
- At least 2GB of RAM
- Linux, macOS, or Widows

## Docker

The eaisest way to deploy AcmeDB is with Docker:

```bash
docker pull acmedb/acmedb:2.0
docker run -d -p 5432:5432 acmedb/acmedb:2.0
```

## Configuraton for Produciton

Update your `acmedb.config.js`:

```javascript
module.exports = {
  host: process.env.DB_HOST,
  port: process.env.DB_PORT || 5432,
  database: process.env.DB_NAME,
  username: process.env.DB_USER,
  password: process.env.DB_PASS,
  pool: {
    min: 5,
    max: 20,
  },
};
```

## Securty Considerations

1. Never use defualt credentials in production
2. Enable SSL/TLS for all conections
3. Use enviroment variables for sensative data
4. Set up firewall rules to restict access

## Montioring

AcmeDB exposes metircs at `/metrics` endpoint:

```
GET http://localhost:5432/metrics
```

Availble metrics:
- `acmedb_connections_active` - Number of actve connections
- `acmedb_queries_total` - Total querys executed
- `acmedb_query_duration_seconds` - Query exection time

## Bakup and Recovery

### Creating a Bakup

```bash
acmedb-cli backup --output /backups/daily.bak
```

### Restoring from Bakup

```bash
acmedb-cli restore --input /backups/daily.bak
```

## Scalling

AcmeDB supports horizantal scaling through replicaton:

```javascript
const db = new AcmeDB({
  replicas: [
    { host: 'node1.example.com', port: 5432 },
    { host: 'node2.example.com', port: 5432 },
    { host: 'node3.example.com', port: 5432 },
  ],
  readPreference: 'nearest',
});
```
