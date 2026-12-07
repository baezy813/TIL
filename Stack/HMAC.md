# HMAC

> 두 서버가 **함께 아는 비밀 키**로 요청에 찍는 도장
> (**Hash-based Message Authentication Code** · 해시 기반 메시지 인증 코드)

서버 A가 서버 B에 요청을 보낼 때, B는 이 요청이 **정말 A가 보낸 건지**, **중간에 내용이 바뀌지 않았는지** 알 수 없다. 누군가 A인 척 요청을 보낼 수도 있기 때문이다.

HMAC은 A와 B만 아는 비밀 키로 요청 내용에 서명을 붙여서 이 두 가지를 확인한다.

```text
[서버 A] ── 요청 + 서명 ──▶ [서버 B]
            (비밀 키로 계산)     (같은 비밀 키로 다시 계산해서 비교)
```

---

## 📌 HMAC이 확인해 주는 것

### 1. 보낸 사람이 맞는지 (인증)
비밀 키를 모르면 맞는 서명을 만들 수 없다.
→ 키를 가진 서버가 보낸 요청만 통과

### 2. 내용이 바뀌지 않았는지 (무결성)
내용이 한 글자만 바뀌어도 서명이 완전히 달라진다.
→ 중간에서 바꿔치기한 요청은 거절

### ❌ HMAC이 하지 않는 것
- **암호화가 아니다.** 내용은 그대로 보인다. 내용을 숨기는 건 HTTPS(TLS)가 맡는다.
- **제3자가 보증하지 않는다.** 키를 나눠 가진 서버끼리만 서로 믿는다.

---

## ⚙️ 동작 원리

```text
보내는 쪽(A)
  서명 = HMAC-SHA256(비밀 키, 요청 내용)
  요청 헤더에 서명을 붙여 보냄

받는 쪽(B)
  기대값 = HMAC-SHA256(같은 비밀 키, 받은 요청 내용)
  기대값 == 붙어 온 서명 → 통과
  다르면 → 401 거절
```

> **해시만 쓰면 안 되나?**
> `SHA256(내용)`은 누구나 계산할 수 있다. 공격자가 내용을 바꾸고 해시를 다시 계산해서 붙이면 끝이다.
> HMAC은 계산에 **비밀 키**가 들어가서, 키를 모르면 맞는 값을 만들 수 없다.

### 해시 · HMAC · 암호화 비교

| | 해시 (SHA-256) | HMAC | 암호화 (AES 등) |
|---|---|---|---|
| 키 | 없음 | 비밀 키 | 비밀 키 |
| 결과로 원문을 되돌릴 수 있나 | ❌ | ❌ | ✅ (복호화) |
| 누가 만들 수 있나 | 누구나 | 키를 가진 쪽만 | 키를 가진 쪽만 |
| 쓰임 | 파일 변조 확인, 비밀번호 저장(솔트와 함께) | 요청 · 웹훅 서명 | 내용 숨기기 |

---

## 💻 Node.js 예시

### 1. 서명 만들기 (보내는 쪽)

```js
import crypto from 'node:crypto';

const SECRET = process.env.INTERNAL_HMAC_SECRET; // 두 서버가 같은 값을 가진다

function sign(method, path, timestamp, body) {
  // 무엇을 서명할지 두 서버가 똑같이 정해 둔다
  const message = `${method}\n${path}\n${timestamp}\n${body}`;
  return crypto.createHmac('sha256', SECRET).update(message).digest('hex');
}

const body = JSON.stringify({ text: '안녕하세요' });
const timestamp = Date.now().toString();

await fetch('https://b.internal/messages', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-Timestamp': timestamp,
    'X-Signature': sign('POST', '/messages', timestamp, body),
  },
  body,
});
```

### 2. 서명 확인하기 (받는 쪽)

