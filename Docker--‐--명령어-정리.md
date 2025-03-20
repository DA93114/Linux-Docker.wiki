# Docker CMD 명령어 정리

---

## Docker 실행 및 정보 확인

| 명령어 | 설명 |
|--------|------|
| `wsl docker --version` | Docker 버전 확인 |
| `wsl docker info` | 현재 Docker 시스템 정보 확인 |
| `wsl docker ps` | 실행 중인 컨테이너 목록 확인 |
| `wsl docker ps -a` | 중지된 컨테이너 포함 모든 컨테이너 목록 확인 |
| `wsl docker inspect <컨테이너명>` | 특정 컨테이너의 상세 정보 확인 |
| `wsl docker system info` | Docker 시스템 전체 상태 확인 |
| `wsl docker system df` | Docker 리소스 사용량 확인 |
| `wsl docker events` | Docker 이벤트 실시간 스트림 보기 |

---

## 컨테이너 실행 및 관리

| 명령어 | 설명 |
|--------|------|
| `wsl docker run -it --name my_container ubuntu bash` | Ubuntu 컨테이너 실행 및 터미널 접속 |
| `wsl docker run -d --name my_container nginx` | nginx 컨테이너 백그라운드 실행 |
| `wsl docker start <컨테이너명>` | 특정 컨테이너 시작 |
| `wsl docker stop <컨테이너명>` | 특정 컨테이너 중지 |
| `wsl docker restart <컨테이너명>` | 특정 컨테이너 재시작 |
| `wsl docker rm <컨테이너명>` | 특정 컨테이너 삭제 |
| `wsl docker kill <컨테이너명>` | 강제 종료(Kill) |
| `wsl docker attach <컨테이너명>` | 실행 중인 컨테이너에 연결 |
| `wsl docker logs <컨테이너명>` | 특정 컨테이너의 로그 확인 |
| `wsl docker top <컨테이너명>` | 컨테이너 내부 실행 중인 프로세스 확인 |

---

## 컨테이너 내부 명령 실행

| 명령어 | 설명 |
|--------|------|
| `wsl docker exec -it <컨테이너명> bash` | 실행 중인 컨테이너 내부에서 bash 실행 |
| `wsl docker exec -it <컨테이너명> ls -l /` | 컨테이너 내부에서 파일 목록 확인 |
| `wsl docker exec -it <컨테이너명> cat /etc/os-release` | 컨테이너 내부 OS 정보 확인 |

---

## 컨테이너 네트워크 관리

| 명령어 | 설명 |
|--------|------|
| `wsl docker network ls` | 네트워크 목록 확인 |
| `wsl docker network create --driver bridge my_network` | 새로운 브리지 네트워크 생성 |
| `wsl docker network inspect my_network` | 특정 네트워크 상세 정보 확인 |
| `wsl docker network connect my_network my_container` | 컨테이너를 특정 네트워크에 연결 |
| `wsl docker network disconnect my_network my_container` | 컨테이너를 특정 네트워크에서 분리 |

---

## 이미지 관리

| 명령어 | 설명 |
|--------|------|
| `wsl docker images` | 로컬 저장소에 있는 Docker 이미지 목록 확인 |
| `wsl docker pull ubuntu` | Ubuntu 이미지 다운로드 |
| `wsl docker rmi <이미지명>` | 특정 이미지 삭제 |
| `wsl docker build -t my_image .` | 현재 디렉터리의 Dockerfile을 기반으로 이미지 빌드 |
| `wsl docker tag my_image myrepo/my_image:v1` | 이미지 태그 설정 |
| `wsl docker push myrepo/my_image:v1` | Docker Hub 또는 프라이빗 레지스트리에 이미지 업로드 |

---

## 볼륨 관리

| 명령어 | 설명 |
|--------|------|
| `wsl docker volume create my_volume` | 새로운 볼륨 생성 |
| `wsl docker volume ls` | 생성된 볼륨 목록 확인 |
| `wsl docker volume inspect my_volume` | 특정 볼륨의 상세 정보 확인 |
| `wsl docker volume rm my_volume` | 특정 볼륨 삭제 |

---

## 컨테이너 백업 및 복원

| 명령어 | 설명 |
|--------|------|
| `wsl docker export -o backup.tar my_container` | 특정 컨테이너의 파일 시스템을 `.tar`로 백업 |
| `wsl docker import backup.tar my_new_image` | `.tar` 파일을 새로운 Docker 이미지로 복원 |
| `wsl docker save -o my_image.tar my_image` | 특정 Docker 이미지를 `.tar` 파일로 저장 |
| `wsl docker load -i my_image.tar` | `.tar` 파일로 저장된 Docker 이미지를 로드 |

---

## Docker Compose (CMD에서 실행)

| 명령어 | 설명 |
|--------|------|
| `wsl docker-compose up -d` | `docker-compose.yml`을 기반으로 컨테이너 실행 |
| `wsl docker-compose down` | 실행 중인 Compose 환경 종료 및 정리 |
| `wsl docker-compose ps` | 실행 중인 Compose 서비스 목록 확인 |

---

## 시스템 정리 및 최적화

| 명령어 | 설명 |
|--------|------|
| `wsl docker system prune -a` | 사용하지 않는 컨테이너, 이미지, 볼륨, 네트워크 정리 |
| `wsl docker builder prune` | 사용하지 않는 빌드 캐시 삭제 |
| `wsl docker container prune` | 중지된 컨테이너 모두 삭제 |
| `wsl docker image prune -a` | 사용하지 않는 이미지 모두 삭제 |
| `wsl docker volume prune` | 사용하지 않는 볼륨 삭제 |
| `wsl docker network prune` | 사용하지 않는 네트워크 삭제 |

---

## Docker CMD 명령어 요약

- `wsl docker`를 사용하여 CMD에서 직접 Docker 명령어 실행 가능
- `docker run`을 사용하여 컨테이너를 실행할 수 있음
- `-v` 옵션을 사용하여 볼륨을 마운트하여 데이터 보존 가능
- `docker network` 명령어로 컨테이너 간 통신 설정 가능
- `docker-compose`를 활용하면 복잡한 환경을 쉽게 구성할 수 있음
- `docker export/import` 또는 `docker save/load`를 사용하여 컨테이너 및 이미지를 백업/복원 가능

---

