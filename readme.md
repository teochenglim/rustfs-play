# RustFS Standalone + Iceberg CRUD Test

Deploy RustFS in standalone mode (1 replica) and test Apache Iceberg CRUD operations.

## Quick Start rustfs

```bash
# 1. Deploy RustFS
kubectl apply -f rustfs/
kubectl get pod

```

## Quick Start iceberg

```bash
# 1. Run Iceberg CRUD test
kubectl apply -f iceberg-crud-test/
kubectl get pod

# 2. Watch test results
kubectl logs -f pod/iceberg-crud-test

# 3. if needed to redo
kubectl delete -f iceberg-crud-test/
```

## Quick Start duckdb

```bash
# 1. Run Iceberg CRUD test
kubectl apply -f duckdb-iceberg-crud-test/
kubectl get pod

# 2. Watch test results
kubectl logs -f pod/duckdb-iceberg-crud-test

# 3. if needed to redo
kubectl delete -f duckdb-iceberg-crud-test/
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
kubectl delete -f rustfs/ -f iceberg-crud-test/ -f duckdb-iceberg-crud-test/

### delete volume if needed
kubectl delete pvc/data-rustfs-0

```
