## Open Source Contributions

| 프로젝트 | Stars | PR | 상태 |
|---|---|---|---|
| [nestjs/nest](https://github.com/nestjs/nest) | ![](https://img.shields.io/github/stars/nestjs/nest?style=flat-square&label=) | [feat(common): support uuid v1, v2, v6 and v8 in `ParseUUIDPipe`](https://github.com/nestjs/nest/pull/17904) | ![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) |
| [nestjs/nest](https://github.com/nestjs/nest) | ![](https://img.shields.io/github/stars/nestjs/nest?style=flat-square&label=) | [fix(common): reject unsafe integers in `ParseIntPipe`](https://github.com/nestjs/nest/pull/17874) | ![open](https://img.shields.io/badge/open-1f883d?style=flat-square) |
| [nestjs/throttler](https://github.com/nestjs/throttler) | ![](https://img.shields.io/github/stars/nestjs/throttler?style=flat-square&label=) | [fix(guard): respect explicit zero for limit, ttl, and blockDuration](https://github.com/nestjs/throttler/pull/2694) | ![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) |
| [nestjs/docs.nestjs.com](https://github.com/nestjs/docs.nestjs.com) | ![](https://img.shields.io/github/stars/nestjs/docs.nestjs.com?style=flat-square&label=) | [docs(openapi): note enableVersioning/createDocument call order](https://github.com/nestjs/docs.nestjs.com/pull/3499) | ![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) |
| [spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | ![](https://img.shields.io/github/stars/spring-petclinic/spring-petclinic-microservices?style=flat-square&label=) | [fix(workflows): avoid require('@actions/github') in triage-pr script](https://github.com/spring-petclinic/spring-petclinic-microservices/pull/556) | ![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) |
| [spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | ![](https://img.shields.io/github/stars/spring-petclinic/spring-petclinic-microservices?style=flat-square&label=) | [Bump Grafana to 11.4.0 and Prometheus to v3.1.0](https://github.com/spring-petclinic/spring-petclinic-microservices/pull/555) | ![merged](https://img.shields.io/badge/merged-8250df?style=flat-square) |

### 무엇을 고쳤나

- **NestJS `ParseUUIDPipe`** — UUID v1·v2·v6·v8도 검증할 수 있게 지원 버전을 넓혔습니다.
- **NestJS `ParseIntPipe`** — 안전한 정수 범위를 벗어난 값(`'9007199254740993'` → `9007199254740992`)이 조용히 반올림되던 문제를 막고 400으로 거부합니다. (리뷰 중)
- **@nestjs/throttler** — `@Throttle({ default: { limit: 0 } })`처럼 `0`을 명시해도 `||` 때문에 기본값으로 바뀌던 버그를 `??`로 고쳤습니다. `ttl`·`blockDuration`도 같습니다.
- **NestJS 문서** — OpenAPI 문서에 `enableVersioning()`을 `createDocument()`보다 먼저 불러야 한다는 순서를 적었습니다.
- **spring-petclinic-microservices** — 모든 PR에서 실패하던 `triage-pr` 워크플로(`Cannot find module '@actions/github'`)를 고쳤습니다.
- **spring-petclinic-microservices** — Grafana 5.2.4 → 11.4.0, Prometheus v2.4.2 → v3.1.0으로 올렸습니다. 실제 트래픽으로 대시보드 7개 패널을 확인하다 찾은 `tableColumn` 버그도 함께 고쳤습니다.
