# RustFS Standalone + Iceberg CRUD Test

Deploy RustFS in standalone mode (1 replica) and test Apache Iceberg CRUD operations.

## Quick Start

```bash
# 1. Deploy RustFS
kubectl apply -f rustfs/

# 2. Run Iceberg CRUD test
kubectl apply -f iceberg-crud-test/

# 3. Watch test results
kubectl logs -f pod/iceberg-crud-test
```

## What's Included

**RustFS Deployment:**
- Standalone mode with 1 replica
- Credentials: `rustfs / rustfs`
- S3 API: `http://rustfs.default.svc.cluster.local:9000`

**Iceberg Test:**
- Creates table with schema
- Tests: CREATE, READ, INSERT, UPDATE, DELETE, METADATA, TIME_TRAVEL
- Uses PyIceberg + DuckDB
- Stores data on RustFS (S3-compatible)

## Cleanup

```bash
kubectl delete -f rustfs/ -f iceberg-crud-test/

### delete volume if needed
kubectl delete pvc/data-rustfs-0

```