```js
const MAX_AGE_MS = 5 * 60 * 1000; // 5분 넘은 요청은 거절

function verify(method, path, headers, rawBody) {
  const timestamp = headers['x-timestamp'];
  const signature = headers['x-signature'];
  if (!timestamp || !signature) return false;

  // 오래된 요청을 다시 보내는 공격(재전송) 막기
  if (Math.abs(Date.now() - Number(timestamp)) > MAX_AGE_MS) return false;

  const expected = sign(method, path, timestamp, rawBody);
  const a = Buffer.from(signature, 'hex');
  const b = Buffer.from(expected, 'hex');

  // === 대신 timingSafeEqual: 비교 시간으로 정답을 추측하는 공격 막기
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

---

## ⚠️ 주의할 점

### 1. 받은 그대로의 본문(raw body)으로 검증한다
JSON을 파싱했다가 다시 `JSON.stringify` 하면 공백 · 키 순서가 달라져 서명이 안 맞는다.
→ 파싱 전 원본 바이트로 계산

### 2. 시각을 서명에 넣는다
서명이 맞는 요청을 누가 가로채 그대로 다시 보내면 통과해 버린다.
→ 시각을 서명에 넣고, 일정 시간이 지난 요청은 거절
→ 더 엄격하게 하려면 한 번 쓴 값(nonce)을 기억해 두고 두 번째는 거절

### 3. 비교는 `timingSafeEqual`
`===`는 앞에서부터 비교하다 다른 글자를 만나면 바로 멈춘다. 응답 시간 차이로 서명을 한 글자씩 맞혀 갈 수 있다.

### 4. 비밀 키 관리
- 코드에 쓰지 않고 환경 변수 · 시크릿 저장소에 둔다
- 키가 새면 누구든 서명을 만들 수 있다 → 키 교체(로테이션) 방법을 미리 정해 둔다
- 교체할 때 잠깐은 옛 키 · 새 키를 둘 다 받아 주면 중단 없이 바꿀 수 있다

### 5. 무엇을 서명할지 정확히 정한다
메서드 · 경로 · 시각 · 본문 중 하나라도 빠지면 그 부분은 바꿔치기할 수 있다.

---

## 🔐 HMAC vs 인증서(TLS · mTLS)

둘 다 「상대가 진짜인지」 확인하지만 방식이 다르다.

| | HMAC | 인증서 (TLS · mTLS) |
|---|---|---|
| 열쇠 | **비밀 키 하나**를 양쪽이 똑같이 나눠 가짐 (대칭) | **개인 키 + 공개 키** 한 쌍 (비대칭) |
| 확인 방법 | 받는 쪽이 같은 키로 서명을 다시 계산해 비교 | 공개 키로 「개인 키로 서명한 게 맞다」를 검증 |
| 누가 보증하나 | 아무도 없음. 키를 아는 서버끼리만 믿음 | 인증 기관(CA)이 「이 서버가 맞다」고 보증 |
| 어디에 붙나 | **요청 하나하나**에 서명 | **연결(통신 채널)** 전체에 붙음 |
| 확인해 주는 것 | 보낸 쪽이 맞는지 · 내용이 안 바뀌었는지 | 위 두 가지 + **통신 암호화** |
| 암호화 | ❌ | ✅ |
| 준비 | 비밀 키 하나 나눠 갖기 | 인증서 발급 · 갱신 · 배포 |
| 키가 새면 | 양쪽 모두 키 교체 | 해당 인증서만 폐기 · 재발급 |
| 잘 맞는 곳 | 서버 간 내부 호출, 웹훅 | 브라우저 ⇄ 서버(HTTPS), 서비스 메시 · 서버 간 상호 인증(mTLS) |

> **TLS vs mTLS**
> - **TLS**(보통 HTTPS): 클라이언트가 **서버만** 확인한다. 서버가 인증서를 내민다.
> - **mTLS**(mutual TLS): **양쪽 모두** 인증서를 내밀어 서로 확인한다.

### 같이 쓰는 경우가 많다

```text
[서버 A] ══ HTTPS(TLS): 내용 암호화 ══▶ [서버 B]
           └─ 요청마다 HMAC 서명: 보낸 쪽 확인 · 변조 확인
```

- **TLS**가 통신 내용을 숨기고
- **HMAC**이 「우리 쪽 서버가 보낸 요청인지」를 요청 단위로 확인한다
- mTLS를 쓰면 HMAC 없이도 서로 확인할 수 있지만, 인증서를 발급 · 갱신 · 배포하는 일이 늘어난다. 서버 몇 대 사이의 내부 호출이면 HMAC이 더 간단하다.

---

## 🌐 실제로 쓰이는 곳

| 어디 | 헤더 | 설명 |
|---|---|---|
| GitHub 웹훅 | `X-Hub-Signature-256` | 저장소 이벤트를 보낼 때 본문에 HMAC-SHA256 서명 |
| Stripe 웹훅 | `Stripe-Signature` | 시각(`t=`)과 서명(`v1=`)을 함께 보내 재전송까지 막음 |
| Slack 요청 | `X-Slack-Signature` · `X-Slack-Request-Timestamp` | 버전 · 시각 · 본문을 이어 붙여 서명 |
| AWS API (SigV4) | `Authorization` | 요청 내용을 여러 단계 HMAC으로 서명 |
| JWT `HS256` | 토큰 세 번째 부분 | 토큰 서명에 HMAC-SHA256 사용 |
| 서버 간 내부 호출 | 직접 정함 (예: `X-Signature`) | 같은 회사 서버끼리 「우리 편이 보낸 요청」인지 확인 |

---

## 📝 한 줄 정리

- **HMAC** = 공유 비밀 키로 요청마다 찍는 도장 → **보낸 사람 확인 + 변조 확인**
- **TLS 인증서** = 인증 기관이 보증하는 신분증 → **상대 확인 + 통신 암호화**
- 내부 서버끼리는 **TLS로 숨기고 HMAC으로 확인**하는 조합을 많이 쓴다

---

## 참고

- [RFC 2104 — HMAC: Keyed-Hashing for Message Authentication](https://datatracker.ietf.org/doc/html/rfc2104)
- [Node.js — crypto.createHmac](https://nodejs.org/api/crypto.html#cryptocreatehmacalgorithm-key-options)
- [Node.js — crypto.timingSafeEqual](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b)
- [GitHub Docs — Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- [Stripe Docs — Check the webhook signatures](https://docs.stripe.com/webhooks#verify-events)
- [Cloudflare — What is mutual TLS (mTLS)?](https://www.cloudflare.com/learning/access-management/what-is-mutual-tls/)
