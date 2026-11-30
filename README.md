# MD05 — SS10 — Bài 02: Tạo user deploy, cài Docker Engine & Docker Compose

Repo: `md05_ss10_bai_02` · Chi nhánh: `main` · Tag: `ss10-bai-02`
Tác giả: `ng.trgg.phcc <phuockt04062005@gmail.com>` · GitHub: `ng-trng-phcc`

## 1. Mục tiêu

- Kế thừa VM `rikkei-staging` từ Bài 01, không tạo lại máy ảo.
- Tạo user `deploy` (không phải root), cấp quyền sudo và đưa vào nhóm `docker`.
- Cài Docker Engine và Docker Compose plugin từ repository chính thức của Docker.
- Kiểm chứng `deploy` chạy Docker **không cần sudo**, chạy được container thật và Compose.
- Lưu lịch sử lệnh đã thực thi và bằng chứng ảnh, đẩy lên GitHub kèm Release.

## 2. Hạ tầng kế thừa từ Bài 01

| Thành phần | Giá trị |
|---|---|
| VM | `rikkei-staging` (QEMU/KVM, libvirt system) |
| Hostname | `staging-server` |
| HĐH | Ubuntu 22.04.5 LTS (jammy) |
| CPU / RAM / Disk | 2 vCPU / 2048 MiB / 20 GiB QCOW2 |
| Mạng | libvirt default NAT |
| IP guest | `192.168.122.187/24` (IP riêng, không phải IP public) |
| SSH | `rikkei-staging` (ubuntu), `rikkei-deploy` (deploy) |
| Khóa SSH | `~/.ssh/id_ed25519_rikkei_staging` (dùng chung cho cả hai alias) |

Không cài Docker trên máy host openSUSE; host vẫn chỉ có CLI Docker 29.9.2-ce và **không có** socket daemon (`/var/run/docker.sock` không tồn tại).

## 3. Quản lý user & nâng quyền root

- Kiểm tra đặc quyền: từ user `ubuntu`, dùng `sudo -n whoami` → `root`, `sudo -n id` → `uid=0(root)`.
  Không bật đăng nhập root qua SSH.
- Tạo user: `sudo adduser deploy` (mật khẩu do người dùng tự nhập trong terminal tương tác;
  không ghi lại mật khẩu vào script, log hay báo cáo).
- Home `/home/deploy`, shell `/bin/bash`, group chính `deploy` (GID 1001).
- Cấp sudo có kiểm soát: `sudo usermod -aG sudo deploy`; chính sách là `(ALL : ALL) ALL`,
  **không** cấu hình passwordless sudo cho deploy.
- `sudo whoami` trong phiên đăng nhập `deploy` trả về `root` sau khi nhập mật khẩu.

## 4. SSH cho deploy

- Chỉ **public key** `~/.ssh/id_ed25519_rikkei_staging.pub` được cài vào
  `/home/deploy/.ssh/authorized_keys`.
- Quyền: `/home/deploy/.ssh` = `700 deploy:deploy`, `authorized_keys` = `600 deploy:deploy`.
- Không copy private key vào VM, không dùng lại khóa GitHub, không bật password auth.
- Trên host bổ sung alias `rikkei-deploy` (giữ nguyên `github.com` và `rikkei-staging`):

```ssh-config
Host rikkei-deploy
    HostName 192.168.122.187
    User deploy
    IdentityFile ~/.ssh/id_ed25519_rikkei_staging
    IdentitiesOnly yes
    AddKeysToAgent yes
```

## 5. Cài Docker Engine & Docker Compose

Cài theo tài liệu chính thức hiện hành: https://docs.docker.com/engine/install/ubuntu/

- Kiểm tra trước: không có gói `docker.io`, `docker-compose`, `containerd`, `runc` nào
  → không cần gỡ gói xung đột (không có dữ liệu nào bị xóa).
- prerequisites: `ca-certificates`, `curl`.
- Khóa ký: `/etc/apt/keyrings/docker.asc` tải từ `https://download.docker.com/linux/ubuntu/gpg`
  (**không** dùng `apt-key`).
- Repository: `/etc/apt/sources.list.d/docker.sources` dạng deb822 với
  `Suites: jammy`, `Components: stable`, `Architectures: amd64`,
  `Signed-By: /etc/apt/keyrings/docker.asc`.
