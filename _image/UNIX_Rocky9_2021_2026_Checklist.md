# Rocky Linux 9 UNIX 서버 취약점 분석·평가 체크리스트

2026판 67개와 2021판 72개 항목의 판단 기준, 증적 명령, 캡처 내용을 수록했다. 같은 번호가 판본에 따라 다른 항목을 가리키므로 보고서에는 판본과 코드를 같이 적는다. 페이지는 첨부 PDF를 열었을 때의 **파일 페이지** 기준이다. 각 판본의 관련 항목은 점검 목적이 이어지는 경우도 포함한다.

## 증적 수집 방법

- 대상 서버의 root Bash 셸에서 해당 항목에 필요한 명령만 실행한다. 명령은 설정 조회용이며 대상 서버에서 실제 실행하거나 판정하지 않았다.
- `hostname`, `date -Is`와 함께 실행 명령 및 판정 근거가 화면에 나오도록 캡처한다. 결과가 없으면 조회 범위, 파일 부재, 명령 오류 또는 정상적인 0건을 구분할 수 있게 앞뒤 출력을 남긴다.
- `acct`는 대상 계정, `home_dir`은 홈 경로, `scope`는 점검 경로 또는 마운트 지점, `target`은 점검할 파일·경로, `unit`은 systemd 유닛, `zone`은 활성 방화벽 존, `gid`는 숫자 GID, `pkg`는 패키지명, `since`는 조회 시작일, `url`은 승인된 점검 주소로 설정한다. 필요한 값만 지정한다. 예를 들어 `acct='appuser'`, `unit='tomcat.service'` 형식이다. `CLIENT_HOST`와 `ADMIN_IP`는 실제 접속 클라이언트의 호스트명과 IP로 바꾼다.
- 서비스 공통 증적은 `ss -lntup`, `systemctl list-sockets --all`, `systemctl list-unit-files --type=service --type=socket`으로 수집한다. 실제 데몬, 소켓 단위 기동, 비표준 포트, 별도 설치를 함께 확인한다. 미사용·해당 없음 처리 기준은 판본 및 진단 범위에 따른다.
- 명령은 Rocky Linux 9의 대표 구현을 기준으로 한다. 실제 사용 중인 서비스의 실행 인수·설정 경로·include·재정의를 확인한다. 제품이 다르면 제품별 유효 설정으로 대체한다. 실서버에 없는 명령이나 경로의 오류는 별도 기록한다.
- 화면에는 비밀번호 해시, 공유 비밀값, SNMP 인증값, 토큰을 제외한다. 출력이 길면 판정에 필요한 행을 캡처하고 원본은 민감정보를 가린 뒤 보고서 셀 메모 또는 별도 증적에 남긴다.
- 양호 요건을 충족하면 양호로 기록하고 미충족한 요건은 증적과 함께 기록한다. 판본 문구의 경계나 일부 조건 충족이 애매한 경우에는 적용한 판정 근거를 남긴다. 증적이 부족한 경우 확인 상태를 기록한다.

## 판본별 주요 변경

| 항목 | 2021판 | 2026판 |
|---|---|---|
| 비밀번호 정책 | U-02·U-46~U-48에서 복잡도·최소 길이·사용기간 점검 | U-02에 통합. 조치 기준에 최근 4회 이상 이력 포함 |
| /etc/hosts | U-09의 양호 문구 0600 이하 | U-19에서 0644 이하 |
| 예약 작업 | U-22 cron과 U-65 at | U-37로 통합 |
| NFS | U-25 접근 통제와 U-69 설정 파일 권한 | U-40에서 공유 접근 통제와 설정 파일 권한 확인 |
| 공유 서비스 | U-20 익명 FTP 차단 | U-35에서 실제 공유 서비스의 익명 접근 제한 확인 |
| FTP 접근 제어 | U-63은 ftpusers 소유권·권한 점검 | U-56은 접속 출발지 제한을 판정하고 ftpusers도 점검 사례에 포함 |
| 웹서비스 | U-35~U-41, U-71 | 2026판 UNIX 서버 항목표에 독립 코드 없음 |
| 로그 | U-43 정기적 검토·보고, U-72 정책 기반 로깅 | U-66 정책 기반 로깅, U-65 NTP 동기화 및 U-67 로그 권한 별도 점검 |


## 2026판 점검 항목

### 2026판 계정 관리

#### U-01 root 계정 원격 접속 제한

중요도 상 · 2026판 PDF 12쪽 · 2021판 관련 U-01

**판단 기준** · 원격 터미널 미사용 또는 root 직접 접속 차단. SSH는 적용 조건별 permitrootlogin no 확인. prohibit-password는 키 기반 직접 접속을 허용한다.

**명령어**

```bash
systemctl is-active sshd
ss -lntp
sshd -T -C user=root,host=CLIENT_HOST,addr=ADMIN_IP | grep '^permitrootlogin '
```

**캡처 내용** · 수신 프로세스·포트, 접속 조건과 적용값, Match/Include가 있다면 설정 파일·행 번호.

#### U-02 비밀번호 관리정책 설정

중요도 상 · 2026판 PDF 15쪽 · 2021판 관련 U-02, U-46, U-47, U-48

**판단 기준** · 비밀번호 관리 정책 적용. 가이드 조치 기준은 root 포함 영문·숫자·특수문자 조합 8자 이상, 최소 1일, 최대 90일, 최근 4회 이상 기억.

**명령어**

```bash
authselect current
grep -nHE '^[[:space:]]*(minlen|minclass|[duloc]credit|enforce_for_root|remember)([[:space:]]|=|$)' /etc/security/pwquality.conf{,.d/*.conf} /etc/security/pwhistory.conf
grep -nHE 'pam_(pwquality|pwhistory|unix)\.so' /etc/pam.d/{system-auth,password-auth,passwd}
grep -E '^PASS_(MAX|MIN|WARN)_DAYS' /etc/login.defs
chage -l "$acct"
```

**캡처 내용** · PAM 활성 행과 직접 지정 옵션, 길이·복잡도·root 적용·이력, 기존 대상 계정의 실제 사용기간. login.defs는 신규 기본값.

#### U-03 계정 잠금 임계값 설정

중요도 상 · 2026판 PDF 21쪽 · 2021판 관련 U-03

**판단 기준** · 유효 잠금 임계값이 1~10회. 미설정 또는 비활성 상태, 10회 초과는 취약.

**명령어**

```bash
authselect current
grep -nH 'pam_faillock\.so' /etc/pam.d/{system-auth,password-auth}
grep -nEv '^[[:space:]]*(#|$)' /etc/security/faillock.conf
faillock --user "$acct"
```

**캡처 내용** · PAM 호출 순서·옵션, deny·unlock_time 및 적용 대상. faillock.conf 미기재 시 PAM 인자와 패키지 기본값을 확인. faillock 사용자 출력은 실패 기록.

#### U-04 비밀번호 파일 보호

중요도 상 · 2026판 PDF 25쪽 · 2021판 관련 U-04

**판단 기준** · 섀도 비밀번호 사용 또는 비밀번호 암호화 저장.

**명령어**

```bash
awk -F: '{print $1, ($2=="x" ? "shadow" : ($2=="" ? "empty" : "other"))}' /etc/passwd
passwd -S "$acct"
stat -Lc '%a %U:%G %n' /etc/{passwd,shadow}
```

**캡처 내용** · 계정별 섀도 참조 상태와 대상 계정 상태. 해시 원문 제외.

#### U-05 root 이외의 UID가 ‘0’ 금지

중요도 상 · 2026판 PDF 27쪽 · 2021판 관련 U-44

**판단 기준** · root 외 UID 0 계정 없음.

**명령어**

```bash
getent passwd | awk -F: '$3==0 {print $1,$3,$7}'
```

**캡처 내용** · UID 0 전체와 계정명. 외부 계정 저장소가 있다면 해당 관리 목록 포함.

#### U-06 사용자 계정 su 기능 제한

중요도 상 · 2026판 PDF 29쪽 · 2021판 관련 U-45

**판단 기준** · su 실행을 지정 그룹으로 제한. root만 사용하는 서버는 가이드 예외 적용 가능.

**명령어**

```bash
grep -nH 'pam_wheel\.so' /etc/pam.d/su*
getent group wheel
id "$acct"
stat -Lc '%a %U:%G %n' "$(command -v su)"
```

**캡처 내용** · 유효 PAM 행, group= 지정 그룹, 소속 사용자, 실행 파일 권한.

#### U-07 불필요한 계정 제거

중요도 하 · 2026판 PDF 31쪽 · 2021판 관련 U-49

**판단 기준** · 불필요한 계정 없음.

**명령어**

```bash
getent passwd | cut -d: -f1,3,6,7
passwd -S "$acct"
lastlog -u "$acct"
last -F "$acct" | head
```

**캡처 내용** · 계정 용도, 상태, 로그인 이력, 담당자 확인. 로그인 이력만으로 서비스 계정을 판정하지 않는다.

#### U-08 관리자 그룹에 최소한의 계정 포함

중요도 중 · 2026판 PDF 32쪽 · 2021판 관련 U-50

**판단 기준** · 관리자 그룹에 업무상 필요한 계정만 포함.

**명령어**

```bash
getent group root wheel
getent passwd | awk -F: '$4==0 {print $1,$4}'
sudo -l -U "$acct"
```

**캡처 내용** · 관리자 그룹과 기본·보조 그룹 소속, 계정별 sudo 권한 및 승인 근거.

#### U-09 계정이 존재하지 않는 GID 금지

중요도 하 · 2026판 PDF 33쪽 · 2021판 관련 U-51

**판단 기준** · 운영에 필요 없는 그룹이 없어야 한다. 멤버가 비어 있어도 파일 또는 서비스가 사용할 수 있다.

**명령어**

```bash
getent group
getent passwd | cut -d: -f1,4
find "$scope" -xdev -gid "$gid" -print
```

**캡처 내용** · 그룹·기본 GID·보조 멤버, 파일 사용 여부와 담당자 확인.

#### U-10 동일한 UID 금지

중요도 중 · 2026판 PDF 34쪽 · 2021판 관련 U-52

**판단 기준** · 서로 다른 사용자에 같은 UID가 할당되지 않아야 한다.

**명령어**

```bash
getent passwd | awk -F: '{print $3,$1}' | sort -n
getent passwd | awk -F: '{n[$3]++; a[$3]=a[$3]" "$1} END {for (u in n) if(n[u]>1) print u,a[u]}'
```

**캡처 내용** · 전체 UID 대응표와 중복 행. 외부 계정 저장소가 열거를 제한하면 관리자 목록으로 보완.

#### U-11 사용자 Shell 점검

중요도 하 · 2026판 PDF 35쪽 · 2021판 관련 U-53

**판단 기준** · 로그인이 불필요한 계정에 false 또는 nologin 셸 적용.

**명령어**

