# WSL 관련 CMD 명령어 정리

---

## WSL 실행 및 관리 명령어
| 명령어 | 설명 |
|--------|------|
| `wsl` | 기본적으로 WSL을 실행하는 명령어 (기본 배포판 실행) |
| `wsl --install` | WSL을 설치하는 명령어 (Windows 11에서는 기본 설치됨) |
| `wsl --update` | WSL을 최신 버전으로 업데이트 |
| `wsl --status` | WSL 설치 상태 및 기본 버전 확인 |
| `wsl --version` | 현재 WSL 버전 확인 |
| `wsl --help` | WSL 명령어 도움말 보기 |

---

## WSL 배포판 관련 명령어
| 명령어 | 설명 |
|--------|------|
| `wsl -l` 또는 `wsl --list` | 설치된 리눅스 배포판 목록 보기 |
| `wsl -l -v` | 설치된 배포판의 버전 정보까지 출력 |
| `wsl --set-version <배포판> <버전>` | 특정 배포판을 WSL 1 또는 WSL 2로 변경 |
| `wsl --set-default-version <버전>` | 새로 설치되는 배포판의 기본 버전(WSL 1 또는 2) 설정 |
| `wsl --set-default <배포판>` | 기본으로 사용할 WSL 배포판 설정 |
| `wsl --install -d <배포판>` | 특정 배포판 설치 (ex: `wsl --install -d Ubuntu`) |
| `wsl --terminate <배포판>` | 특정 WSL 배포판 종료 |
| `wsl --unregister <배포판>` | 특정 배포판을 WSL에서 제거 (완전 삭제) |
| `wsl --shutdown` | 모든 WSL 인스턴스를 종료 |

---

## WSL 내에서 특정 명령 실행하기
| 명령어 | 설명 |
|--------|------|
| `wsl <명령어>` | WSL 내에서 특정 명령어 실행 (ex: `wsl ls`) |
| `wsl -d <배포판>` | 특정 WSL 배포판 실행 (ex: `wsl -d Ubuntu`) |
| `wsl -u <사용자>` | 특정 WSL 사용자 계정으로 실행 |
| `wsl -e <명령어>` 또는 `wsl --exec <명령어>` | 특정 명령어 실행 (ex: `wsl --exec bash`) |
| `wsl ~` | WSL을 홈 디렉터리에서 실행 |
| `wsl --cd <경로>` | 특정 경로에서 WSL 실행 (ex: `wsl --cd /mnt/c/Users/내아이디`) |

---

## WSL과 Windows 간 파일 공유
| 명령어 | 설명 |
|--------|------|
| `wsl explorer.exe .` | 현재 WSL 디렉터리를 Windows 파일 탐색기로 열기 |
| `wsl explorer.exe /mnt/c/Users/<사용자명>/Documents` | 특정 WSL 디렉터리를 탐색기로 열기 |
| `wsl wslpath -w /home/<사용자명>` | WSL 경로를 Windows 경로로 변환 |

---

## CMD에서 WSL 패키지 설치 및 관리
| 명령어 | 설명 |
|--------|------|
| `wsl sudo apt update` | WSL 내부에서 패키지 목록 업데이트 |
| `wsl sudo apt upgrade` | WSL 내부에서 모든 패키지 최신 버전으로 업그레이드 |
| `wsl sudo apt install <패키지명>` | WSL 내부에서 특정 패키지 설치 |
| `wsl sudo apt remove <패키지명>` | WSL 내부에서 패키지 삭제 |
| `wsl sudo apt autoremove` | WSL 내부에서 불필요한 패키지 정리 |

---

## CMD에서 WSL을 활용해 Windows 프로그램 실행
| 명령어 | 설명 |
|--------|------|
| `wsl notepad.exe` | 메모장 실행 |
| `wsl explorer.exe` | 파일 탐색기 실행 |
| `wsl powershell.exe` | PowerShell 실행 |
| `wsl calc.exe` | 계산기 실행 |
| `wsl cmd.exe` | CMD 실행 |

---

## CMD에서 WSL 루트 파일 시스템 백업 및 복원
| 명령어 | 설명 |
|--------|------|
| `wsl --export <배포판> <파일경로>` | 특정 WSL 배포판을 `.tar` 파일로 백업 (ex: `wsl --export Ubuntu D:\backup.tar`) |
| `wsl --import <새배포판> <설치경로> <백업파일>` | 백업한 배포판을 새로운 배포판으로 복원 (ex: `wsl --import Ubuntu-Backup D:\WSL D:\backup.tar`) |

---

## WSL 기본 설정 관련 CMD 명령어
| 명령어 | 설명 |
|--------|------|
| `wsl notepad %USERPROFILE%\.wslconfig` | WSL 설정 파일을 메모장에서 열기 |

---

## WSL CMD 명령어 요약
- **모든 WSL 명령어는 CMD에서 실행할 수 있도록 `wsl`을 앞에 붙여야 합니다.**
- `wsl` 명령어만 입력하면 기본 배포판이 실행됩니다.
- 특정 배포판을 실행하려면 `wsl -d <배포판명>`을 사용하세요.
- Windows와 WSL 간 파일 공유를 위해 `/mnt/c/...` 경로를 사용합니다.
- `wsl --export` 및 `wsl --import`를 사용하여 WSL 배포판을 백업하고 복원할 수 있습니다.

---


