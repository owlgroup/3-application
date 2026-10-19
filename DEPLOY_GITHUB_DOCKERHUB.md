# Deploy Survey, Help Desk va Signatures

Tai lieu nay mo ta flow hien tai:

```text
GitHub source -> Docker image -> Docker Hub -> VPS Docker Compose -> Traefik + HTTPS
```

## 1. Thong tin dang chay

| App | Docker Hub image | URL | Port trong container |
| --- | --- | --- | --- |
| Survey | `owlgroup/survey:latest` | <https://survey.srv1707839.hstgr.cloud/?local> | 5263 |
| Help Desk | `owlgroup/help-desk:latest` | <https://help.srv1707839.hstgr.cloud/mock.html> | 5264 |
| Signatures | `owlgroup/signatures:latest` | <https://sign.srv1707839.hstgr.cloud/?mock=1> | 5265 |

Traefik doc router tu Docker labels tren cac container. Cac port app khong publish truc tiep ra host; Traefik nhan HTTPS o port 443 va chuyen request den container tren mang `opt_default`.

## 2. Publish image thu cong len Docker Hub

Yeu cau: Docker Desktop/Engine dang chay, da co quyen push vao Docker Hub namespace `owlgroup`, va source repo da duoc checkout.

Trong PowerShell, clone repo nay va dang nhap Docker Hub. Neu CLI hoi credential, nhap Docker Hub Personal Access Token truc tiep trong terminal, khong dat token trong file:

```powershell
git clone https://github.com/owlgroup/3-application.git
cd 3-application
docker context use desktop-linux
docker login --username owlgroup
```

Build ba image tu source trong thu muc `everything` va push len Hub:

```powershell
docker compose build survey help-desk signatures
docker compose push survey help-desk signatures
```

Compose local dung `Dockerfile.dev`; build context la root repo nay vi Dockerfile can ca `dev/` va `src/<app>/`. Cac duong dan sau phai co mat:

```text
dev/puter-localhost.mjs
src/survey/
src/help-desk/
src/signatures/
```

## 3. Deploy image len VPS

SSH vao VPS. Neu can nhap mat khau, nhap tai prompt cua SSH; khong ghi mat khau vao lenh, file Compose hay GitHub Secrets. File Compose server la `docker-compose.server.yml`, con override Traefik TLS la `docker-compose.traefik-ssl.yml`.

Copy hai file tu PowerShell:

```powershell
scp .\docker-compose.server.yml root@187.127.103.1:/opt/everything-apps-compose.yml
scp .\docker-compose.traefik-ssl.yml root@187.127.103.1:/docker/traefik/docker-compose.ssl-override.yml
```

Tren VPS, validate config roi pull va cap nhat ba app:

```bash
docker compose -f /opt/everything-apps-compose.yml config --quiet
docker compose -f /docker/traefik/docker-compose.yml -f /docker/traefik/docker-compose.ssl-override.yml config --quiet
docker compose -f /opt/everything-apps-compose.yml pull
docker compose -f /opt/everything-apps-compose.yml up -d --force-recreate
docker compose -f /docker/traefik/docker-compose.yml -f /docker/traefik/docker-compose.ssl-override.yml up -d
```

Kiem tra container va log:

```bash
docker compose -f /opt/everything-apps-compose.yml ps
docker logs --tail 100 traefik-traefik-1
docker logs --tail 100 opt-survey-1
docker logs --tail 100 opt-help-desk-1
docker logs --tail 100 opt-signatures-1
```

Kiem tra cac URL HTTPS tu may tinh:

```powershell
$urls = @(
  'https://survey.srv1707839.hstgr.cloud/?local',
  'https://help.srv1707839.hstgr.cloud/mock.html',
  'https://sign.srv1707839.hstgr.cloud/?mock=1'
)
foreach ($url in $urls) {
  (Invoke-WebRequest -Uri $url -UseBasicParsing).StatusCode
}
```

Moi URL can tra HTTP `200`. Certificate duoc Traefik/Let's Encrypt cap va luu trong volume `traefik_traefik-letsencrypt`.

## 4. Cap nhat sau nay

Sau khi co thay doi source, tren may build va push lai:

```powershell
docker compose build survey help-desk signatures
docker compose push survey help-desk signatures
```

Sau do tren VPS:

```bash
docker compose -f /opt/everything-apps-compose.yml pull
docker compose -f /opt/everything-apps-compose.yml up -d --force-recreate
```

`latest` la tag co the thay doi. Deploy luon bang `pull` truoc `up`; neu can rollback, tag image bang version/commit SHA thay vi chi dung `latest`.

## 5. Tu dong build/push bang GitHub Actions (tuy chon)

Repo nay la repo rieng `owlgroup/3-application`; workflow ben duoi co the duoc them truc tiep vao repo nay. Tao GitHub Actions secrets:

- `DOCKERHUB_USERNAME`: Docker Hub username.
- `DOCKERHUB_TOKEN`: Docker Hub access token co quyen push.

