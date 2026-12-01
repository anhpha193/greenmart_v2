# GreenMart – triển khai lên Amazon EKS

Hướng dẫn chạy từ đầu đến cuối: chuẩn bị công cụ → tạo cluster EKS → bootstrap → Terraform (RDS, Valkey, S3, SQS) → đẩy image lên ECR → deploy → nạp dữ liệu cũ → monitoring (Grafana) → CloudFront → kiểm tải.

Chỉ dùng dịch vụ có trong AWS Free plan. Luồng request: người dùng → CloudFront → ALB → gateway (nginx) → web → các service → Valkey / SQS / RDS MySQL; ảnh sản phẩm nằm trên S3.
Region mặc định: `ap-southeast-1`. Các lệnh dạng `bash` chạy trong **Git Bash** (Windows) hoặc Linux/macOS.

---

## 1. Chuẩn bị công cụ

| Công cụ | Link cài đặt |
|---|---|
| AWS CLI v2 (không dùng bản quá cũ) | https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html |
| kubectl | https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/ |
| eksctl | https://eksctl.io/installation/ |
| helm | https://helm.sh/docs/intro/install/ |
| Terraform ≥ 1.5 | https://developer.hashicorp.com/terraform/install |

Kiểm tra version:
```bash
aws --version
kubectl version --client
eksctl version
helm version --short
```

Kiểm tra IAM user đã đăng nhập và có quyền tạo EKS cluster:
```bash
aws sts get-caller-identity
```

Nếu cần phiên tạm (MFA / assume role), PowerShell:
```powershell
$c = (aws sts get-session-token --output json | ConvertFrom-Json).Credentials
$env:AWS_ACCESS_KEY_ID = $c.AccessKeyId; $env:AWS_SECRET_ACCESS_KEY = $c.SecretAccessKey; $env:AWS_SESSION_TOKEN = $c.SessionToken
```

---

## 2. Tạo cluster EKS bằng `cluster-config.yaml`

```bash
eksctl create cluster -f cluster-config.yaml
```

Tắt extended support của EKS (tiết kiệm chi phí):
```bash
aws eks update-cluster-config --name devops-test-cluster --upgrade-policy supportType=STANDARD
```

Cập nhật kubeconfig (`~/.kube/config`, Windows: `C:\Users\<username>\.kube\config`):
```bash
aws eks update-kubeconfig --region ap-southeast-1 --name devops-test-cluster
```

Kiểm tra context và cluster:
```bash
kubectl config get-contexts
kubectl config use-context <tên-context>      # [tuỳ chọn] khi có nhiều cluster và context hiện tại chưa đúng
kubectl cluster-info
kubectl get nodes
```

> **Lưu ý:** có thể tạo nodegroup nhanh mà không cần file manifest:
> ```bash
> eksctl create nodegroup --cluster=<tên-cluster> --region=ap-southeast-1 --name=my-node-group \
>   --node-type=t3.medium --nodes=2 --nodes-min=2 --nodes-max=2 --managed
> ```

---

## 3. Bootstrap cluster bằng `infra/eks-bootstrap/bootstrap.sh`

```bash
CLUSTER_NAME=devops-test-cluster AWS_REGION=ap-southeast-1 bash infra/eks-bootstrap/bootstrap.sh
```

Script tự động chạy lần lượt:
1. Cài OIDC provider cho cluster – https://docs.aws.amazon.com/eks/latest/userguide/enable-iam-roles-for-service-accounts.html
2. Cài AWS Load Balancer Controller (ALB Ingress Controller) bằng Helm – https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html
3. Apply ứng dụng mẫu 2048 để thử ALB – https://docs.aws.amazon.com/eks/latest/userguide/alb-ingress.html#application-load-balancer-sample-application
4. Test thành công thì tự xoá app mẫu (`kubectl delete -f 2048_full.yaml --ignore-not-found`).

Biến hay dùng: `DEPLOY_SAMPLE=false` (bỏ qua app 2048), `ACTION=delete-sample` (chỉ xoá app mẫu), `INSTALL_TOOLS=true` (tự tải kubectl/eksctl/helm trên Linux).
Có thể chạy cùng script qua GitHub Actions (`.github/workflows/eks-bootstrap.yml`) hoặc Jenkins (`infra/eks-bootstrap/Jenkinsfile`).

---

