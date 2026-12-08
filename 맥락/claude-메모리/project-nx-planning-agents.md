---
name: project-nx-planning-agents
description: "우리 디자인 하네스를 NX 기획 쪽 에이전트 레포(AI 품질·디자인·그로스·기획·QA)의 \"디자인 에이전트\" 자리에 넣을 예정"
metadata:
  node_type: memory
  type: project
  originSessionId: cccc2450-2ceb-4b3c-9242-4dfa3c470ced
  modified: 2026-12-02T01:15:16.929Z
---

2026-12-02 디자이너가 공유: NX 기획 쪽이 에이전트 다섯 개(AI 품질 · 디자인 · 그로스 · 기획 · QA)를 묶은 레포를 만들고 있고, **우리 하네스를 그 레포의 디자인 에이전트 자리에 넣을 것**이다 (겹치는 별개가 아님 — 디자이너가 바로잡음).
- 그쪽 틀: 에이전트 카드(이런 요청에 / 지켜야 할 것 / 권한 / 정의 파일), 공통 규칙 `.claude/worker-rules.md`, 지식 `domain/peakday/…` · `domain/eoddeocare/…`, 에이전트는 지식 파일을 고치지 못하고 빈 곳은 신고
- 그쪽 디자인 에이전트 초안: 피그마 읽기만 · 디자인시스템 지식 없음 · 문구는 brand-tone.md · glossary.md

**Why:** 팀 에이전트를 한 레포에서 쓰고, 디자인 몫은 우리 하네스가 맡는다.
**How to apply:** 하네스를 고칠 때 그 레포에 옮겨 넣기 쉬운 모양을 유지한다. 화면 요청에 쓰는 부분(규칙 · 에이전트 · 스킬 · design-system)과 만드는 부분(build/)을 나눠 두고, 그쪽 규칙(지식 파일 수정 불가 · 권한 표기)과 부딪히는 곳은 디자이너에게 확인한다.
