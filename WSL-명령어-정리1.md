# WSL 명령어 정리

Windows Subsystem for Linux(WSL)에서 사용할 수 있는 주요 명령어 목록입니다.

## 📌 WSL 기본 명령어
| 명령어 | 설명 |
|--------|------|
| `wsl` | 기본적으로 WSL을 실행하는 명령어 |
| `wsl --install` | WSL을 설치하는 명령어 (Windows 11에서는 기본 설치됨) |
| `wsl --update` | WSL을 최신 버전으로 업데이트 |
| `wsl --set-version <배포판> <버전>` | 특정 배포판을 WSL 1 또는 WSL 2로 변경 |
| `wsl --set-default-version 2` | 새로 설치되는 배포판의 기본 버전을 WSL 2로 설정 |
| `wsl -l` 또는 `wsl --list` | 설치된 리눅스 배포판 목록 보기 |
| `wsl -l -v` | 설치된 배포판의 버전 정보까지 출력 |
| `wsl --set-default <배포판>` | 기본으로 사용할 WSL 배포판 설정 |
| `wsl --terminate <배포판>` | 지정한 배포판을 종료 |
| `wsl --unregister <배포판>` | 특정 배포판을 WSL에서 제거 (삭제됨) |
| `wsl --shutdown` | 모든 WSL 인스턴스를 종료 |
| `wsl --exec <명령어>` | 특정 WSL 명령어 실행 (ex: `wsl --exec ls`) |
| `wsl --help` | WSL 명령어 도움말 보기 |

---

## 🛠 WSL 환경 관련 명령어
| 명령어 | 설명 |
|--------|------|
| `cat /etc/os-release` | 현재 실행 중인 리눅스 배포판 정보 확인 |
| `uname -r` | 사용 중인 WSL 커널 버전 확인 |
| `df -h` | 파일 시스템의 디스크 사용량 확인 |
| `free -m` | 메모리 사용량 확인 |
| `top` | 실시간 프로세스 및 시스템 리소스 확인 |
| `htop` | `top`보다 보기 편한 프로세스 관리 툴 (설치 필요) |
| `ps aux` | 실행 중인 프로세스 목록 확인 |
| `kill <PID>` | 특정 프로세스 종료 (PID는 `ps aux`로 확인 가능) |

---

## 📂 파일 및 디렉터리 관련 명령어
| 명령어 | 설명 |
|--------|------|
| `ls` | 현재 디렉터리의 파일 목록 출력 |
| `cd <경로>` | 특정 디렉터리로 이동 |
| `pwd` | 현재 디렉터리 경로 출력 |
| `mkdir <디렉터리명>` | 새 디렉터리 생성 |
| `rm -rf <디렉터리>` | 디렉터리 및 내부 파일 삭제 |
| `cp <파일1> <파일2>` | 파일 복사 |
| `mv <파일1> <파일2>` | 파일 이동 또는 이름 변경 |
| `find / -name "<파일명>"` | 특정 파일 찾기 |

---

## 🌐 네트워크 관련 명령어
| 명령어 | 설명 |
|--------|------|
| `ifconfig` 또는 `ip a` | 네트워크 인터페이스 정보 확인 |
| `ping <주소>` | 네트워크 연결 확인 |
| `curl <URL>` | 웹 요청 보내기 |
| `wget <URL>` | 파일 다운로드 |
| `netstat -tulnp` | 현재 열려 있는 네트워크 포트 확인 |
| `ssh <사용자>@<IP>` | 원격 서버 SSH 접속 |

---

## 📦 소프트웨어 설치 및 패키지 관리
| 명령어 | 설명 |
|--------|------|
| `sudo apt update` | 패키지 목록 업데이트 (Ubuntu 계열) |
| `sudo apt upgrade` | 모든 패키지 최신 버전으로 업그레이드 |
| `sudo apt install <패키지명>` | 특정 패키지 설치 |
| `sudo apt remove <패키지명>` | 패키지 삭제 |
| `sudo apt autoremove` | 불필요한 패키지 정리 |

---

## 🔄 WSL과 Windows 간 파일 공유
| 명령어 | 설명 |
|--------|------|
| `explorer.exe .` | 현재 WSL 디렉터리를 Windows 파일 탐색기로 열기 |
| `wslpath <윈도우 경로>` | Windows 경로를 WSL에서 사용 가능한 경로로 변환 |
| `cd /mnt/c` | Windows C 드라이브 접근 |
| `cp test.txt /mnt/c/Users/내아이디/Desktop/` | WSL에서 Windows 바탕화면으로 파일 복사 |

---