## 4. Tạo RDS, Valkey, S3, SQS bằng Terraform

```bash
cd infra/terraform
# sửa cluster_name và các biến trong terraform.tfvars cho phù hợp
terraform init
terraform plan
terraform apply
terraform output next_steps                      # lấy rds_master_secret_arn (mật khẩu master) và rds_address (DB_HOST)
```

- Lấy output `rds_address` thay vào `DB_HOST` trong `k8s/overlays/eks/kustomization.yaml`.
- Terraform tự sinh mọi secret, tạo namespace `greenmart` + Secret `greenmart-secrets`, và chạy Job tạo 5 database + 5 user trên RDS.
- Cùng lúc tạo (phải có trước khi deploy overlay):
  - **ElastiCache Valkey** `cache.t4g.micro` (`elasticache.tf`): session của web (`cached_db`), cache sản phẩm/danh mục/khuyến mãi. Valkey lỗi thì ứng dụng đọc thẳng MySQL.
  - **S3** `greenmart-media-<account>` + VPC endpoint S3 (`s3-media.tf`): ảnh sản phẩm; catalog-service không còn ổ EBS nên chạy nhiều pod.
  - **SQS** `greenmart-order-events` + DLQ (`sqs.tf`): đơn hoàn tất → order-worker trừ tồn kho.
  - **ConfigMap `greenmart-infra`** (`REDIS_URL`, `MEDIA_BUCKET`, `ORDER_EVENTS_QUEUE_URL`, `AWS_REGION`) và **ServiceAccount IRSA** `catalog-service`, `order-service`, `order-worker` (`app-irsa.tf`).
  - Role Grafana chỉ đọc CloudWatch (`monitoring.tf`).
- Nếu cluster đã có addon `aws-ebs-csi-driver`, đặt `install_ebs_csi_addon = false`.
- **State chứa secret dạng plaintext** – không commit `terraform.tfstate`.
- `db_deletion_protection = true`: muốn xoá DB thì `terraform apply -var db_deletion_protection=false` rồi mới `terraform destroy`.

---

## 5. Đẩy image lên ECR

Tạo sẵn repository ECR cho từng service, rồi chạy ở thư mục gốc dự án:
```bash
ACCOUNT_ID=111122223333 AWS_REGION=ap-southeast-1 TAG=1.0.0 bash k8s/overlays/eks/push-images.sh
```
Sửa `images:` (account id, tag) trong `k8s/overlays/eks/kustomization.yaml` cho khớp.

---

## 6. Deploy lên EKS bằng overlay

```bash
kubectl apply -k k8s/overlays/eks
kubectl -n greenmart wait --for=condition=complete job -l app.kubernetes.io/component=migrate --timeout=300s   # đợi các Job migrate chạy xong
kubectl -n greenmart rollout status deploy/web deploy/gateway                                                  # xem web và gateway đã lên chưa
kubectl -n greenmart get ingress greenmart-alb -w                                                              # đợi cột ADDRESS có DNS của ALB
```

Lấy địa chỉ ALB vừa có, điền vào `PUBLIC_HOST` và `CSRF_TRUSTED_ORIGINS` (`http://<dns-ALB>`) trong `k8s/overlays/eks/kustomization.yaml`, rồi apply lại và restart:
```bash
kubectl apply -k k8s/overlays/eks
kubectl -n greenmart rollout restart deploy/user-service deploy/web
```

> Đăng nhập / thêm vào giỏ bị **403 CSRF** → `CSRF_TRUSTED_ORIGINS` chưa khớp chính xác với địa chỉ ALB.
> Nếu Job `migrate-*` cũ còn tồn tại mà đã đổi image: `kubectl -n greenmart delete job -l app.kubernetes.io/component=migrate` rồi apply lại.

Kiểm tra:
```bash
curl -i http://<dns-ALB>/gateway-health          # 200 ok
```

---

## 7. Đưa ảnh sản phẩm lên S3 và tạo tài khoản admin

```bash
BUCKET=$(kubectl -n greenmart get configmap greenmart-infra -o jsonpath='{.data.MEDIA_BUCKET}')
aws s3 sync media/products "s3://${BUCKET}/media/products/"
kubectl -n greenmart exec -it deploy/user-service    -- python manage.py createsuperuser
kubectl -n greenmart exec -it deploy/catalog-service -- python manage.py createsuperuser
```
> Gateway đọc `/media/` từ bucket qua VPC endpoint (bucket vẫn private). Ảnh upload mới ở trang admin được catalog-service ghi thẳng lên S3.

