---
# Korean version of the Blogs page (see `_layouts/list-by-year.html` and `_featured_categories/example.md`).
layout: list-by-year
title: 블로그
permalink: /ko/example/
description: >
  제 논문을 연도별로 소개합니다. 주제별로 골라 보거나, 차트에서 연도를 선택할 수 있습니다.

start_year: 2021

# Korean posts live in the `posts_ko` collection (`_posts_ko/`).
source: posts_ko
item_singular: 논문
item_plural: 논문

strings:
  published:     게재 완료
  to_appear:     게재 예정
  in_review:     프리프린트 · 심사 중
  per_year:      연도별 논문 수
  all:           전체
  filter:        주제별로 보기
  pill_review:   심사 중
  pill_preprint: 프리프린트
  pill_soon:     게재 예정
  pill_stub:     영문
  video:         발표 영상
  date_format:   "%Y년 %-m월"
  year_count:    "논문 %n편"
  bar_title:     "%y년 %n편"

topics:
  - id: nlp
    name: 자연어 처리
    color: "#4fb1ba"
  - id: efficient
    name: 효율적 AI
    color: "#e0a030"
  - id: multimodal
    name: 멀티모달 AI
    color: "#a78bfa"
  - id: applied
    name: 응용 ML
    color: "#5a8dee"
  - id: is
    name: 정보시스템
    color: "#e5737b"
---
