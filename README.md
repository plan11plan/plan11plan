<div align="center">
<img src="https://capsule-render.vercel.app/api?type=shark&color=0:0a1420,60:1f6f9c,100:7dd3fc&height=220&section=header&text=Ryo&fontSize=90&fontColor=dff3ff&animation=fadeIn" />
</div>
<br/>

## 김진수 | Backend Developer

동료와 사용자가 겪는 불편을 찾아 고치는 일을 좋아합니다.

요즘은 "이걸 이렇게 일해볼 수 있지 않을까?"라는 호기심으로 AI를 활용한 업무 효율화에 몰입하고 있으며,<br/>
AI의 정확도를 높이는 깨끗한 데이터 생성 방법을 고민하고 있습니다.

### Experience

**[해치랩](https://hatchlab.io) (5개월)**, AI Native Engineer, 2026.08 ~ 2026.12<br/>
팀원들이 AI로 더 편하게 일하도록 사내 개발 환경과 업무 도구 개발

- **E2E 테스트 자동화**: Planner, Generator, Healer Agent가 테스트를 계획, 작성, 수정하는 Harness와, 실패한 테스트를 고쳐 다시 실행하는 자가 개선 루프를 구축해 개발자는 테스트 계획만 검토
- **사내 공용 Skill**: 팀원들이 같은 수정 요청을 반복하는 문제를 사용 이력에서 발견해 Claude Code Skill로 만들고, 사용 빈도와 성공률을 측정해 유지보수
- **AI 활용 환경**: 작업마다 필요한 Agent를 조합하는 Multi-Agent Orchestration 환경을 도입하고 운영

**[여운](https://github.com/team-yeowun/yeowun-backend) (6개월)**, Backend, 2026.06 ~ 2026.12<br/>
전시를 찾고 관람 후 감상을 AI의 도움으로 기록하는 웹앱

- **수집 파이프라인**: 일부 API만 실패해도 전체가 롤백되던 수집을 Redis Stream 단계별 처리로 재설계해, 실패한 단계부터 재시도하고 최종 실패 건은 DLQ로 격리
- **조회 성능**: 인기순 조회의 반복 집계 병목은 반정규화로, 부하 시 실패하던 목록 조회는 Redis Cache로 해결
- **장애 대응**: 외부 LLM 장애는 Circuit Breaker와 다른 LLM 전환으로, Redis 장애는 Sentinel 자동 failover로 대응
- **자동화**: API 스펙이 바뀌면 AI가 프론트엔드 수정 PR을 만들도록 구현해, 8주간 변경 100건을 동료의 PR 검토만으로 반영

**[런키](https://github.com/dnd-side-project/dnd-13th-6-backend) (2개월)**, Team Lead, Backend, 2025.07 ~ 2025.08<br/>
지도에서 크루원의 위치를 실시간으로 보며 달리는 러닝 앱

- **실시간 위치 공유**: Polling 방식을 WebSocket(STOMP) 서버 푸시로 전환
- **커넥션 누수**: 비정상 종료 시 소켓이 닫히지 않는 원인을 추적해 해결

<table>
<tr>
<td width="50%" valign="top">

### Skills

- Back-end: Java, Spring Boot, Spring WebSocket(STOMP)
- Messaging: Redis Stream
- Data: MySQL, Redis
- Infra: AWS EC2, GitHub Actions
- AI Tool: Claude Code, Codex

</td>
<td width="50%" valign="top">

### Certifications

- 정보처리기사, 2026.12
- SQL 개발자(SQLD), 2025.04

</td>
</tr>
<tr>
<td width="50%" valign="top">

### How I Work

- 목표 대신 **시스템**으로
- 열정 대신 **체력**으로
- 회상 대신 **회고**로

</td>
<td width="50%" valign="top">

### Contact

- Email: tjtfy7028@gmail.com

</td>
</tr>
</table>