---

## 8. Chuyển dữ liệu từ SQLite của app cũ sang MySQL RDS

Tạo PVC cho dữ liệu cũ + pod tạm để upload file `db.sqlite3`, sau đó chạy Job `data-migrator`:
```bash
kubectl -n greenmart apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: greenmart-legacy-data
spec:
  storageClassName: ebs-gp3
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: legacy-uploader
spec:
  automountServiceAccountToken: false
  containers:
    - name: sh
      image: busybox:1.36
      command: ["sleep", "3600"]
      volumeMounts:
        - { name: legacy, mountPath: /legacy }
  volumes:
    - name: legacy
      persistentVolumeClaim:
        claimName: greenmart-legacy-data
EOF
```

Vào thư mục chứa `db.sqlite3`, rồi:
```bash
MSYS_NO_PATHCONV=1 kubectl -n greenmart cp ./db.sqlite3 legacy-uploader:/legacy/db.sqlite3   # copy DB vào pod
MSYS_NO_PATHCONV=1 kubectl -n greenmart exec legacy-uploader -- ls -la /legacy               # kiểm tra đã có db.sqlite3
kubectl -n greenmart delete pod legacy-uploader                                              # giải phóng volume cho Job
kubectl -n greenmart apply -f k8s/jobs/data-migrator.yaml
kubectl -n greenmart logs -f job/data-migrator
```
- Trong `k8s/jobs/data-migrator.yaml`: image trỏ về ECR, `MYSQL_USER` là `admin` (master user của RDS).
- Muốn chạy thử chỉ thống kê (không ghi gì): bỏ comment dòng `--dry-run` trong file Job, xoá Job rồi apply lại; thêm `--truncate` nếu cần ghi đè dữ liệu đích.

---

## 9. Monitoring chỉ bằng Grafana (Argo CD, Prometheus, Grafana)

- `gitops/apps/*.yaml.tpl`: Argo CD Application – `greenmart` (overlay `k8s/overlays/eks`), `monitoring-stack` (kube-prometheus-stack, release `kps`), `monitoring-extras` (PodMonitor, dashboard **GreenMart – Tổng quan**).
- Không dùng X-Ray và CloudWatch Container Insights. Grafana có datasource CloudWatch chỉ để đọc metric mặc định của ALB, RDS, ElastiCache, SQS, CloudFront (role chỉ đọc).
- Workflow `eks-step5-deploy-by-argocd` / `eks-step8-monitoring` render và apply các file trên.

Truy cập (PowerShell):
```powershell
# Argo CD  → https://localhost:18080  (user admin; nếu cổng 8080 bị Windows chặn thì dùng 18080)
kubectl -n argocd port-forward svc/argocd-server 18080:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | % { [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($_)) }

# Grafana  → http://localhost:3000  (user admin)
kubectl -n monitoring port-forward svc/kps-grafana 3000:80
kubectl -n monitoring get secret grafana-admin -o jsonpath="{.data.admin-password}" | % { [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($_)) }

# Prometheus → http://localhost:9090
kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 9090:9090
```

Dashboard Grafana: có sẵn **GreenMart – Tổng quan** (request/giây, 5xx, p95 theo service; CPU/RAM node; số pod HPA; ALB, RDS, Valkey, SQS, CloudFront). Import thêm (Dashboards → New → Import → nhập ID → chọn Prometheus):
`15760` Pods · `15758` Namespaces · `15759` Nodes · `15757` Global · `1860` Node Exporter Full.

> Panel "CPU … / Requests" của các dashboard import tính % **so với CPU request** của container, nên container request nhỏ trông % rất cao.

### CloudFront (`infra/terraform-edge`, workflow `EKS 10`)

Chạy sau khi ALB đã có địa chỉ:
```bash
cd infra/terraform-edge
terraform init
terraform apply -var cluster_name=greenmart -var alb_dns_name=$(kubectl -n greenmart get ingress greenmart-alb -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
kubectl -n greenmart rollout restart deploy/web deploy/user-service deploy/catalog-service   # nhận EXTRA_CSRF_TRUSTED_ORIGINS
terraform output cloudfront_domain                                                          # mở https://<domain>
```
- Cache ở edge: `/static/*`, `/media/*`. Trang động **không** cache (có CSRF token, tên user, giỏ hàng).