```bash
getent passwd | cut -d: -f1,3,6,7
getent passwd sync shutdown halt
```

**캡처 내용** · 서비스 계정 셸과 전용 명령 계정의 운영 근거.

#### U-12 세션 종료 시간 설정

중요도 하 · 2026판 PDF 36쪽 · 2021판 관련 U-54

**판단 기준** · 세션 유휴 종료 600초 이하.

**명령어**

```bash
grep -nH 'TMOUT' /etc/profile /etc/bashrc /etc/profile.d/*.sh
declare -p TMOUT
```

**캡처 내용** · 시스템 설정과 대상 계정의 실제 Bash 로그인 셸에서 확인한 초 단위 값 및 읽기 전용 여부.

#### U-13 안전한 비밀번호 암호화 알고리즘 사용

중요도 중 · 2026판 PDF 37쪽

**판단 기준** · SHA-2 이상 또는 동등 수준의 안전한 비밀번호 해시 사용 여부. 가이드에 열거되지 않은 방식은 승인 기준 확인.

**명령어**

```bash
grep -nE '^[[:space:]]*ENCRYPT_METHOD' /etc/login.defs
grep -nH 'pam_unix\.so' /etc/pam.d/{system-auth,password-auth}
awk -F: 'BEGIN{OFS="\t"} {p=$2; sub(/^!+/,"",p); n=split(p,a,"$"); print $1,(p==""?"empty/locked":p
/^\*/?"disabled":n>=3?a[2]:"legacy/unknown")}' /etc/shadow
```

**캡처 내용** · 설정과 기존 해시 식별자만 캡처. 5·6은 SHA-256·SHA-512. 암호 해시 원문 제외.

### 2026판 파일 및 디렉터리 관리

#### U-14 root 홈, 패스 디렉터리 권한 및 패스 설정

중요도 상 · 2026판 PDF 39쪽 · 2021판 관련 U-05

**판단 기준** · root PATH 앞·중간에 현재 디렉터리 항목이 없어야 한다. 빈 항목도 현재 디렉터리를 의미하므로 확인한다.

**명령어**

```bash
sudo -i -u root -- printenv PATH
grep -nH 'PATH' /etc/profile /etc/bashrc /etc/profile.d/*.sh /root/.bash_profile /root/.bashrc
namei -l "$scope"
```

**캡처 내용** · 유효 PATH와 설정 근거, root 홈 및 신뢰하는 PATH 경로의 쓰기 권한.

#### U-15 파일 및 디렉터리 소유자 설정

중요도 상 · 2026판 PDF 40쪽 · 2021판 관련 U-06

**판단 기준** · 존재하지 않는 UID 또는 GID 소유 파일·디렉터리 없음.

**명령어**

```bash
findmnt -rn -o TARGET,FSTYPE
find "$scope" -xdev \( -nouser -o -nogroup \) -printf '%m %U:%G %p\n'
```

**캡처 내용** · 점검한 파일시스템과 발견 경로·숫자 UID/GID. 별도 영구 마운트마다 반복.

#### U-16 /etc/passwd 파일 소유자 및 권한 설정

중요도 상 · 2026판 PDF 41쪽 · 2021판 관련 U-07

**판단 기준** · /etc/passwd root 소유, 0644 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/passwd
```

**캡처 내용** · 권한·소유자·경로.

#### U-17 시스템 시작 스크립트 권한 설정

중요도 상 · 2026판 PDF 42쪽 · 2021판 관련 U-14

**판단 기준** · 실제 시스템 시작 스크립트 root 소유, 일반 사용자 쓰기 불가.

**명령어**

```bash
systemctl show "$unit" -p FragmentPath -p DropInPaths -p ExecStart
stat -Lc '%a %U:%G %n' "$target"
namei -l "$target"
getfacl -p "$target"
```

**캡처 내용** · 주요 서비스 유닛과 drop-in, ExecStart가 참조하는 스크립트 및 상위 경로·추가 ACL. 대상별 반복.

#### U-18 /etc/shadow 파일 소유자 및 권한 설정

중요도 상 · 2026판 PDF 44쪽 · 2021판 관련 U-08

**판단 기준** · /etc/shadow root 소유, 0400 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/shadow
```

**캡처 내용** · 권한·소유자·경로. 데이터 내용 제외.

#### U-19 /etc/hosts 파일 소유자 및 권한 설정

중요도 상 · 2026판 PDF 45쪽 · 2021판 관련 U-09

**판단 기준** · /etc/hosts root 소유, 0644 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/hosts
```

**캡처 내용** · 권한·소유자·경로. 2021판은 양호 문구의 0600 이하 기준.

#### U-20 /etc/(x)inetd.conf 파일 소유자 및 권한 설정

중요도 상 · 2026판 PDF 46쪽 · 2021판 관련 U-10

**판단 기준** · 사용 중인 (x)inetd 설정 파일 root 소유, 0600 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/inetd.conf /etc/xinetd.conf
find /etc/xinetd.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
systemctl list-sockets --all
```

**캡처 내용** · 파일 권한, 구성 경로 및 사용 여부. systemd 소켓은 실제 서비스 판정의 보조 증적.

#### U-21 /etc/(r)syslog.conf 파일 소유자 및 권한 설정

중요도 상 · 2026판 PDF 48쪽 · 2021판 관련 U-11

**판단 기준** · (r)syslog 설정 파일 root·bin·sys 중 하나 소유, 0640 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/rsyslog.conf
find /etc/rsyslog.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
```

**캡처 내용** · 주 설정 및 실제 include 파일의 권한과 소유자.

#### U-22 /etc/services 파일 소유자 및 권한 설정

중요도 상 · 2026판 PDF 49쪽 · 2021판 관련 U-12

**판단 기준** · /etc/services root·bin·sys 중 하나 소유, 0644 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/services
```

**캡처 내용** · 권한·소유자·경로.

#### U-23 SUID, SGID, Sticky bit 설정 파일 점검

중요도 상 · 2026판 PDF 50쪽 · 2021판 관련 U-13

**판단 기준** · 주요 실행 파일에 불필요한 SUID·SGID 없음. Sticky bit는 경로별 운영 목적 확인.

**명령어**

```bash
find "$scope" -xdev -type f -perm /6000 -printf '%m %u:%g %p\n'
find "$scope" -xdev -type d -perm -1000 -printf '%m %u:%g %p\n'
rpm -qf "$target"
```

**캡처 내용** · 특수 권한·경로·패키지 및 필요성. /usr·업무 설치 경로·별도 마운트 점검 범위 명시.

#### U-24 사용자, 시스템 환경변수 파일 소유자 및 권한 설정

중요도 상 · 2026판 PDF 51쪽 · 2021판 관련 U-14

**판단 기준** · 환경변수 파일은 root 또는 해당 계정 소유, 그 외 사용자에게 쓰기 권한 없음.

**명령어**

```bash
find "$home_dir" -maxdepth 1 -type f \( -name '.profile' -o -name '.bash*' -o -name '.cshrc' -o -name '.login' -o -name '.kshrc' \) -printf '%m %u:%g %p\n'
stat -Lc '%a %U:%G %n' /etc/profile /etc/bashrc /etc/profile.d/*.sh
getfacl -p "$target"
```

**캡처 내용** · 계정별 시작 파일 및 실제 참조 파일의 권한·ACL. 심볼릭 링크는 대상 권한도 확인.

#### U-25 world writable 파일 점검

중요도 상 · 2026판 PDF 52쪽 · 2021판 관련 U-15

**판단 기준** · world-writable 파일이 없거나, 발견 파일마다 권한 부여 사유를 확인한다.

**명령어**

```bash
find "$scope" -xdev -type f -perm -0002 -printf '%m %u:%g %p\n'
getfacl -p "$target"
```

**캡처 내용** · 발견 경로·권한·업무상 필요 근거 및 점검 범위.

#### U-26 /dev에 존재하지 않는 device 파일 점검

중요도 상 · 2026판 PDF 53쪽 · 2021판 관련 U-16

**판단 기준** · /dev를 점검하여 실제 장치와 대응하지 않는 불필요한 장치 파일을 방치하지 않는다.

**명령어**

```bash
find /dev -type f -print
find /dev \( -type b -o -type c \) -exec stat -c '%F %t:%T %n' {} +
udevadm info --query=path --name="$target"
```

**캡처 내용** · 의심 경로·종류·장치 번호와 장치 또는 컨테이너 구성상 용도. 가상·의사 장치는 별도 확인.

#### U-27 $HOME/.rhosts, hosts.equiv 사용 금지

중요도 상 · 2026판 PDF 54쪽 · 2021판 관련 U-17

**판단 기준** · rlogin/rsh/rexec 미사용 또는 신뢰 파일 root/해당 계정 소유, 0600 이하, + 설정 없음.

**명령어**

```bash
ss -lntup
stat -Lc '%a %U:%G %n' /etc/hosts.equiv "$home_dir/.rhosts"
grep -nH '^[[:space:]]*+' /etc/hosts.equiv "$home_dir/.rhosts"
```

**캡처 내용** · 서비스 활성과 신뢰 파일 유무·권한·와일드카드 항목.

#### U-28 접속 IP 및 포트 제한

중요도 상 · 2026판 PDF 56쪽 · 2021판 관련 U-18

**판단 기준** · 허용 호스트의 출발지 IP와 서비스 포트가 제한되어야 한다.

**명령어**

```bash
firewall-cmd --get-active-zones
firewall-cmd --zone="$zone" --list-all
firewall-cmd --permanent --zone="$zone" --list-all
nft list ruleset
ss -lntup
```

**캡처 내용** · 활성 존·인터페이스·출발지·포트·rich rule 및 영구값. 외부 방화벽/AWS 보안 그룹 사용 시 실제 연결과 인바운드 규칙.

#### U-29 hosts.lpd 파일 소유자 및 권한 설정

중요도 하 · 2026판 PDF 61쪽 · 2021판 관련 U-55