Vi du `.github/workflows/publish-dockerhub.yml` trong fork:

```yaml
name: Publish app images

on:
  push:
    branches: [main]
    paths:
      - 'src/survey/**'
      - 'src/help-desk/**'
      - 'src/signatures/**'
      - 'dev/**'
      - 'Dockerfile.dev'
      - '.dockerignore'
      - '.github/workflows/publish-dockerhub.yml'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        include:
          - app: survey
            port: '5263'
          - app: help-desk
            port: '5264'
          - app: signatures
            port: '5265'
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile.dev
          platforms: linux/amd64
          push: true
          tags: owlgroup/${{ matrix.app }}:latest
          build-args: |
            APP=${{ matrix.app }}
            PORT=${{ matrix.port }}
```

Workflow nay push `latest` khi co thay doi trong thu muc source. De truy vet/rollback tot hon, them tag commit SHA vao `tags`, vi du `owlgroup/${{ matrix.app }}:${{ github.sha }}`.

GitHub Actions chi publish image, khong tu SSH vao VPS. Sau khi workflow thanh cong, chay hai lenh `pull` va `up -d --force-recreate` tren VPS nhu muc 4. Khong nen luu SSH password trong GitHub Secrets; neu muon tu dong deploy, tao SSH key rieng, gioi han quyen va dung GitHub Environment secrets.

## 6. Cac loi da gap va cach xu ly

### `Could not resolve '../../dev/puter-localhost.mjs'`

Sparse checkout chi lay ba app, bo sot thu muc `dev` ma Vite config import. Clone day du hoac them `dev` vao sparse checkout:

```powershell
git -C everything sparse-checkout set dev src/survey src/help-desk src/signatures
```

### `Docker Desktop Linux Engine ... pipe ... not found`

Docker Engine local chua san sang. Mo Docker Desktop, doi Engine khoi dong roi kiem tra:

```powershell
docker info
docker context ls
```

Docker Desktop local va Docker Engine tren VPS la hai Docker context khac nhau. Lenh `docker compose` local khong tu deploy len VPS; can SSH vao VPS de chay Compose tren server.

### Docker Hub `unauthorized` khi `docker login`

Xac nhan username va namespace co quyen push. Dung Docker Hub Personal Access Token co quyen write thay cho password neu tai khoan bat buoc token:

```powershell
docker login --username <dockerhub-username>
```

Nhap token tai prompt. Khong dat token trong command line, file, commit hoac chat.

### Traefik restart voi `listen tcp :80: bind: address already in use`

Nginx tren VPS dang chiem port 80. Khong dung Nginx neu no co the dang phuc vu site khac. Traefik override hien tai dung TLS-ALPN challenge tren port 443 de cap SSL ma khong can bind port 80. Nginx van giu port 80; muon HTTP tu dong redirect sang HTTPS thi can cau hinh Nginx chuyen tiep/redirect rieng, hoac lap ke hoach chuyen port 80 cho Traefik.

### Vite tra `403 Forbidden` qua domain Traefik

Vite dev server tu choi Host header neu hostname chua duoc cho phep. Cac file `vite.config.js` da duoc them `server.allowedHosts` chi cho dung hostname:

- `survey.srv1707839.hstgr.cloud`
- `help.srv1707839.hstgr.cloud`
- `sign.srv1707839.hstgr.cloud`

Khi doi domain, sua hostname trong Vite config, build/push image, roi pull/recreate app tren VPS.

### `crypto.randomUUID is not a function`

Trinh duyet chi cung cap day du secure browser APIs trong secure context. Mo app bang HTTPS, khong dung IP HTTP hoac URL HTTP; Traefik/Let's Encrypt da cap HTTPS cho cac hostname tren.

### Help Desk `npm run build` loi duong dan `C:\\C:\\...`

License-check script cua Help Desk dang gap loi tao duong dan tren mot so moi truong Windows. Loi nay khong phai loi Docker runtime. Co the build trong Linux container/CI, hoac chay `npx vite build` de kiem tra rieng Vite config; khong bo qua license check trong pipeline production neu chua dieu tra va sua nguyen nhan.

## 7. Luu y quan trong ve production

Dockerfile hien tai chay `npm run dev` cua Vite va cac URL tren dang bat mock mode (`?local`, `mock.html`, `?mock=1`). Day la setup demo/dev, khong phai ban production: khong nen dung voi du lieu khach hang that, va mock data co the mat khi reset browser.

De chay production that, can chuyen Dockerfile sang `npm run build` va serve thu muc `dist/` bang web server production; dong thoi bo query/mock pages, xac nhan luong Puter/worker va data persistence theo README tung app. Giữ Compose labels va hostname Traefik, nhung cap nhat upstream port theo web server production (thuong la 80).

**Bao mat:** khong luu SSH password, Docker Hub token hay private key trong repo. Neu credential tung duoc ghi vao file/chat, rotate credential do va xoa khoi lich su noi luu neu co the.