---

## 10. Kiểm tải bằng JMeter (`loadtest/jmeter/`)

> Chỉ chạy trên môi trường test. Mỗi lượt tạo session, giỏ hàng (và đơn hàng nếu `do_checkout=true`).

Cần Java 17+ và Apache JMeter 5.6.x (vd. giải nén ở `D:\apache-jmeter-5.6.3`). Chạy trong **Git Bash**:
```bash
export JMETER_HOME=/d/apache-jmeter-5.6.3
export PYTHONIOENCODING=utf-8
cd loadtest/jmeter
export BASE=http://<dns-ALB>                                  # dạng http(s)://host[:port], không có đường dẫn phía sau

python create_loadtest_users.py --base $BASE --count 100      # tạo user lt_user_0001..0100 (mật khẩu LoadTest2024x) + users.csv
./run-loadtest.sh $BASE smoke                                 # 1 phút, 3 luồng – chạy trước, phải 0% lỗi
./run-loadtest.sh $BASE load                                  # 10 phút: 40 khách + 10 user đăng nhập
./run-loadtest.sh $BASE stress                                # 10 phút: 150 khách + 40 user, tìm điểm gãy
./run-loadtest.sh $BASE soak                                  # 10 phút: tải vừa, xem tài nguyên có tăng dần
```
Kết quả: `results/<thời-gian>-<profile>/report/index.html`. Ghi đè tham số bằng `-J` ở cuối lệnh, vd. `./run-loadtest.sh $BASE load false -Jguest_threads=80 -Jduration=600`.

| Tham số (`profiles/*.properties` hoặc `-J`) | Ý nghĩa |
|---|---|
| `guest_threads` / `user_threads` | số khách duyệt web / số user đăng nhập |
| `rampup` / `duration` | giây tăng dần tải / tổng thời gian chạy (đã gồm rampup) |
| `think_ms` + `think_range_ms` | nghỉ giữa các request = `think_ms` + ngẫu nhiên `[0, think_range_ms]` |
| `max_ms` | ngưỡng SLA mỗi request (vượt = lỗi) |
| `do_checkout` | tham số thứ 3 của script; `true` = tạo đơn hàng thật |

Khi tải lớn: `export HEAP="-Xms1g -Xmx4g"`. Trong lúc chạy theo dõi `kubectl -n greenmart top pods`, `kubectl -n greenmart get hpa -w`, Grafana (dashboard **GreenMart – Tổng quan**: CPU node, p95, 5xx, ALB, RDS, Valkey).

### Kiểm tải bằng k6 (`loadtest/k6/`)

k6 nhẹ hơn JMeter nhiều: một máy tạo được vài nghìn req/s. Cài sẵn ở `D:\Tools\k6\k6.exe` (v1.0.0). Dùng chung `loadtest/jmeter/users.csv`.
```bash
cd loadtest/k6
./run-k6.sh "" smoke                     # 30 giây, phải 0% lỗi
./run-k6.sh "" capacity -e RPS=250       # giữ đều 250 req/s trong 4 phút
./run-k6.sh "" ramp -e RPS_MAX=500       # tăng 50 -> 500 req/s trong 4,5 phút, tự dừng khi lỗi > 10% (tìm trần)
./run-k6.sh "" stress                    # giống JMeter stress (350 người) để so sánh
./run-k6.sh "" spike -e RPS=300          # dội 50 -> 300 req/s trong 10 giây
```
`capacity`, `ramp`, `spike` dùng arrival rate: k6 giữ đúng số lượt/giây kể cả khi server chậm, nên đo được trần thật. Kết quả: `loadtest/k6/results/<thời-gian>-<profile>/summary.txt` (bảng theo từng bước G01–U09).

Dọn dữ liệu sau khi test:
```bash
kubectl -n greenmart exec deploy/user-service -- python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username__startswith='lt_user_').delete()"
```
```sql
-- order_db: xoá giỏ chưa hoàn tất
DELETE i FROM orders_orderitem i JOIN orders_order o ON o.id = i.order_id WHERE o.complete = 0;
DELETE FROM orders_order WHERE complete = 0;
-- web_db: xoá session
DELETE FROM django_session;
```

---

### Done ✅