**판단 기준** · /etc/hosts.lpd 없음. 불가피하게 사용 시 root 소유, 0600 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/hosts.lpd
```

**캡처 내용** · 파일 부재 또는 권한·소유자 및 파일 용도.

#### U-30 UMASK 설정 관리

중요도 중 · 2026판 PDF 62쪽 · 2021판 관련 U-56

**판단 기준** · umask 022 이상에 해당하는 보호 수준. 그룹·기타 쓰기 마스크 모두 확인.

**명령어**

```bash
grep -nH 'umask' /etc/profile /etc/bashrc /etc/profile.d/*.sh
umask
umask -S
```

**캡처 내용** · 대상 사용자의 실제 로그인 셸에서 확인한 숫자·기호 모드 및 설정 위치.

#### U-31 홈 디렉토리 소유자 및 권한 설정

중요도 중 · 2026판 PDF 65쪽 · 2021판 관련 U-57

**판단 기준** · 홈 소유자가 해당 계정이며 타 사용자 쓰기 권한 없음.

**명령어**

```bash
getent passwd "$acct"
stat -Lc '%a %U:%G %n' "$home_dir"
namei -l "$home_dir"
getfacl -p "$home_dir"
```

**캡처 내용** · 등록된 홈·소유자·쓰기 권한 및 ACL.

#### U-32 홈 디렉토리로 지정한 디렉토리의 존재 관리

중요도 중 · 2026판 PDF 66쪽 · 2021판 관련 U-58

**판단 기준** · 계정에 등록된 홈 디렉터리가 존재해야 한다.

**명령어**

```bash
getent passwd | cut -d: -f1,6,7
getent passwd | while IFS=: read -r name pass uid gid gecos dir shell; do [ -d "$dir" ] || printf '%s\t%s\t%s\n' "$name" "$dir" "$shell"; done
```

**캡처 내용** · 미존재 경로와 해당 계정. nologin 서비스 계정의 의도적인 경로는 운영 근거 기록.

#### U-33 숨겨진 파일 및 디렉토리 검색 및 제거

중요도 하 · 2026판 PDF 67쪽 · 2021판 관련 U-59

**판단 기준** · 불필요·의심 숨김 파일/디렉터리를 제거하고 방치하지 않는다.

**명령어**

```bash
find "$scope" -xdev -mindepth 1 -name '.*' -printf '%m %u:%g %p\n'
stat -Lc '%a %U:%G %y %n' "$target"
```

**캡처 내용** · 전체 점검 범위와 의심 파일의 정보·업무상 용도. 기본 환경 파일도 목록에는 포함.

### 2026판 서비스 관리

#### U-34 Finger 서비스 비활성화

중요도 상 · 2026판 PDF 68쪽 · 2021판 관련 U-19

**판단 기준** · Finger 비활성화.

**명령어**

```bash
systemctl list-unit-files | grep -i finger
systemctl list-sockets --all | grep -i finger
ss -lntp 'sport = :79'
```

**캡처 내용** · finger 유닛·소켓·TCP 79, inetd/xinetd 사용 시 서비스 정의 포함.

#### U-35 공유 서비스에 대한 익명 접근 제한 설정

중요도 상 · 2026판 PDF 70쪽 · 2021판 관련 U-20

**판단 기준** · 사용하는 공유 서비스의 익명 접근 차단. FTP·Samba·NFS 등 실제 사용 구성 기준.

**명령어**

```bash
grep -nE '^[[:space:]]*anonymous_enable=' /etc/vsftpd/vsftpd.conf
testparm -s
exportfs -v
ss -lntup
```

**캡처 내용** · FTP anonymous_enable, Samba guest 설정 및 공유별 guest 허용 여부, NFS 허용 대상과 인증 방식. 사용 서비스별 발췌.

#### U-36 r 계열 서비스 비활성화

중요도 상 · 2026판 PDF 77쪽 · 2021판 관련 U-21

**판단 기준** · 불필요한 r 계열 서비스 비활성화.

**명령어**

```bash
systemctl list-unit-files | grep -Ei 'rlogin|rsh|rexec|xinetd'
ss -lntp '( sport = :512 or sport = :513 or sport = :514 )'
```

**캡처 내용** · 유닛/소켓 및 포트. inetd/xinetd 활성 시 login·shell·exec 설정.

#### U-37 crontab 설정파일 권한 설정 미흡

중요도 상 · 2026판 PDF 80쪽 · 2021판 관련 U-22, U-65

**판단 기준** · 일반 사용자의 crontab·at 실행 권한 제거, 관련 설정 파일 0640 이하. 둘 중 한 조건만 충족하면 부분 미충족 근거를 남긴다.

**명령어**

```bash
systemctl is-active crond atd
stat -Lc '%a %U:%G %n' /usr/bin/{crontab,at} /etc/{crontab,cron.allow,cron.deny,at.allow,at.deny}
find /etc/cron.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
getfacl -p /usr/bin/{crontab,at}
```

**캡처 내용** · 실행 파일 모드·그룹·ACL, 정책 파일·작업 파일 권한, 허용 명단과 누락 파일.

#### U-38 DoS 공격에 취약한 서비스 비활성화

중요도 상 · 2026판 PDF 83쪽 · 2021판 관련 U-23

**판단 기준** · DoS에 취약한 불필요 서비스 비활성화.

**명령어**

```bash
systemctl list-sockets --all
grep -RniE 'echo|discard|daytime|chargen' /etc/xinetd.d /etc/inetd.conf
ss -lntup '( sport = :7 or sport = :9 or sport = :13 or sport = :19 )'
ss -lntup '( sport = :53 or sport = :123 or sport = :161 )'
```

**캡처 내용** · TCP/UDP 7·9·13·19 수신과 서비스 정의 및 disable 값. 가이드에서 함께 언급된 DNS·NTP·SNMP는 불필요한 노출 여부와 운영 근거를 확인.

#### U-39 불필요한 NFS 서비스 비활성화

중요도 상 · 2026판 PDF 86쪽 · 2021판 관련 U-24

**판단 기준** · 불필요한 NFS 서버 관련 데몬 비활성화.

**명령어**

```bash
systemctl is-active nfs-server rpcbind rpcbind.socket
systemctl is-enabled nfs-server
ss -lntup '( sport = :111 or sport = :2049 )'
exportfs -v
```

**캡처 내용** · NFS 서버·소켓, 수신 및 export. RPC가 다른 업무에 필요하면 용도 기록.

#### U-40 NFS 접근 통제

중요도 상 · 2026판 PDF 89쪽 · 2021판 관련 U-25, U-69

**판단 기준** · NFS 공유 대상 제한 및 설정 파일 0644 이하. 설정 파일 소유자도 함께 수집.

**명령어**

```bash
exportfs -v
stat -Lc '%a %U:%G %n' /etc/exports
find /etc/exports.d -maxdepth 1 -type f -name '*.exports' -printf '%m %u:%g %p\n'
```

**캡처 내용** · export별 허용 클라이언트/CIDR, 와일드카드·옵션, 설정 파일 권한.

#### U-41 불필요한 automountd 제거

중요도 상 · 2026판 PDF 93쪽 · 2021판 관련 U-26

**판단 기준** · automountd/autofs 비활성화.

**명령어**

```bash
systemctl is-active autofs
systemctl list-units --type=automount --all
findmnt -t autofs,nfs,nfs4
```

**캡처 내용** · autofs 데몬과 실제 자동 마운트, systemd automount 사용 여부.

#### U-42 불필요한 RPC 서비스 비활성화

중요도 상 · 2026판 PDF 96쪽 · 2021판 관련 U-27

**판단 기준** · 불필요한 RPC 서비스 비활성화.

**명령어**

```bash
systemctl status rpcbind.service rpcbind.socket --no-pager
rpcinfo -p localhost
ss -lntup 'sport = :111'
```

**캡처 내용** · 등록 RPC 프로그램·포트와 사용 근거. 조회 실패 시 로컬 서비스·소켓 상태 함께 기록.

#### U-43 NIS, NIS+ 점검

중요도 상 · 2026판 PDF 99쪽 · 2021판 관련 U-28

**판단 기준** · NIS 비활성화 또는 불가피한 경우 NIS+ 사용.

**명령어**

```bash
systemctl list-unit-files | grep -Ei 'ypbind|ypserv|yppass|nis'
grep -nE '^(passwd|group|shadow):' /etc/nsswitch.conf
rpcinfo -p localhost
```

**캡처 내용** · NIS 계열 서비스, NSS 연동 및 RPC 등록.

#### U-44 tftp, talk 서비스 비활성화

중요도 상 · 2026판 PDF 102쪽 · 2021판 관련 U-29

**판단 기준** · tftp·talk·ntalk 비활성화.

**명령어**

```bash
systemctl list-unit-files | grep -Ei 'tftp|ntalk|talk'
systemctl list-sockets --all
ss -lunp '( sport = :69 or sport = :517 or sport = :518 )'
```

**캡처 내용** · UDP 69·517·518, 소켓 활성 및 inetd/xinetd 설정.

#### U-45 메일 서비스 버전 점검

중요도 상 · 2026판 PDF 105쪽 · 2021판 관련 U-30

**판단 기준** · 운영 메일 서비스에 최신 지원 보안 릴리스 적용.

**명령어**

```bash
ss -lntp '( sport = :25 or sport = :465 or sport = :587 )'
rpm -q postfix sendmail exim
postconf mail_version
dnf updateinfo list --updates --security
```

**캡처 내용** · 실제 MTA와 설치 릴리스, 벤더 보안 공지·백포트 및 설치 이력.

#### U-46 일반 사용자의 메일 서비스 실행 방지

중요도 상 · 2026판 PDF 111쪽 · 2021판 관련 U-32

**판단 기준** · 일반 사용자의 메일 큐 관리 실행 제한. Sendmail restrictqrun, Postfix postsuper 권한 등 구현별 확인.

**명령어**

```bash
grep -nEi 'PrivacyOptions|restrictqrun' /etc/mail/sendmail.{mc,cf}
stat -Lc '%a %U:%G %n' /usr/sbin/postsuper
getfacl -p /usr/sbin/postsuper
```

**캡처 내용** · 사용하는 MTA의 큐 관리 설정·권한 및 일반 사용자 접근 제한.

#### U-47 스팸 메일 릴레이 제한

중요도 상 · 2026판 PDF 113쪽 · 2021판 관련 U-31

**판단 기준** · 메일 릴레이를 승인된 네트워크/인증 사용자로 제한.

**명령어**

```bash
postconf mynetworks relay_domains smtpd_relay_restrictions smtpd_recipient_restrictions
postconf -P
grep -nEi 'promiscuous_relay|relay' /etc/mail/access /etc/mail/sendmail.mc
```

**캡처 내용** · 관련 매개변수, 서비스별 재정의, 승인 출발지/도메인 및 거부 규칙. 출력은 관련 행만 발췌.

#### U-48 expn, vrfy 명령어 제한

중요도 중 · 2026판 PDF 116쪽 · 2021판 관련 U-70

**판단 기준** · SMTP EXPN·VRFY를 제한. Sendmail noexpn·novrfy, Postfix는 VRFY 차단과 구현상 EXPN 지원 여부 확인.

**명령어**

```bash
grep -nEi 'PrivacyOptions|noexpn|novrfy' /etc/mail/sendmail.{mc,cf}
postconf disable_vrfy_command
postconf -P | grep -i vrfy
```

**캡처 내용** · 실제 MTA 및 프로토콜 명령의 제한 설정. 서비스별 재정의가 있으면 포함.

#### U-49 DNS 보안 버전 패치

중요도 상 · 2026판 PDF 118쪽 · 2021판 관련 U-33

**판단 기준** · DNS 서비스 보안 패치를 주기적으로 관리.

**명령어**

```bash
ss -lntup 'sport = :53'
rpm -q bind bind-libs
named -v
dnf updateinfo list --updates --security
```

**캡처 내용** · 실제 DNS 데몬·버전·패키지 릴리스, 벤더 공지와 최근 패치 기록.

#### U-50 DNS Zone Transfer 설정

중요도 상 · 2026판 PDF 121쪽 · 2021판 관련 U-34

**판단 기준** · Zone Transfer는 미허용 또는 승인된 대상에만 허용.

**명령어**

```bash
named-checkconf -px | less
```

**캡처 내용** · BIND zone/view/options별 allow-transfer와 참조 ACL. 실행 중인 named의 설정 경로·chroot 반영.

#### U-51 DNS 서비스의 취약한 동적 업데이트 설정 금지

중요도 중 · 2026판 PDF 122쪽

**판단 기준** · 동적 업데이트가 꺼져 있거나 활성 zone에서 승인된 주체로 접근 통제.

**명령어**

```bash
named-checkconf -px | less
systemctl show named -p ExecStart
```

**캡처 내용** · 대상 zone의 allow-update/update-policy, ACL 및 TSIG 키 이름. 공유 비밀값 제외.

#### U-52 Telnet 서비스 비활성화

중요도 중 · 2026판 PDF 124쪽 · 2021판 관련 U-60

**판단 기준** · Telnet 비활성화.

**명령어**

```bash
systemctl list-unit-files | grep -Ei 'telnet|sshd'
systemctl list-sockets --all
ss -lntp '( sport = :22 or sport = :23 )'
```

**캡처 내용** · Telnet 유닛·소켓·수신 및 SSH 사용 여부. 비표준 포트는 전체 ss 출력 대조.

#### U-53 FTP 서비스 정보 노출 제한

중요도 하 · 2026판 PDF 127쪽

**판단 기준** · FTP 접속 배너에 제품명·버전 등 불필요한 시스템 정보 미노출.

**명령어**

```bash
grep -nE '^(ftpd_banner|banner_file)=' /etc/vsftpd/vsftpd.conf
ss -lntp 'sport = :21'
```

**캡처 내용** · 유효 배너 설정과 참조 파일의 문구. 기본 배너만 사용하는 경우 제품 기본값 확인.

#### U-54 암호화되지 않는 FTP 서비스 비활성화

중요도 중 · 2026판 PDF 131쪽 · 2021판 관련 U-61

**판단 기준** · 암호화되지 않은 FTP 비활성화. FTPS는 인증·데이터 채널 모두 암호화 강제 여부 확인.

**명령어**

```bash
ss -lntp '( sport = :21 or sport = :990 )'
grep -nE '^(ssl_enable|force_local_logins_ssl|force_local_data_ssl|anonymous_enable|allow_anon_ssl|force_anon_logins_ssl|force_anon_data_ssl)=' /etc/vsftpd/vsftpd.conf
```

**캡처 내용** · 리스너와 평문 허용 여부. SSH SFTP는 SSH 서비스로 식별.

#### U-55 FTP 계정 Shell 제한

중요도 중 · 2026판 PDF 134쪽 · 2021판 관련 U-62

**판단 기준** · FTP 계정에 false 또는 nologin 셸 적용.

**명령어**

```bash
getent passwd ftp
```

**캡처 내용** · FTP 실행 설정에 명시된 전용 계정의 이름·셸. 계정이 다르면 해당 계정 조회.

#### U-56 FTP 서비스 접근 제어 설정

중요도 하 · 2026판 PDF 135쪽 · 2021판 관련 U-63

**판단 기준** · FTP 서버 접속을 지정 IP/호스트로 제한.

**명령어**

```bash
ss -lntp '( sport = :21 or sport = :990 )'
firewall-cmd --zone="$zone" --list-all
nft list ruleset
grep -nE '^(pasv_min_port|pasv_max_port)=' /etc/vsftpd/vsftpd.conf
```

**캡처 내용** · 제어·수동 데이터 포트와 허용 출발지. 상위 방화벽 적용 시 해당 규칙. 2021 U-63은 별도 파일 권한 기준.

#### U-57 Ftpusers 파일 설정

중요도 중 · 2026판 PDF 139쪽 · 2021판 관련 U-64

**판단 기준** · FTP root 접속 차단.

**명령어**

```bash
grep -nE '^(userlist_enable|userlist_deny|userlist_file|pam_service_name)=' /etc/vsftpd/vsftpd.conf
grep -nH -x root /etc/vsftpd/{ftpusers,user_list}
grep -nHE 'pam_listfile|ftpusers' /etc/pam.d/vsftpd
```

**캡처 내용** · root 포함 여부, 목록의 허용·거부 방향 및 실제 PAM 참조 경로.

#### U-58 불필요한 SNMP 서비스 구동 점검

중요도 중 · 2026판 PDF 141쪽 · 2021판 관련 U-66

**판단 기준** · SNMP 미사용.

**명령어**

```bash
systemctl is-active snmpd
systemctl is-enabled snmpd
ss -lunp 'sport = :161'
```

**캡처 내용** · SNMP 데몬·기동 설정, UDP 161 및 비표준 포트 확인.

#### U-59 안전한 SNMP 버전 사용

중요도 상 · 2026판 PDF 143쪽

**판단 기준** · SNMP 사용 시 v3 이상 사용. v1/v2c 접근 허용 여부 확인.

**명령어**

```bash
ss -lunp 'sport = :161'
awk '$1 
 /^(rocommunity6?|rwcommunity6?|com2sec6?|rouser|rwuser|createUser|group|access)$/ {print FILENAME,FNR,$1}' /etc/snmp/snmpd.conf
```

**캡처 내용** · v3 사용자와 보안 수준, v1/v2c 지시자 활성 여부 및 관리 시스템 버전 설정. 비밀값 제외.

#### U-60 SNMP Community String 복잡성 설정

중요도 중 · 2026판 PDF 145쪽 · 2021판 관련 U-67

**판단 기준** · 기본 public/private가 아니며 영문·숫자 조합 10자 이상 또는 영문·숫자·특수문자 조합 8자 이상. v3은 별도 인증 비밀번호의 정책 근거 확인.

**명령어**

```bash
awk '$1 
 /^(rocommunity6?|rwcommunity6?|com2sec6?)$/ {v=($1 
 /^com2sec/ ? $4 : $2); print FNR,$1,"default=" (v=="public"||v=="private"),"length=" length(v),"letter=" (v
/[A-Za-z]/),"digit=" (v
/[0-9]/),"special=" (v
/[^A-Za-z0-9]/)}' /etc/snmp/snmpd.conf
```

**캡처 내용** · 기본값 여부·길이·문자 유형만. 인용·include·생성 설정은 승인된 담당자가 실제 값 기준 확인.

#### U-61 SNMP Access Control 설정

중요도 상 · 2026판 PDF 148쪽

**판단 기준** · SNMP 접근을 승인 관리 호스트 및 필요한 권한으로 제한.

**명령어**

```bash
firewall-cmd --zone="$zone" --list-all
nft list ruleset
ss -lunp 'sport = :161'
awk '$1 
 /^(rocommunity6?|rwcommunity6?|com2sec6?)$/ {print FNR,$1,"source=" $3} $1 
 /^(rouser|rwuser|view|access)$/ {print FNR,$1}' /etc/snmp/snmpd.conf
```

**캡처 내용** · 허용 출발지·SNMP 포트·읽기/쓰기·뷰 제한. 인증값은 가림 처리.

#### U-62 로그인 시 경고 메시지 설정

중요도 하 · 2026판 PDF 150쪽 · 2021판 관련 U-68

**판단 기준** · 서버 및 사용 중인 해당 서비스에 로그인 경고 문구 설정.

**명령어**

```bash
sshd -T | grep '^banner '
cat /etc/issue
stat -Lc '%a %U:%G %n' /etc/issue.net /etc/motd
grep -nE '^(ftpd_banner|banner_file)=' /etc/vsftpd/vsftpd.conf
postconf smtpd_banner
grep -nEi 'SmtpGreetingMessage' /etc/mail/sendmail.{mc,cf}
named-checkconf -px | grep -E '^[[:space:]]*version[[:space:]]'
```

**캡처 내용** · SSH banner 참조 파일과 실제 문구, 로컬 issue·motd 및 Telnet 사용 시 실제 배너, FTP와 SMTP 인사말. BIND는 가이드의 version 설정 사례에 따라 확인.

#### U-63 sudo 명령어 접근 관리

중요도 중 · 2026판 PDF 159쪽

**판단 기준** · /etc/sudoers root 소유. 가이드 양호 문구는 0640, 취약 문구는 0640 초과 또는 root 외 소유. 0440 등은 실제 값과 진단팀 해석을 기록.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/sudoers /etc/sudoers.d
find /etc/sudoers.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
visudo -c
sudo -l -U "$acct"
```

**캡처 내용** · 본 파일과 적용 drop-in의 소유권·권한·문법, 필요한 경우 대상 계정 sudo 정책.

### 2026판 패치 관리

#### U-64 주기적 보안 패치 및 벤더 권고사항 적용

중요도 상 · 2026판 PDF 160쪽 · 2021판 관련 U-42

**판단 기준** · 보안 패치 정책 수립, 정기 적용 및 벤더 권고 확인 기록 보유.

**명령어**

```bash
cat /etc/rocky-release
uname -r
dnf repolist --enabled
dnf updateinfo list --updates --security
dnf history list
rpm -q "$pkg"
bash /usr/local/src/apache-tomcat-11.0.29/bin/version.sh
systemctl show "$unit" -p ExecStart -p MainPID
```

**캡처 내용** · 정책과 승인·적용 이력, OS와 실행 커널, 저장소·업데이트, 직접 설치 Tomcat 실제 사용 경로·버전. 저장소 조회 오류는 별도 기록.

### 2026판 로그 관리

#### U-65 NTP 및 시각 동기화 설정

중요도 중 · 2026판 PDF 164쪽

**판단 기준** · 승인된 NTP 기준에 따라 실제 시각 동기화.

**명령어**

```bash
systemctl is-active chronyd
chronyc tracking
chronyc sources -v
grep -nE '^[[:space:]]*(server|pool|peer|sourcedir|confdir)[[:space:]]' /etc/chrony.conf
```

**캡처 내용** · 선택 소스(^* 등), Leap status, 승인 서버, 참조 설정. 서비스 상태와 실제 동기화 모두 확인.

#### U-66 정책에 따른 시스템 로깅 설정

중요도 중 · 2026판 PDF 166쪽 · 2021판 관련 U-72

**판단 기준** · 보안 정책에 따라 로그 수집·기록. 정책이 요구하는 보관·전송도 실제 이행 확인.

**명령어**

```bash
systemctl is-active rsyslog
rsyslogd -N1
journalctl -u rsyslog -n 20 --no-pager
stat /var/log/{messages,secure,cron}
grep -nHE 'omfwd|target=|@@?|imjournal|imuxsock|/var/log/' /etc/rsyslog.conf /etc/rsyslog.d/*.conf
ls -lh /var/log/{messages,secure,cron}*
grep -nHE '^[[:space:]]*(rotate|daily|weekly|monthly|include|/var/log/)' /etc/logrotate.conf /etc/logrotate.d/*
```

**캡처 내용** · 정책과 로깅 규칙, 대상 로그의 최근 기록, 순환 보관 또는 원격 수신 증적. rsyslog 서비스 메시지만으로 수집 성공 판정 불가.

#### U-67 로그 디렉터리 소유자 및 권한 설정

중요도 중 · 2026판 PDF 171쪽

**판단 기준** · 로그 디렉터리 내 점검 대상 로그 파일 root 소유 및 0644 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /var/log
find /var/log -type f -printf '%m %u:%g %p\n'
getfacl -p "$target"
```

**캡처 내용** · 실제 OS·응용 로그의 소유권·권한·ACL. 서비스별 소유자 예외는 정책 근거와 함께 기록.

## 2021판 점검 항목

### 2021판 계정 관리

#### U-01 root 계정 원격 접속 제한

중요도 상 · 2021판 PDF 13쪽 · 2026판 관련 U-01

**판단 기준** · 원격 터미널 미사용 또는 root 직접 접속 차단. SSH는 적용 조건별 permitrootlogin no 확인. prohibit-password는 키 기반 직접 접속을 허용한다.

**명령어**

```bash
systemctl is-active sshd
ss -lntp
sshd -T -C user=root,host=CLIENT_HOST,addr=ADMIN_IP | grep '^permitrootlogin '
```

**캡처 내용** · 수신 프로세스·포트, 접속 조건과 적용값, Match/Include가 있다면 설정 파일·행 번호.

#### U-02 패스워드 복잡성 설정

중요도 상 · 2021판 PDF 17쪽 · 2026판 관련 U-02

**판단 기준** · 영문·숫자·특수문자 최소 입력을 요구하는 8자 이상 비밀번호. 2021판 취약 문구의 반복 오기는 양호 기준과 조치 사례에 따라 해석.

**명령어**

```bash
authselect current
grep -nHE '^[[:space:]]*(minlen|minclass|[duloc]credit|enforce_for_root|remember)([[:space:]]|=|$)' /etc/security/pwquality.conf{,.d/*.conf} /etc/security/pwhistory.conf
grep -nHE 'pam_(pwquality|pwhistory|unix)\.so' /etc/pam.d/{system-auth,password-auth,passwd}
grep -E '^PASS_(MAX|MIN|WARN)_DAYS' /etc/login.defs
chage -l "$acct"
```

**캡처 내용** · 복잡도 PAM 호출, 유효 길이·문자 유형 조건. 사용기간은 U-47·U-48 참조.

#### U-03 계정 잠금 임계값 설정

중요도 상 · 2021판 PDF 21쪽 · 2026판 관련 U-03

**판단 기준** · 유효 잠금 임계값이 1~10회. 미설정 또는 비활성 상태, 10회 초과는 취약.

**명령어**

```bash
authselect current
grep -nH 'pam_faillock\.so' /etc/pam.d/{system-auth,password-auth}
grep -nEv '^[[:space:]]*(#|$)' /etc/security/faillock.conf
faillock --user "$acct"
```

**캡처 내용** · PAM 호출 순서·옵션, deny·unlock_time 및 적용 대상. faillock.conf 미기재 시 PAM 인자와 패키지 기본값을 확인. faillock 사용자 출력은 실패 기록.

#### U-04 패스워드 파일 보호

중요도 상 · 2021판 PDF 24쪽 · 2026판 관련 U-04

**판단 기준** · 섀도 비밀번호 사용 또는 비밀번호 암호화 저장.

**명령어**

```bash
awk -F: '{print $1, ($2=="x" ? "shadow" : ($2=="" ? "empty" : "other"))}' /etc/passwd
passwd -S "$acct"
stat -Lc '%a %U:%G %n' /etc/{passwd,shadow}
```

**캡처 내용** · 계정별 섀도 참조 상태와 대상 계정 상태. 해시 원문 제외.

#### U-44 root 이외의 UID가 ‘0’금지

중요도 중 · 2021판 PDF 98쪽 · 2026판 관련 U-05

**판단 기준** · root 외 UID 0 계정 없음.

**명령어**

```bash
getent passwd | awk -F: '$3==0 {print $1,$3,$7}'
```

**캡처 내용** · UID 0 전체와 계정명. 외부 계정 저장소가 있다면 해당 관리 목록 포함.

#### U-45 root 계정 su 제한

중요도 하 · 2021판 PDF 100쪽 · 2026판 관련 U-06

**판단 기준** · su 실행을 지정 그룹으로 제한. root만 사용하는 서버는 가이드 예외 적용 가능.

**명령어**

```bash
grep -nH 'pam_wheel\.so' /etc/pam.d/su*
getent group wheel
id "$acct"
stat -Lc '%a %U:%G %n' "$(command -v su)"
```

**캡처 내용** · 유효 PAM 행, group= 지정 그룹, 소속 사용자, 실행 파일 권한.

#### U-46 패스워드 최소 길이 설정

중요도 중 · 2021판 PDF 103쪽 · 2026판 관련 U-02

**판단 기준** · 비밀번호 최소 8자 이상.

**명령어**

```bash
authselect current
grep -nHE '^[[:space:]]*(minlen|minclass|[duloc]credit|enforce_for_root|remember)([[:space:]]|=|$)' /etc/security/pwquality.conf{,.d/*.conf} /etc/security/pwhistory.conf
grep -nHE 'pam_(pwquality|pwhistory|unix)\.so' /etc/pam.d/{system-auth,password-auth,passwd}
grep -E '^PASS_(MAX|MIN|WARN)_DAYS' /etc/login.defs
chage -l "$acct"
```

**캡처 내용** · 유효 최소 길이와 PAM 직접 옵션. 길이 계산에 영향을 주는 credit 포함.

#### U-47 패스워드 최대 사용기간 설정

중요도 중 · 2021판 PDF 106쪽 · 2026판 관련 U-02

**판단 기준** · 비밀번호 최대 사용기간 90일 이하.

**명령어**

```bash
grep -E '^PASS_MAX_DAYS' /etc/login.defs
chage -l "$acct"
```

**캡처 내용** · 신규 계정 기본값 및 기존 평가 대상 계정 최대 사용기간.

#### U-48 패스워드 최소 사용기간 설정

중요도 중 · 2021판 PDF 108쪽 · 2026판 관련 U-02

**판단 기준** · 비밀번호 최소 사용기간 1일 이상.

**명령어**

```bash
grep -E '^PASS_MIN_DAYS' /etc/login.defs
chage -l "$acct"
```

**캡처 내용** · 신규 계정 기본값 및 기존 평가 대상 계정 최소 사용기간.

#### U-49 불필요한 계정 제거

중요도 하 · 2021판 PDF 110쪽 · 2026판 관련 U-07

**판단 기준** · 불필요한 계정 없음.

**명령어**

```bash
getent passwd | cut -d: -f1,3,6,7
passwd -S "$acct"
lastlog -u "$acct"
last -F "$acct" | head
```

**캡처 내용** · 계정 용도, 상태, 로그인 이력, 담당자 확인. 로그인 이력만으로 서비스 계정을 판정하지 않는다.

#### U-50 관리자 그룹에 최소한의 계정 포함

중요도 하 · 2021판 PDF 112쪽 · 2026판 관련 U-08

**판단 기준** · 관리자 그룹에 업무상 필요한 계정만 포함.

**명령어**

```bash
getent group root wheel
getent passwd | awk -F: '$4==0 {print $1,$4}'
sudo -l -U "$acct"
```

**캡처 내용** · 관리자 그룹과 기본·보조 그룹 소속, 계정별 sudo 권한 및 승인 근거.

#### U-51 계정이 존재하지 않는 GID 금지

중요도 하 · 2021판 PDF 114쪽 · 2026판 관련 U-09

**판단 기준** · 운영에 필요 없는 그룹이 없어야 한다. 멤버가 비어 있어도 파일 또는 서비스가 사용할 수 있다.

**명령어**

```bash
getent group
getent passwd | cut -d: -f1,4
find "$scope" -xdev -gid "$gid" -print
```

**캡처 내용** · 그룹·기본 GID·보조 멤버, 파일 사용 여부와 담당자 확인.

#### U-52 동일한 UID 금지

중요도 중 · 2021판 PDF 116쪽 · 2026판 관련 U-10

**판단 기준** · 서로 다른 사용자에 같은 UID가 할당되지 않아야 한다.

**명령어**

```bash
getent passwd | awk -F: '{print $3,$1}' | sort -n
getent passwd | awk -F: '{n[$3]++; a[$3]=a[$3]" "$1} END {for (u in n) if(n[u]>1) print u,a[u]}'
```

**캡처 내용** · 전체 UID 대응표와 중복 행. 외부 계정 저장소가 열거를 제한하면 관리자 목록으로 보완.

#### U-53 사용자 shell 점검

중요도 하 · 2021판 PDF 117쪽 · 2026판 관련 U-11

**판단 기준** · 로그인이 불필요한 계정에 false 또는 nologin 셸 적용.

**명령어**

```bash
getent passwd | cut -d: -f1,3,6,7
getent passwd sync shutdown halt
```

**캡처 내용** · 서비스 계정 셸과 전용 명령 계정의 운영 근거.

#### U-54 Session Timeout 설정

중요도 하 · 2021판 PDF 119쪽 · 2026판 관련 U-12

**판단 기준** · 세션 유휴 종료 600초 이하.

**명령어**

```bash
grep -nH 'TMOUT' /etc/profile /etc/bashrc /etc/profile.d/*.sh
declare -p TMOUT
```

**캡처 내용** · 시스템 설정과 대상 계정의 실제 Bash 로그인 셸에서 확인한 초 단위 값 및 읽기 전용 여부.

### 2021판 파일 및 디렉터리 관리

#### U-05 root 홈, 패스 디렉터리 권한 및 패스 설정

중요도 상 · 2021판 PDF 26쪽 · 2026판 관련 U-14

**판단 기준** · root PATH 앞·중간에 현재 디렉터리 항목이 없어야 한다. 빈 항목도 현재 디렉터리를 의미하므로 확인한다.

**명령어**

```bash
sudo -i -u root -- printenv PATH
grep -nH 'PATH' /etc/profile /etc/bashrc /etc/profile.d/*.sh /root/.bash_profile /root/.bashrc
namei -l "$scope"
```

**캡처 내용** · 유효 PATH와 설정 근거, root 홈 및 신뢰하는 PATH 경로의 쓰기 권한.

#### U-06 파일 및 디렉터리 소유자 설정

중요도 상 · 2021판 PDF 28쪽 · 2026판 관련 U-15

**판단 기준** · 존재하지 않는 UID 또는 GID 소유 파일·디렉터리 없음.

**명령어**

```bash
findmnt -rn -o TARGET,FSTYPE
find "$scope" -xdev \( -nouser -o -nogroup \) -printf '%m %U:%G %p\n'
```

**캡처 내용** · 점검한 파일시스템과 발견 경로·숫자 UID/GID. 별도 영구 마운트마다 반복.

#### U-07 /etc/passwd 파일 소유자 및 권한 설정

중요도 상 · 2021판 PDF 29쪽 · 2026판 관련 U-16

**판단 기준** · /etc/passwd root 소유, 0644 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/passwd
```

**캡처 내용** · 권한·소유자·경로.

#### U-08 /etc/shadow 파일 소유자 및 권한 설정

중요도 상 · 2021판 PDF 30쪽 · 2026판 관련 U-18

**판단 기준** · /etc/shadow root 소유, 0400 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/shadow
```

**캡처 내용** · 권한·소유자·경로. 데이터 내용 제외.

#### U-09 /etc/hosts 파일 소유자 및 권한 설정

중요도 상 · 2021판 PDF 32쪽 · 2026판 관련 U-19

**판단 기준** · /etc/hosts root 소유, 0600 이하. 0600 경계는 양호 문구와 조치 사례에 따라 포함.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/hosts
```

**캡처 내용** · root 소유 및 0600 경계 확인.

#### U-10 /etc/(x)inetd.conf 파일 소유자 및 권한 설정

중요도 상 · 2021판 PDF 33쪽 · 2026판 관련 U-20

**판단 기준** · /etc/inetd.conf root 소유, 권한 0600. Linux xinetd 사용 시 가이드의 해당 예시도 대조.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/inetd.conf /etc/xinetd.conf
find /etc/xinetd.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
systemctl list-sockets --all
```

**캡처 내용** · 활성 구성 방식과 권한.

#### U-11 /etc/syslog.conf 파일 소유자 및 권한 설정

중요도 상 · 2021판 PDF 35쪽 · 2026판 관련 U-21

**판단 기준** · (r)syslog 설정 파일 root·bin·sys 중 하나 소유, 0640 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/rsyslog.conf
find /etc/rsyslog.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
```

**캡처 내용** · 주 설정 및 실제 include 파일의 권한과 소유자.

#### U-12 /etc/services 파일 소유자 및 권한 설정

중요도 상 · 2021판 PDF 36쪽 · 2026판 관련 U-22

**판단 기준** · /etc/services root·bin·sys 중 하나 소유, 0644 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/services
```

**캡처 내용** · 권한·소유자·경로.

#### U-13 SUID, SGID, Sticky bit 설정 파일 점검

중요도 상 · 2021판 PDF 37쪽 · 2026판 관련 U-23

**판단 기준** · 주요 실행 파일에 불필요한 SUID·SGID 없음. Sticky bit는 경로별 운영 목적 확인.

**명령어**

```bash
find "$scope" -xdev -type f -perm /6000 -printf '%m %u:%g %p\n'
find "$scope" -xdev -type d -perm -1000 -printf '%m %u:%g %p\n'
rpm -qf "$target"
```

**캡처 내용** · 특수 권한·경로·패키지 및 필요성. /usr·업무 설치 경로·별도 마운트 점검 범위 명시.

#### U-14 사용자, 시스템 시작파일 및 환경파일 소유자 및 권한 설정

중요도 상 · 2021판 PDF 39쪽 · 2026판 관련 U-17, U-24

**판단 기준** · 환경 파일 root/해당 계정 소유 및 그 외 쓰기 금지. 시스템 시작·환경 파일도 실제 적용 경로 확인.

**명령어**

```bash
find "$home_dir" -maxdepth 1 -type f \( -name '.profile' -o -name '.bash*' -o -name '.cshrc' -o -name '.login' -o -name '.kshrc' \) -printf '%m %u:%g %p\n'
stat -Lc '%a %U:%G %n' /etc/profile /etc/bashrc /etc/profile.d/*.sh
getfacl -p "$target"
```

**캡처 내용** · 홈 환경 파일과 시스템 공통 설정. 시작 스크립트는 2026 U-17의 명령 보완.

#### U-15 world writable 파일 점검

중요도 상 · 2021판 PDF 40쪽 · 2026판 관련 U-25

**판단 기준** · 시스템 중요 파일의 world-writable이 없거나, 발견 시 이유를 확인하고 관리.

**명령어**

```bash
find "$scope" -xdev -type f -perm -0002 -printf '%m %u:%g %p\n'
getfacl -p "$target"
```

**캡처 내용** · 발견 경로·권한·업무상 필요 근거 및 점검 범위.

#### U-16 /dev에 존재하지 않는 device 파일 점검

중요도 상 · 2021판 PDF 41쪽 · 2026판 관련 U-26

**판단 기준** · /dev를 점검하여 실제 장치와 대응하지 않는 불필요한 장치 파일을 방치하지 않는다.

**명령어**

```bash
find /dev -type f -print
find /dev \( -type b -o -type c \) -exec stat -c '%F %t:%T %n' {} +
udevadm info --query=path --name="$target"
```

**캡처 내용** · 의심 경로·종류·장치 번호와 장치 또는 컨테이너 구성상 용도. 가상·의사 장치는 별도 확인.

#### U-17 $HOME/.rhosts, hosts.equiv 사용 금지

중요도 상 · 2021판 PDF 42쪽 · 2026판 관련 U-27

**판단 기준** · rlogin/rsh/rexec 미사용 또는 신뢰 파일 root/해당 계정 소유, 0600 이하, + 설정 없음.

**명령어**

```bash
ss -lntup
stat -Lc '%a %U:%G %n' /etc/hosts.equiv "$home_dir/.rhosts"
grep -nH '^[[:space:]]*+' /etc/hosts.equiv "$home_dir/.rhosts"
```

**캡처 내용** · 서비스 활성과 신뢰 파일 유무·권한·와일드카드 항목.

#### U-18 접속 IP 및 포트 제한

중요도 상 · 2021판 PDF 44쪽 · 2026판 관련 U-28

**판단 기준** · 허용 호스트의 출발지 IP와 서비스 포트가 제한되어야 한다.

**명령어**

```bash
firewall-cmd --get-active-zones
firewall-cmd --zone="$zone" --list-all
firewall-cmd --permanent --zone="$zone" --list-all
nft list ruleset
ss -lntup
```

**캡처 내용** · 활성 존·인터페이스·출발지·포트·rich rule 및 영구값. 외부 방화벽/AWS 보안 그룹 사용 시 실제 연결과 인바운드 규칙.

#### U-55 hosts.lpd 파일 소유자 및 권한 설정

중요도 하 · 2021판 PDF 121쪽 · 2026판 관련 U-29

**판단 기준** · hosts.lpd 없음 또는 불가피하게 사용 시 root 소유, 권한 0600.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/hosts.lpd
```

**캡처 내용** · 파일 부재 또는 권한·소유자 및 파일 용도.

#### U-56 UMASK 설정 관리

중요도 중 · 2021판 PDF 122쪽 · 2026판 관련 U-30

**판단 기준** · umask 022 이상에 해당하는 보호 수준. 그룹·기타 쓰기 마스크 모두 확인.

**명령어**

```bash
grep -nH 'umask' /etc/profile /etc/bashrc /etc/profile.d/*.sh
umask
umask -S
```

**캡처 내용** · 대상 사용자의 실제 로그인 셸에서 확인한 숫자·기호 모드 및 설정 위치.

#### U-57 홈디렉토리 소유자 및 권한 설정

중요도 중 · 2021판 PDF 124쪽 · 2026판 관련 U-31

**판단 기준** · 홈 소유자가 해당 계정이며 타 사용자 쓰기 권한 없음.

**명령어**

```bash
getent passwd "$acct"
stat -Lc '%a %U:%G %n' "$home_dir"
namei -l "$home_dir"
getfacl -p "$home_dir"
```

**캡처 내용** · 등록된 홈·소유자·쓰기 권한 및 ACL.

#### U-58 홈디렉토리로 지정한 디렉토리의 존재 관리

중요도 중 · 2021판 PDF 125쪽 · 2026판 관련 U-32

**판단 기준** · 계정에 등록된 홈 디렉터리가 존재해야 한다.

**명령어**

```bash
getent passwd | cut -d: -f1,6,7
getent passwd | while IFS=: read -r name pass uid gid gecos dir shell; do [ -d "$dir" ] || printf '%s\t%s\t%s\n' "$name" "$dir" "$shell"; done
```

**캡처 내용** · 미존재 경로와 해당 계정. nologin 서비스 계정의 의도적인 경로는 운영 근거 기록.

#### U-59 숨겨진 파일 및 디렉토리 검색 및 제거

중요도 하 · 2021판 PDF 126쪽 · 2026판 관련 U-33

**판단 기준** · 불필요·의심 숨김 파일/디렉터리를 제거하고 방치하지 않는다.

**명령어**

```bash
find "$scope" -xdev -mindepth 1 -name '.*' -printf '%m %u:%g %p\n'
stat -Lc '%a %U:%G %y %n' "$target"
```

**캡처 내용** · 전체 점검 범위와 의심 파일의 정보·업무상 용도. 기본 환경 파일도 목록에는 포함.

### 2021판 서비스 관리

#### U-19 finger 서비스 비활성화

중요도 상 · 2021판 PDF 47쪽 · 2026판 관련 U-34

**판단 기준** · Finger 비활성화.

**명령어**

```bash
systemctl list-unit-files | grep -i finger
systemctl list-sockets --all | grep -i finger
ss -lntp 'sport = :79'
```

**캡처 내용** · finger 유닛·소켓·TCP 79, inetd/xinetd 사용 시 서비스 정의 포함.

#### U-20 Anonymous FTP 비활성화

중요도 상 · 2021판 PDF 49쪽 · 2026판 관련 U-35

**판단 기준** · Anonymous FTP 접속 차단.

**명령어**

```bash
grep -nE '^anonymous_enable=' /etc/vsftpd/vsftpd.conf
ss -lntp 'sport = :21'
```

**캡처 내용** · 실제 FTP 데몬 및 anonymous_enable. 미사용 시 유닛·수신 증적.

#### U-21 r 계열 서비스 비활성화

중요도 상 · 2021판 PDF 51쪽 · 2026판 관련 U-36

**판단 기준** · 불필요한 r 계열 서비스 비활성화.

**명령어**

```bash
systemctl list-unit-files | grep -Ei 'rlogin|rsh|rexec|xinetd'
ss -lntp '( sport = :512 or sport = :513 or sport = :514 )'
```

**캡처 내용** · 유닛/소켓 및 포트. inetd/xinetd 활성 시 login·shell·exec 설정.

#### U-22 cron 파일 소유자 및 권한설정

중요도 상 · 2021판 PDF 54쪽 · 2026판 관련 U-37

**판단 기준** · 일반 사용자 crontab 실행 제한, cron 관련 파일 0640 이하.

**명령어**

```bash
systemctl is-active crond
stat -Lc '%a %U:%G %n' /usr/bin/crontab /etc/{crontab,cron.allow,cron.deny}
find /etc/cron.d -maxdepth 1 -type f -printf '%m %u:%g %p\n'
```

**캡처 내용** · crontab 실행 조건과 cron 파일 소유자·권한.

#### U-23 Dos 공격에 취약한 서비스 비활성화

중요도 상 · 2021판 PDF 56쪽 · 2026판 관련 U-38

**판단 기준** · DoS에 취약한 불필요 서비스 비활성화.

**명령어**

```bash
systemctl list-sockets --all
grep -RniE 'echo|discard|daytime|chargen' /etc/xinetd.d /etc/inetd.conf
ss -lntup '( sport = :7 or sport = :9 or sport = :13 or sport = :19 )'
ss -lntup '( sport = :53 or sport = :123 or sport = :161 )'
```

**캡처 내용** · TCP/UDP 7·9·13·19 수신과 서비스 정의 및 disable 값. 가이드에서 함께 언급된 DNS·NTP·SNMP는 불필요한 노출 여부와 운영 근거를 확인.

#### U-24 NFS 서비스 비활성화

중요도 상 · 2021판 PDF 60쪽 · 2026판 관련 U-39

**판단 기준** · 불필요한 NFS 서버 관련 데몬 비활성화.

**명령어**

```bash
systemctl is-active nfs-server rpcbind rpcbind.socket
systemctl is-enabled nfs-server
ss -lntup '( sport = :111 or sport = :2049 )'
exportfs -v
```

**캡처 내용** · NFS 서버·소켓, 수신 및 export. RPC가 다른 업무에 필요하면 용도 기록.

#### U-25 NFS 접근 통제

중요도 상 · 2021판 PDF 62쪽 · 2026판 관련 U-40

**판단 기준** · 불필요한 NFS 미사용 또는 사용 시 전체 대상 공유 제한.

**명령어**

```bash
exportfs -v
systemctl is-active nfs-server
```

**캡처 내용** · export 경로별 대상과 와일드카드, 미사용 증적.

#### U-26 automountd 제거

중요도 상 · 2021판 PDF 64쪽 · 2026판 관련 U-41

**판단 기준** · automountd/autofs 비활성화.

**명령어**

```bash
systemctl is-active autofs
systemctl list-units --type=automount --all
findmnt -t autofs,nfs,nfs4
```

**캡처 내용** · autofs 데몬과 실제 자동 마운트, systemd automount 사용 여부.

#### U-27 RPC 서비스 확인

중요도 상 · 2021판 PDF 66쪽 · 2026판 관련 U-42

**판단 기준** · 불필요한 RPC 서비스 비활성화.

**명령어**

```bash
systemctl status rpcbind.service rpcbind.socket --no-pager
rpcinfo -p localhost
ss -lntup 'sport = :111'
```

**캡처 내용** · 등록 RPC 프로그램·포트와 사용 근거. 조회 실패 시 로컬 서비스·소켓 상태 함께 기록.

#### U-28 NIS, NIS+ 점검

중요도 상 · 2021판 PDF 68쪽 · 2026판 관련 U-43

**판단 기준** · NIS 비활성화 또는 불가피한 경우 NIS+ 사용.

**명령어**

```bash
systemctl list-unit-files | grep -Ei 'ypbind|ypserv|yppass|nis'
grep -nE '^(passwd|group|shadow):' /etc/nsswitch.conf
rpcinfo -p localhost
```

**캡처 내용** · NIS 계열 서비스, NSS 연동 및 RPC 등록.

#### U-29 tftp, talk 서비스 비활성화

중요도 상 · 2021판 PDF 71쪽 · 2026판 관련 U-44

**판단 기준** · tftp·talk·ntalk 비활성화.

**명령어**

```bash
systemctl list-unit-files | grep -Ei 'tftp|ntalk|talk'
systemctl list-sockets --all
ss -lunp '( sport = :69 or sport = :517 or sport = :518 )'
```

**캡처 내용** · UDP 69·517·518, 소켓 활성 및 inetd/xinetd 설정.

#### U-30 Sendmail 버전 점검

중요도 상 · 2021판 PDF 74쪽 · 2026판 관련 U-45

**판단 기준** · 사용하는 Sendmail이 최신 지원 보안 버전이어야 한다.

**명령어**

```bash
rpm -q sendmail
ss -lntp 'sport = :25'
dnf updateinfo list --updates --security
```

**캡처 내용** · Sendmail 실제 사용 여부, 설치 릴리스와 벤더 공지.

#### U-31 스팸 메일 릴레이 제한

중요도 상 · 2021판 PDF 75쪽 · 2026판 관련 U-47

**판단 기준** · 메일 릴레이를 승인된 네트워크/인증 사용자로 제한.

**명령어**

```bash
postconf mynetworks relay_domains smtpd_relay_restrictions smtpd_recipient_restrictions
postconf -P
grep -nEi 'promiscuous_relay|relay' /etc/mail/access /etc/mail/sendmail.mc
```

**캡처 내용** · 관련 매개변수, 서비스별 재정의, 승인 출발지/도메인 및 거부 규칙. 출력은 관련 행만 발췌.

#### U-32 일반사용자의 Sendmail 실행 방지

중요도 상 · 2021판 PDF 77쪽 · 2026판 관련 U-46

**판단 기준** · SMTP 미사용 또는 일반 사용자의 Sendmail 큐 실행 제한.

**명령어**

```bash
grep -nEi 'PrivacyOptions|restrictqrun' /etc/mail/sendmail.{mc,cf}
ss -lntp 'sport = :25'
```

**캡처 내용** · SMTP 수신 여부와 Sendmail 활성 restrictqrun.

#### U-33 DNS 보안 버전 패치

중요도 상 · 2021판 PDF 78쪽 · 2026판 관련 U-49

**판단 기준** · DNS 서비스 보안 패치를 주기적으로 관리.

**명령어**

```bash
ss -lntup 'sport = :53'
rpm -q bind bind-libs
named -v
dnf updateinfo list --updates --security
```

**캡처 내용** · 실제 DNS 데몬·버전·패키지 릴리스, 벤더 공지와 최근 패치 기록.

#### U-34 DNS Zone Transfer 설정

중요도 상 · 2021판 PDF 80쪽 · 2026판 관련 U-50

**판단 기준** · Zone Transfer는 미허용 또는 승인된 대상에만 허용.

**명령어**

```bash
named-checkconf -px | less
```

**캡처 내용** · BIND zone/view/options별 allow-transfer와 참조 ACL. 실행 중인 named의 설정 경로·chroot 반영.

#### U-35 웹서비스 디렉토리 리스팅 제거

중요도 상 · 2021판 PDF 82쪽

**판단 기준** · 웹 디렉터리 목록 노출 기능 비활성화.

**명령어**

```bash
httpd -t -D DUMP_INCLUDES
grep -RnE 'Options|AllowOverride' /etc/httpd/conf /etc/httpd/conf.d
nginx -T 2>&1 | grep -nE 'autoindex|configuration file'
```

**캡처 내용** · 실제 가상호스트와 경로별 Apache Indexes 또는 Nginx autoindex 최종 적용값. 적용되는 .htaccess도 확인.

#### U-36 웹서비스 웹 프로세스 권한 제한

중요도 상 · 2021판 PDF 84쪽

**판단 기준** · Apache 웹 요청 처리 프로세스의 root 권한 제한 여부 점검. root 마스터와 실제 요청 처리 워커를 구분해 기록.

**명령어**

```bash
ps -C httpd -o user,group,pid,ppid,comm
ps -C nginx -o user,group,pid,ppid,comm
ps -C java -o user,group,pid,ppid,comm
systemctl show "$unit" -p MainPID -p User -p Group
```

**캡처 내용** · Apache/Nginx 마스터·워커 UID와 Tomcat JVM 계정. 가이드의 Apache 양호 문구와 실제 상위 프로세스 예외 적용 근거.

#### U-37 웹서비스 상위 디렉토리 접근 금지

중요도 상 · 2021판 PDF 85쪽

**판단 기준** · 상위 디렉터리 접근 제한 적용.

**명령어**

```bash
httpd -S
grep -RnEi 'Directory|AllowOverride|Require|Alias' /etc/httpd/conf /etc/httpd/conf.d
nginx -T 2>&1 | grep -nE 'location|root|alias|deny|internal'
```

**캡처 내용** · 가상호스트·경로 매핑과 보호 구간의 적용 접근 정책, 애플리케이션 자체 경로 검증 여부.

#### U-38 웹서비스 불필요한 파일 제거

중요도 상 · 2021판 PDF 87쪽

**판단 기준** · 기본 설치에서 생성된 불필요한 문서·샘플·관리 앱을 제거.

**명령어**

```bash
httpd -S
find "$scope" -maxdepth 2 -printf '%y %p\n'
ls -la /usr/local/src/apache-tomcat-11.0.29/webapps
```

**캡처 내용** · 실제 서비스 루트와 Tomcat 배포 목록, 예제·문서·관리 앱의 필요 여부.

#### U-39 웹서비스 링크 사용 금지

중요도 상 · 2021판 PDF 88쪽

**판단 기준** · 심볼릭 링크 및 Alias 사용 제한.

**명령어**

```bash
grep -RnEi 'FollowSymLinks|SymLinksIfOwnerMatch|Alias' /etc/httpd/conf /etc/httpd/conf.d
nginx -T 2>&1 | grep -nE 'disable_symlinks|alias|root'
find "$scope" -type l -printf '%p -> %l\n'
namei -l "$target"
```

**캡처 내용** · 실제 웹 경로의 링크 체인·최종 대상, alias 및 경로별 제한. shop-was 업로드 경로도 확인.

#### U-40 웹서비스 파일 업로드 및 다운로드 제한

중요도 상 · 2021판 PDF 90쪽

**판단 기준** · 업로드·다운로드 제한 적용.

**명령어**

```bash
grep -RnEi 'LimitRequestBody|LimitRequestFields' /etc/httpd/conf /etc/httpd/conf.d
nginx -T 2>&1 | grep -nE 'client_max_body_size|limit_rate'
grep -RniE 'maxPostSize|maxSwallowSize|maxFileSize|maxRequestSize|spring.servlet.multipart' "$scope"
```

**캡처 내용** · 웹서버·WAS·앱의 유효 제한값과 적용 경로. 프록시 본문 제한과 다운로드 권한·용량 정책을 각각 확인.

#### U-41 웹서비스 영역의 분리

중요도 상 · 2021판 PDF 92쪽

**판단 기준** · 웹 문서 루트를 별도 업무용 디렉터리로 지정.

**명령어**

```bash
httpd -S
grep -RnE 'DocumentRoot|Alias' /etc/httpd/conf /etc/httpd/conf.d
nginx -T 2>&1 | grep -nE 'server_name|root|alias'
namei -l "$target"
```

**캡처 내용** · 가상호스트별 실제 문서 루트·alias와 경로 분리. Tomcat은 별도 배포 설정과 함께 확인.

#### U-60 ssh 원격접속 허용

중요도 중 · 2021판 PDF 127쪽 · 2026판 관련 U-52

**판단 기준** · 원격 접속은 SSH 사용. 2021판은 SSH와 Telnet 동시 설치도 취약으로 설명.

**명령어**

```bash
rpm -q openssh-server telnet-server
systemctl list-unit-files | grep -Ei 'telnet|sshd'
ss -lntp
```

**캡처 내용** · 서버 패키지, 유닛/소켓, 실제 수신 프로토콜.

#### U-61 ftp 서비스 확인

중요도 하 · 2021판 PDF 128쪽 · 2026판 관련 U-54

**판단 기준** · FTP 서비스 비활성화.

**명령어**

```bash
rpm -q vsftpd proftpd
systemctl list-unit-files | grep -Ei 'vsftpd|proftpd|ftp'
ss -lntp
```

**캡처 내용** · 활성 서비스 및 포트. 소스 설치·비표준 포트도 확인.

#### U-62 ftp 계정 shell 제한

중요도 중 · 2021판 PDF 130쪽 · 2026판 관련 U-55

**판단 기준** · ftp 계정 셸에 /bin/false 부여가 2021판의 명시 기준.

**명령어**

```bash
getent passwd ftp
```

**캡처 내용** · FTP 계정 셸 원문. nologin 등 동등 통제는 적용 기준과 함께 기록.

#### U-63 Ftpusers 파일 소유자 및 권한 설정

중요도 하 · 2021판 PDF 131쪽 · 2026판 관련 U-56

**판단 기준** · ftpusers 파일 root 소유, 0640 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/vsftpd/ftpusers /etc/ftpusers
grep -nH 'pam_listfile' /etc/pam.d/vsftpd
```

**캡처 내용** · 실제로 참조하는 ftpusers 경로, 소유자, 권한.

#### U-64 Ftpusers 파일 설정

중요도 중 · 2021판 PDF 133쪽 · 2026판 관련 U-57

**판단 기준** · FTP root 접속 차단.

**명령어**

```bash
grep -nE '^(userlist_enable|userlist_deny|userlist_file|pam_service_name)=' /etc/vsftpd/vsftpd.conf
grep -nH -x root /etc/vsftpd/{ftpusers,user_list}
grep -nHE 'pam_listfile|ftpusers' /etc/pam.d/vsftpd
```

**캡처 내용** · root 포함 여부, 목록의 허용·거부 방향 및 실제 PAM 참조 경로.

#### U-65 at 파일 소유자 및 권한 설정

중요도 중 · 2021판 PDF 135쪽 · 2026판 관련 U-37

**판단 기준** · 일반 사용자 at 실행 제한, at 관련 파일 0640 이하.

**명령어**

```bash
systemctl is-active atd
stat -Lc '%a %U:%G %n' /usr/bin/at /etc/{at.allow,at.deny}
getfacl -p /usr/bin/at
```

**캡처 내용** · at 실행 파일과 정책 파일의 소유자·권한 및 사용자 허용 범위.

#### U-66 SNMP 서비스 구동 점검

중요도 중 · 2021판 PDF 137쪽 · 2026판 관련 U-58

**판단 기준** · SNMP 미사용.

**명령어**

```bash
systemctl is-active snmpd
systemctl is-enabled snmpd
ss -lunp 'sport = :161'
```

**캡처 내용** · SNMP 데몬·기동 설정, UDP 161 및 비표준 포트 확인.

#### U-67 SNMP 서비스 커뮤니티스트링의 복잡성 설정

중요도 중 · 2021판 PDF 139쪽 · 2026판 관련 U-60

**판단 기준** · SNMP Community가 public 또는 private가 아니어야 한다.

**명령어**

```bash
awk '$1 
 /^(rocommunity6?|rwcommunity6?|com2sec6?)$/ {v=($1 
 /^com2sec/ ? $4 : $2); print FNR,$1,"default=" (v=="public"||v=="private"),"length=" length(v),"letter=" (v
/[A-Za-z]/),"digit=" (v
/[0-9]/),"special=" (v
/[^A-Za-z0-9]/)}' /etc/snmp/snmpd.conf
```

**캡처 내용** · 기본값 여부 증적만 제출.

#### U-68 로그온 시 경고 메시지 제공

중요도 하 · 2021판 PDF 142쪽 · 2026판 관련 U-62

**판단 기준** · 서버 및 사용 중인 해당 서비스에 로그인 경고 문구 설정.

**명령어**

```bash
sshd -T | grep '^banner '
cat /etc/issue
stat -Lc '%a %U:%G %n' /etc/issue.net /etc/motd
grep -nE '^(ftpd_banner|banner_file)=' /etc/vsftpd/vsftpd.conf
postconf smtpd_banner
grep -nEi 'SmtpGreetingMessage' /etc/mail/sendmail.{mc,cf}
named-checkconf -px | grep -E '^[[:space:]]*version[[:space:]]'
```

**캡처 내용** · SSH banner 참조 파일과 실제 문구, 로컬 issue·motd 및 Telnet 사용 시 실제 배너, FTP와 SMTP 인사말. BIND는 가이드의 version 설정 사례에 따라 확인.

#### U-69 NFS 설정파일 접근 제한

중요도 중 · 2021판 PDF 145쪽 · 2026판 관련 U-40

**판단 기준** · NFS 접근 제어 파일 root 소유, 0644 이하.

**명령어**

```bash
stat -Lc '%a %U:%G %n' /etc/exports
find /etc/exports.d -maxdepth 1 -type f -name '*.exports' -printf '%m %u:%g %p\n'
```

**캡처 내용** · 실제 적용되는 NFS 설정 파일의 소유자·권한.

#### U-70 expn, vrfy 명령어 제한

중요도 중 · 2021판 PDF 146쪽 · 2026판 관련 U-48

**판단 기준** · SMTP EXPN·VRFY를 제한. Sendmail noexpn·novrfy, Postfix는 VRFY 차단과 구현상 EXPN 지원 여부 확인.

**명령어**

```bash
grep -nEi 'PrivacyOptions|noexpn|novrfy' /etc/mail/sendmail.{mc,cf}
postconf disable_vrfy_command
postconf -P | grep -i vrfy
```

**캡처 내용** · 실제 MTA 및 프로토콜 명령의 제한 설정. 서비스별 재정의가 있으면 포함.

#### U-71 Apache 웹 서비스 정보 숨김

중요도 중 · 2021판 PDF 148쪽

**판단 기준** · Apache ServerTokens Prod 및 ServerSignature Off 적용.

**명령어**

```bash
httpd -t -D DUMP_INCLUDES
grep -RnEi 'ServerTokens|ServerSignature' /etc/httpd/conf /etc/httpd/conf.d
curl -sSI "$url"
```

**캡처 내용** · 적용 설정과 승인된 서비스 주소의 실제 응답 헤더. Nginx 사용 시 server_tokens는 별도 참고 통제.

### 2021판 패치 관리

#### U-42 최신 보안패치 및 벤더 권고사항 적용

중요도 상 · 2021판 PDF 93쪽 · 2026판 관련 U-64

**판단 기준** · 보안 패치 정책 수립, 정기 적용 및 벤더 권고 확인 기록 보유.

**명령어**

```bash
cat /etc/rocky-release
uname -r
dnf repolist --enabled
dnf updateinfo list --updates --security
dnf history list
rpm -q "$pkg"
bash /usr/local/src/apache-tomcat-11.0.29/bin/version.sh
systemctl show "$unit" -p ExecStart -p MainPID
```

**캡처 내용** · 정책과 승인·적용 이력, OS와 실행 커널, 저장소·업데이트, 직접 설치 Tomcat 실제 사용 경로·버전. 저장소 조회 오류는 별도 기록.

### 2021판 로그 관리

#### U-43 로그의 정기적 검토 및 보고

중요도 상 · 2021판 PDF 97쪽

**판단 기준** · 접속·응용·시스템 로그를 정기 검토·분석하고 보고.

**명령어**

```bash
journalctl --since "$since" -p warning --no-pager
last -F | head
lastb -F | head
```

**캡처 내용** · 검토 주기·담당자·최근 분석 및 보고 기록. 명령은 보고서 근거로 사용한 로그 샘플.

#### U-72 정책에 따른 시스템 로깅 설정

중요도 하 · 2021판 PDF 150쪽 · 2026판 관련 U-66

**판단 기준** · 보안 정책에 따라 로그 수집·기록. 정책이 요구하는 보관·전송도 실제 이행 확인.

**명령어**

```bash
systemctl is-active rsyslog
rsyslogd -N1
journalctl -u rsyslog -n 20 --no-pager
stat /var/log/{messages,secure,cron}
grep -nHE 'omfwd|target=|@@?|imjournal|imuxsock|/var/log/' /etc/rsyslog.conf /etc/rsyslog.d/*.conf
ls -lh /var/log/{messages,secure,cron}*
grep -nHE '^[[:space:]]*(rotate|daily|weekly|monthly|include|/var/log/)' /etc/logrotate.conf /etc/logrotate.d/*
```

**캡처 내용** · 정책과 로깅 규칙, 대상 로그의 최근 기록, 순환 보관 또는 원격 수신 증적. rsyslog 서비스 메시지만으로 수집 성공 판정 불가.

## 출처

- 한국인터넷진흥원, 2026 주요정보통신기반시설 기술적 취약점 분석·평가 방법 상세가이드, UNIX 서버 항목표 및 본문. [첨부 2026판](https://chatgpt.com/library?file_id=libfile_135c5befa9748191a5077b6102fcc996&account_id=personal)
- 주요정보통신기반시설 기술적 취약점 분석·평가 방법 상세가이드, 2021판 UNIX 서버 항목표 및 본문. [첨부 2021판](https://chatgpt.com/library?file_id=libfile_fa24040088088191b74d1a2e43686aa4&account_id=personal)
- Rocky Linux 9 명령어와 증적 범위는 대화에 제공된 기존 점검표를 바탕으로 가이드 항목별로 보완했다. [Red Hat Enterprise Linux 9 인증 및 인가](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/configuring_authentication_and_authorization_in_rhel/configuring_authentication_and_authorization_in_rhel) · [Red Hat Enterprise Linux 9 시간 동기화](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/configuring-time-synchronization_configuring-basic-system-settings)
