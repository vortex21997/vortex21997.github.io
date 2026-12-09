---
title: "사이트 주소를 IP로 바꿀 때 내 컴퓨터는 어디부터 찾나: hosts 파일이 DNS보다 먼저다"
description: "example.com이 평소엔 104.20.23.154로 풀리는데 hosts 파일에 한 줄을 넣자 127.0.0.1로 바뀌었다. 이름을 IP로 바꾸는 조회 순서를 직접 확인한 기록."
date: 2026-12-09 13:00:00 +0900
categories: [컴퓨터 기초, 인터넷·보안]
tags: [hosts, dns, 도메인]
---

**내 컴퓨터는 DNS 서버에 묻기 전에 먼저 `hosts`라는 텍스트 파일을 본다.** 거기에 이름이 적혀 있으면 그 IP를 쓰고, 인터넷의 DNS는 묻지 않는다. 아래에서 줄 하나를 넣고 결과가 바뀌는 것을 확인했다.

> 용어: **DNS**는 `example.com` 같은 이름을 `104.20.23.154` 같은 숫자 주소(IP)로 바꿔 주는 인터넷의 전화번호부다. **hosts 파일**은 내 컴퓨터 안에 있는 작은 개인 전화번호부다.
{: .prompt-info }

## 같은 이름, 다른 IP

실행 환경: Linux 6.18, Python 3.13 (클라우드 샌드박스, root). Windows에서는 `C:\Windows\System32\drivers\etc\hosts`가 같은 역할이지만 이 글에서 돌려 본 것은 아니다.

이름을 IP로 바꾸는 코드(`socket.getaddrinfo`)로 먼저 조회한다.

```python
import socket
print(socket.getaddrinfo("example.com", None, socket.AF_INET)[0][4][0])
```

```text
104.20.23.154
```

그다음 `/etc/hosts` 끝에 한 줄을 붙이고 같은 코드를 다시 돌렸다.

```bash
echo "127.0.0.1 example.com" >> /etc/hosts
```

```text
127.0.0.1
```

`getent hosts example.com`도 `127.0.0.1       example.com`으로 같았다. `127.0.0.1`은 "나 자신"을 뜻하는 주소라, 내 컴퓨터에서 `127.0.0.1:8765`로 임시 웹 서버를 띄우고 `http://example.com:8765/`에 접속하자 연결이 나 자신에게 갔다.

```bash
curl -sS --noproxy '*' -o /dev/null -w '%{remote_ip} %{http_code}\n' http://example.com:8765/
```

```text
127.0.0.1 200
```

줄을 지우자 다시 `104.20.23.154`가 나왔다. 이 변화는 DNS 서버가 아니라 내 컴퓨터 안의 파일 한 줄 때문이다. 다른 사람의 컴퓨터에서 `example.com`은 그대로다.

## 순서는 어디에 적혀 있나

`/etc/nsswitch.conf`의 `hosts` 줄이 조회 순서를 정한다. 이 환경에서는 이렇다.

```text
hosts:          files dns
```

`files`는 hosts 파일, `dns`는 DNS 서버다. [nsswitch.conf 매뉴얼](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html)에 따르면 줄에 적힌 서비스는 "적힌 순서대로, 결과가 나올 때까지" 조회된다. 그래서 `files`가 앞이면 hosts 파일에 답이 있을 때 DNS까지 가지 않는다. hosts 파일의 형식은 [hosts 매뉴얼](https://man7.org/linux/man-pages/man5/hosts.5.html)대로 `IP주소 이름 [별칭...]` 한 줄이다. Windows와 macOS의 조회 순서는 확인하지 않았다.

## 그래서 생기는 일

- **개발자가 `내사이트.test` 같은 이름을 내 컴퓨터에서만 쓰는 방법**이 이것이다. hosts에 한 줄을 넣는다.
- **어느 사이트만 안 열리거나 엉뚱한 곳이 열리는데 다른 컴퓨터에서는 멀쩡하다면**, 옛날에 넣어 둔 hosts 줄이 남아 있는지 볼 만하다. 이름이 hosts에서 먼저 풀리면 DNS를 바꿔도 소용없다.
- 이 파일은 관리자 권한이 있어야 고칠 수 있다. 모르는 줄이 있으면 지우기 전에 무엇인지부터 확인한다.

이 확인에서 `/etc/hosts`는 원래대로 복원했다.
