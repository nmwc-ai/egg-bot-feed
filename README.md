# 에그봇 인사이트 피드

매일 오전 9시(KST) 자동 갱신되는 공개 다이제스트입니다. 인증 없이 누구나 쓸 수 있습니다.

**사이트**: https://nmwc-ai.github.io/egg-bot-feed/

## 엔드포인트

| 경로 | 설명 |
|---|---|
| [`/today.json`](https://nmwc-ai.github.io/egg-bot-feed/today.json) | 오늘자 다이제스트 전체 |
| `/archive/YYYY-MM-DD.json` | 날짜별 보관본 |
| [`/feed.xml`](https://nmwc-ai.github.io/egg-bot-feed/feed.xml) | RSS 2.0 — 리더 구독용 |
| [`/status.json`](https://nmwc-ai.github.io/egg-bot-feed/status.json) | 소스별 크롤 성공/실패 |

정적 파일이라 호출 제한이 없고 CORS도 전체 허용입니다. 다만 하루 한 번만 갱신되니
폴링은 그 주기에 맞춰 주세요.

```bash
curl -s https://nmwc-ai.github.io/egg-bot-feed/today.json \
  | jq '.items.insight[] | {title, url}'
```

## 응답 구조

```json
{
  "version": "1.0",
  "generated_at": "2026-08-05T00:12:33.000Z",
  "date": "2026-08-05",
  "counts": { "insight": 0, "job": 0, "sideproject": 0 },
  "items": {
    "insight": [
      {
        "title": "제목",
        "url": "https://...",
        "description": "요약",
        "source": "출처명",
        "tag": "태그",
        "category": "insight",
        "crawled_at": "2026-08-05T00:10:00.000Z"
      }
    ],
    "job": [],
    "sideproject": []
  },
  "sources": [{ "name": "GeekNews", "ok": true, "count": 12 }],
  "notice": "..."
}
```

`version`은 이 계약이 바뀔 때만 올라갑니다. 필드 추가는 마이너 변경으로 보고
기존 필드를 지우거나 의미를 바꿀 때만 메이저를 올립니다.

### `sources`를 꼭 확인하세요

크롤러가 조용히 깨져서 낡은 데이터가 나가는 상황을 막기 위해 소스별 성공/실패를
그대로 공개합니다. `ok: false`가 많은 날은 그만큼 수집이 덜 된 날입니다.

## 저작권 및 게재 중단

각 항목의 저작권은 원 출처에 있습니다. 본 피드는 제목·링크·요약만 제공하며 전문은
반드시 원문 링크에서 확인해 주세요.

게재 중단을 원하시는 매체·운영자께서는 [이슈](https://github.com/nmwc-ai/egg-bot-feed/issues)로
알려 주시면 해당 소스를 즉시 제외하겠습니다.

## 이 레포에 대해

산출물만 담는 레포입니다. 크롤러 코드는 `nmwc-ai/egg-bot`(private)에 있고, 이곳의
파일은 매일 워크플로가 자동으로 덮어씁니다. 직접 편집하지 마세요.

NMWC
