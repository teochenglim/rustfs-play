# MinIO Deployment

Single-pod MinIO StatefulSet deployment with 100Gi PVC and built-in Console UI.

## Components

- **[minio-config.yaml](minio-config.yaml)** - Secret with root credentials
- **[minio-svc.yaml](minio-svc.yaml)** - ClusterIP and Headless services
- **[minio-sts.yaml](minio-sts.yaml)** - StatefulSet with 100Gi PVC

## Configuration

- **Image**: `quay.io/minio/minio:RELEASE.2025-09-07T16-13-09Z`
- **Replicas**: 1 (single pod)
- **Storage**: 100Gi PVC (ReadWriteOnce)
- **Ports**:
  - API: 9000
  - Console UI: 9001
- **Default Credentials**:
  - User: `minioadmin`
  - Password: `minioadmin`

## Deployment

```bash
# Deploy all resources
kubectl apply -f minio/

# Check deployment status
kubectl get statefulset minio
kubectl get pods -l app.kubernetes.io/name=minio
kubectl get pvc -l app.kubernetes.io/name=minio
kubectl get svc -l app.kubernetes.io/name=minio
```

## Testing

### 1. Port Forward to Access UI and API

```bash
# Forward Console UI (port 9001)
kubectl port-forward svc/minio 9001:9001

# Forward API (port 9000) - in another terminal
kubectl port-forward svc/minio 9000:9000
```

### 2. Access Console UI

Open browser to: http://localhost:9001

Login with:
- Username: `minioadmin`
- Password: `minioadmin`

### 3. Test S3 API with MinIO Client (mc)

```bash
# Install mc client
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/

# Configure alias
mc alias set myminio http://localhost:9000 minioadmin minioadmin

# Test connection
mc admin info myminio

# Create a bucket
mc mb myminio/test-bucket

# List buckets
mc ls myminio

# Upload a file
echo "Hello MinIO" > test.txt
mc cp test.txt myminio/test-bucket/

# List objects
mc ls myminio/test-bucket/

# Download file
mc cp myminio/test-bucket/test.txt downloaded.txt
cat downloaded.txt
```

### 4. Test with AWS CLI

```bash
# Install awscli
pip install awscli

# Configure credentials
export AWS_ACCESS_KEY_ID=minioadmin
export AWS_SECRET_ACCESS_KEY=minioadmin

# List buckets
aws --endpoint-url http://localhost:9000 s3 ls

# Create bucket
aws --endpoint-url http://localhost:9000 s3 mb s3://my-bucket

# Upload file
aws --endpoint-url http://localhost:9000 s3 cp test.txt s3://my-bucket/

# List objects
aws --endpoint-url http://localhost:9000 s3 ls s3://my-bucket/

# Download file
aws --endpoint-url http://localhost:9000 s3 cp s3://my-bucket/test.txt downloaded.txt
```

### 5. Test with curl

```bash
# Health check (liveness)
curl http://localhost:9000/minio/health/live

# Health check (readiness)
curl http://localhost:9000/minio/health/ready
```

### 6. Verify PVC and Storage

```bash
# Check PVC status
kubectl get pvc data-minio-0

# Check volume usage
kubectl exec -it minio-0 -- df -h /data

# Check data directory
kubectl exec -it minio-0 -- ls -la /data
```

## Cleanup

```bash
# Delete all resources
kubectl delete -f minio/

# Delete PVC (optional - remove persistent data)
kubectl delete pvc data-minio-0
```