- Gói đã cài: `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`,
  `docker-compose-plugin`.

Phiên bản thực tế:

| Thành phần | Phiên bản |
|---|---|
| Docker Engine (client/server) | 29.10.1 (build c48360f), API 1.57 |
| Docker Compose (CLI plugin) | v5.8.1 |
| containerd | v2.4.2 |

Docker Compose là **plugin của Docker CLI** (`docker compose version`), không phải binary `docker-compose` độc lập.

## 6. Dịch vụ & nhóm Docker

```bash
sudo systemctl enable --now docker.service containerd.service
sudo usermod -aG docker deploy
```

- `docker`: active / enabled · `containerd`: active / enabled.
- Socket: `/var/run/docker.sock` = `660 root:docker` (không nới thành 666).
- Không có listener TCP 2375/2376 (không expose daemon ra mạng).
- `id deploy` → `groups=1001(deploy),27(sudo),998(docker)`; `getent group docker` → `docker:x:998:deploy`.
- Quyền nhóm có hiệu lực trong **phiên SSH mới**, không dùng shell cũ trước khi đổi nhóm.

## 7. Kết quả kiểm chứng chức năng

Tất cả chạy bằng `deploy`, không dùng sudo (trừ Test B):

| Test | Kết quả |
|---|---|
| A — `whoami`, `id`, `groups` | `deploy`, uid 1001, `sudo docker` |
| B — `sudo whoami` | `root` (người dùng tự nhập mật khẩu) |
| C — `docker --version` | 29.10.1 |
| D — `docker compose version` | v5.8.1 |
| E — `docker version`, `docker ps` | client/server OK, không lỗi socket |
| F — `docker run --rm hello-world` | "Hello from Docker!", exit 0, container tự xóa |
| G — Compose (`config -q`, `up --exit-code-from`, `down`) | `COMPOSE_CONFIG_OK`, `COMPOSE_UP_RC=0`, resource dọn sạch |
| H — SSH mới, `id`, `docker ps`, compose | nhóm `docker` vẫn hiện, Docker vẫn chạy |

## 8. Bảo mật

- `deploy` là user thường (uid 1001), có sudo và docker group; **không phải root**.
- `ubuntu` vẫn đăng nhập và sudo bình thường.
- SSH: `PermitRootLogin no`, `PasswordAuthentication no` (đã ghi rõ trong
  `/etc/ssh/sshd_config.d/99-rikkei-hardening.conf`).
- Không có private key nào trong VM (đã quét `/home`, `/root`).
- Xác thực GitHub (`ng-trng-phcc`) không thay đổi.
- **Lưu ý quan trọng:** nhóm `docker` trao quyền tương đương root trên host thông qua socket daemon.
  `deploy` là tài khoản đặc quyền; không nên xem đây là cơ chế cô lập mạnh. Không chạy mã không tin cậy bằng user này.

## 9. Bằng chứng

### Phiên làm việc deploy + phiên bản Docker

![Docker versions as deploy](homework/session_10/exercise_02/docker_version_deploy.png)

### Container hello-world chạy thật

![Hello world](homework/session_10/exercise_02/docker_hello_world.png)

Toàn bộ lệnh đã chạy (theo thứ tự, phân biệt host / ubuntu / root / deploy):
[`linux_commands.txt`](homework/session_10/exercise_02/linux_commands.txt)

Băm SHA-256:

```
eb739f892bc7dbbb04d1ea3833a7656337b450dd935065638951cda5714675c4  docker_version_deploy.png
03169a3fb5a3acd43858f22c9d3921273e880e5a4458b37805325b9cf2d10dcc  docker_hello_world.png
5222f86f43f5665b824805c4c4f35ecd7653de16c55d52995d71c4138bc1ffea  linux_commands.txt
```

## 10. Kết nối lại trong tương lai

```bash
ssh rikkei-staging        # user ubuntu (quản trị)
ssh rikkei-deploy         # user deploy (thực hành Docker)
docker version            # chạy trực tiếp, không sudo
docker compose version
```

VM được giữ nguyên, đang chạy; Docker daemon đang chạy; không cài Nginx/Java/PostgreSQL
và không triển khai ứng dụng nào — dành cho các bài Session 10 tiếp theo.
