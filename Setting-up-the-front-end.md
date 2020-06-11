Creating a read-only role, account and assigning the read-only role to he account.
```sql
CREATE ROLE ReadOnly_Access;
GRANT CONNECT ON DATABASE foldingathome TO ReadOnly_Access;
GRANT USAGE ON SCHEMA public TO ReadOnly_Access;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO ReadOnly_Access;
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO ReadOnly_Access;

CREATE USER RO_frontend WITH PASSWORD 'P@55W0RD.PY';
GRANT ReadOnly_Access TO RO_frontend;


-- used to resolve issue with connecting on account created
SELECT usename, valuntil FROM pg_user;
ALTER USER ro_frontend VALID UNTIL 'infinity';
```