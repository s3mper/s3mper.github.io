1. 세션, 쿠키, 토큰, refresh token
2. 자동로그인을 사용하는 경우 보안 방법, 편의성과 보안의 상충 -> 자동로그인
3. SSO, OAuth, OTP
4. post csrf w/o js -> possible?
- https://calif.io/java4shell
- https://www.heartbleed.com/
- shift left → secure sdlc
- 개인정보보호법, 정보통신망법
- isms-p, csap
- iso/iec 27001
- iso/iec 27701

보안 사고 사례 분석
오픈소스 라이브러리 취약점
- sqli → moveit transfer sqli, veracore sqli
- xss → zimbra 메일서버 xss 악용 사건, mastodon xss 악용 사건
- dom based xss → 서버 로그에 기록이 안 남음
- log4shell → log4j 취약점

- sdlc vs secure sdlc(software development life cycle)
	- ms-sdl(microsoft security development lifecycle)
	- 요구사항 분석 → 설계 → 구현 → 테스트
- threat modeling
	- 시스템 모델링 → 애플리케이션 분해 → 위협식별 → 위험도 평가 → 대응책 수립 → 검증
- stride 기법: spoofing, tampering, repudiation, information diclosure, denial of service, elevation of privilege
- sast, dast, iast 도구
- ci/cd 파이프라인 내 보안 테스트 통합 → 자동화된 보안 파이프라인 구축

- java 객체/역직렬화 메커니즘
	- java serialization: jvm(java virtual machine)의 힙 메모리에 상주하는 객체 데이터를 영속화(persistence)하거나 네트워크로 전송하기 위해 플랫폼 독립적인 바이트 스트림 형태로 변환하는 과정
	- java deserialization: 직렬화된 바이트 스트림을 입력 받아, 다시 jvm이 사용할 수 있는 살아있는 java 객체로 복원하는 역과정


- 리플랙션 api

<div class="obsidian-links" style="display: none;">

[\[Web\] 쿠키, 세션과 캐시의 역할과 차이](../_posts/DEVELOPMENT/WEB/2024-11-04-web-cookie-and-session-cache.md)

</div>
