# 연말콕 (Yeonmalkok)

[![Live Site](https://img.shields.io/badge/live-akinwg--blip.github.io%2Fyeonmalkok-2ea44f?logo=githubpages&logoColor=white)](https://akinwg-blip.github.io/yeonmalkok/)
[![License: Free unofficial tool](https://img.shields.io/badge/disclaimer-%EB%B9%84%EA%B3%B5%EC%8B%9D%20%EB%AC%B4%EB%A3%8C%20%EB%AA%A8%EC%9D%98%20%EA%B3%84%EC%82%B0%EA%B8%B0-6c757d)](https://akinwg-blip.github.io/yeonmalkok/terms.html)

**연말콕**은 2026년 귀속(2027년 1~2월 정산) 연말정산을 미리 입력해 보는 무료 웹 모의 계산기입니다.
복잡한 세법 조문을 실무자가 바로 써 볼 수 있는 간단한 계산기와 비교표로 정리했습니다.

**Live site:** https://akinwg-blip.github.io/yeonmalkok/

> ⚠️ **비공식 무료 모의 계산기** — 이 사이트는 국세청 등 공공기관의 공식 서비스가 아니며, 모든 계산 결과와 법령 요약은 참고용입니다. 세무 대리·법률 자문·공식 세액 확정 자료가 아니므로 최종 신고는 국세청 홈택스 간소화 자료와 소속 회사의 정산 안내 및 세무 전문가 확인을 거쳐 진행해 주세요.

## 주요 기능

- **종합 요약**: 총급여·자녀 수 등 기본 정보를 한 번 입력하면 항목별 예상 절세액을 한 화면에 요약
- **신용카드 소득공제**: 자녀 수별 기본한도(최대 400만 원), 총급여 25% 문턱, 공제율 15%·30%·40%, 전통시장·대중교통·문화체육 추가한도 계산
- **월세 세액공제**: 총급여 구간별 공제율 17%·15%, 연 1,000만 원 한도, 주말부부 각자 공제(부부 합산 1,000만 원 한도) 계산
- **자녀·교육비 세액공제**: 2026년 귀속 자녀세액공제(만 9세 이상, 2017년생 제외 안내), 학교 교육비·초2 이하 예능·체육 학원비·대학생 등록금 계산
- **연금저축·IRP 세액공제**: 연금저축 600만 원·IRP 포함 합산 900만 원 한도, 총급여 구간별 세액공제율 반영
- **2026 vs 2027 비교표**: 2026년 귀속(이번 1월 정산)과 2027년 귀속(2028년 초 정산, 2026.12.2 국회 통과 개정안)에서 달라지는 항목 비교
- **1월 정산 전 체크리스트 & FAQ**
- **개인정보 보호**: 회원가입 없음. 입력값은 서버로 전송·저장하지 않으며 브라우저 `localStorage`에만 저장됩니다.

## 2026년 귀속 연말정산 가이드 7편

| 가이드 | 내용 |
| --- | --- |
| [2017년생 자녀세액공제 제외 이유와 받을 수 있는 공제 총정리](https://akinwg-blip.github.io/yeonmalkok/guide-2017-child-tax.html) | 만 9세 이상 대상에서 빠지는 2017년생 경과규정(2030년 귀속분부터 대상)과 기본공제·카드 한도 상향·교육비 공제 |
| [주말부부 월세 세액공제 각자 받는 법 (합산 1,000만 한도)](https://akinwg-blip.github.io/yeonmalkok/guide-weekend-couple-rent.html) | 다른 시·군·구 무주택 맞벌이 부부의 각자 공제 6가지 요건, 합산 1,000만 원 한도 계산식, 17%·15% 공제율 |
| [2026년 귀속 신용카드·체크카드 공제한도 최대 400만 원 &amp; 황금비율 가이드](https://akinwg-blip.github.io/yeonmalkok/guide-card-limit-2026.html) | 자녀 수별 기본한도표, 총급여 25% 문턱, 결제수단별 공제율과 연말 결제 황금비율 |
| [초2 이하 예능·체육 학원비 연말정산 공제 총정리](https://akinwg-blip.github.io/yeonmalkok/guide-elem-academy-tax.html) | 9세 미만·초2 이하 자녀의 예능학원·체육시설 학원비 15% 세액공제, 주 1회 월단위 요건, 자녀 1명당 300만 원 한도 |
| [2027년 연말정산 일정·환급금 총정리 (2026년 귀속)](https://akinwg-blip.github.io/yeonmalkok/guide-schedule-refund-2027.html) | 간소화 서비스 1.15 개통(46종), 일괄제공 1.14 명단·1.19 동의·1.20~22 제공, 회사 제출 서류와 2월 급여 정산, 4.9 환급 법정 기한 |
| [2027년 귀속 연말정산 달라지는 제도 총정리 (2028년 초 정산부터)](https://akinwg-blip.github.io/yeonmalkok/guide-2027-rule-changes.html) | 2026.12.22 공포 개정으로 월세 1,400만 원·부양가족 300만 원·대중교통 40% 폐지·출산입양 세액공제 폐지 등 — 이번 1~2월 정산에는 미적용 |
| [2026년 귀속 연말정산 놓치기 쉬운 공제 8가지](https://akinwg-blip.github.io/yeonmalkok/guide-missed-deductions-2026.html) | 의료비(안경·산후조리원·난임), 연금저축·IRP 900만 원, 기부금·고향사랑, 혼인세액공제, 보육수당, 국민성장펀드, 표준세액공제 13만 원 |

## 사이트 구성

- [연말정산 모의 계산기 (홈)](https://akinwg-blip.github.io/yeonmalkok/) — `index.html`
- [사이트 소개](https://akinwg-blip.github.io/yeonmalkok/about.html) — `about.html`
- [개인정보처리방침](https://akinwg-blip.github.io/yeonmalkok/privacy.html) — `privacy.html`
- [이용약관 및 면책조항](https://akinwg-blip.github.io/yeonmalkok/terms.html) — `terms.html`
- [sitemap.xml](https://akinwg-blip.github.io/yeonmalkok/sitemap.xml) · [robots.txt](https://akinwg-blip.github.io/yeonmalkok/robots.txt) · [llms.txt](https://akinwg-blip.github.io/yeonmalkok/llms.txt)

## 기술 구성

- 순수 정적 HTML · CSS · 바닐라 JavaScript (빌드 도구 없음), GitHub Pages 배포
- 모든 계산은 브라우저에서 실행되며 서버·DB 없음
- 계산 기준: 국세청 보도참고자료(2026.12.16, 2026년 귀속 연말정산 안내), 소득세법·조세특례제한법, 2026.12.2 국회 통과 세법 개정안(2027년 귀속 비교표 기준)

## 문의

계산식 오류 제보 및 개선 의견은 [GitHub Issues](https://github.com/akinwg-blip/yeonmalkok/issues)에 남겨주세요.
