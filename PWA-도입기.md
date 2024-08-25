# PWA 도입기

## 1. PWA 개념

> 모바일 앱처럼 향상된 사용자 경험을 제공하지만 웹 브라우저에 실행되는 웹 앱
> 웹의 장점 + 앱의 장점

PWA는 네이티브 앱의 API를 웹에서 사용할 수 있도록 하여, 설치와 실행이 쉽고, 다양한 기기에서 일관된 사용자 경험을 제공한다.

**PWA 핵심 조건**

- 앱 아이콘을 통한 접근성 높이기
- 오프라인 접근
- 푸시 알림을 통한 재참여 유도
- 반응형 디자인

## 2. next-pwa

Next.js에서는 `next-pwa` 라이브러리로 PWA를 쉽게 도입할 수 있다.

### Why `next-pwa`?

- 기본적으로 필요한 PWA 설정과 Service Worker를 자동으로 생성하고 등록한다.
- next-pwa는 캐시를 최적화하여 웹 앱의 성능을 극대화한다.
- 네트워크가 없을 때 앱을 사용할 수 있도록 오프라인 기능을 제공한다.

### Service Worker

PWA의 꽃은 Service Worker다.

Sevice Worker는 브라우저에 의해 실행되는 JS 파일이며,
웹 페이지와 분리되어 백그라운드에서 실행된다.

![image-2](https://github.com/user-attachments/assets/7cb363e1-e1fd-407b-b7bb-2dec75fa5124)


클라이언트와 서버 사이 프록시 서버처럼 존재하며, 이를 통해 서버와 데이터를 주고 받을 때 중간에서 모든 요청들을 통제하고 관리할 수 있다.

- 응답을 캐시해두고 오프라인일 때 보여주기
- 미리 fetch해서 앱을 키자마자 빠르게 응답하기
- **앱이 꺼져있을 때에 푸시 알람 보내기**

<br>

📖 Service Worker의 생애주기

<img width="962" alt="image-3" src="https://github.com/user-attachments/assets/4e2c3a10-4691-4ada-a215-1c60775cc1ab">

### 적용하기

1. `pnpm add -D next-pwa`
2. next.config.js 설정
   🛑 next.config.mjs에서는 에러 발생

```js
const withPWA = require("next-pwa")({
  dest: "public",
});

module.exports = withPWA({
  // next.js config
});
```

3. manifest.json 설정

> manifest.json: 브라우저에게 이 웹은 PWA라는 것을 알려주기 위한 파일

```json
{
  "theme_color": "#0b3b2d",
  "background_color": "#112211",
  "display": "standalone",
  "lang": "ko-KR",
  "name": "Trip.zip",
  "short_name": "Trip.zip",
  "description": "체험 상품을 보고 간단하게 예약할 수 있는 서비스",
  "start_url": "/",
  "scope": "/",
  "icons": [
    {
      "src": "/logo/logo192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/logo/logo512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

4. meta 태그 설정

```jsx
// _document.tsx

<Head>
  <link rel="manifest" href="/manifest.json" />
</Head>
```

빌드 시 public 폴더 아래 `sw.js`, `worker.js` 파일이 생기는 것을 확인할 수 있다.

## 3. 푸시 알람

### Idea

체험을 예약하고, 예약 정보가 업데이트 되어 알림이 오는 과정

1. 체험 소비자가 예약할 때

<img width="752" alt="image-4" src="https://github.com/user-attachments/assets/171493cf-3b43-45d9-a865-bfa989ea387b">

예약과 동시에 기기에 대한 토큰을 푸시 서비스로 응답 받고,
이를 reservationId와 함께 서버로 전달한다.

2. 체험 공급자가 예약을 승인/거절할 때

<img width="938" alt="image-5" src="https://github.com/user-attachments/assets/a4732dd6-173a-4d0b-b9f0-bf413fbbfa6d">

체험 공급자가 예약을 승인하거나 거절했을 때 그에 맞는 알림 메시지와 해당하는 reservationId를 알림 서버로 전달한다.
알림 서버에서는 저장한 reservationId에 맞는 기기 토큰을 이용해 FCM을 거쳐 체험 소비자에게 푸시 알람을 트리거한다.

### FCM

푸시 알림을 보낼 때 왜 중간에 FCM을 거치는 것일까?

1. **다양한 플랫폼 지원**
   iOS, Android, Web 각 플랫폼에서 푸쉬 메시지를 보내려면 각 플랫폼 환경별로 개발해야하는 불편함이 있는데 이를 하나로 통합하는 솔루션이다.
2. **배터리 및 네트워크 효율성**
   서버를 경유해서 실시간으로 푸시 메시지를 받으려면 사용자는 항상 서버에 접속해 있어야 하는데 이는 사용자 기기의 배터리와 네트워크 리소스를 크게 낭비한다.
   클라우드 메시징 서버를 중감에 둠으로써 사용자는 낮은 배터리와 네트워크의 사용만으로도 메시지를 실시간 송수신 처리 할 수 있다.
3. **보안**
   알림 메시지는 직접적으로 사용자에게 영향을 미치는 예민한 부분이다. FCM은 보안을 관리하여 푸시 알림이 올바른 기기로 전송되도록 보장하고, 모든 메시지를 암호화하여 전송한다.

### 알림 서버

해당 기능을 구현하면서 코드잇에서 제공하는 서버가 아닌 푸시 알림을 지원하는 새로운 서버가 필요했다.
express를 통해 간단하게 만들었고 멘토님의 도움으로 vercel을 통해 서버를 띄울 수 있었다.

1. vercel.json 파일 추가

```json
{
  "version": 2,
  "builds": [
    {
      "src": "index.js",
      "use": "@now/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "index.js"
    }
  ]
}
```

2. `vercel login`
3. `vercel build`
4. `vercel --prod`

## 4. 한계

1. 기기 토큰의 만료 시점

FCM 토큰은 정해진 수명이나 갱신 주기가 없다.
따라서 시간과 관계없이 아래 이벤트가 발생하지 않는다면 만료되지 않는다.

- 앱이 인스턴스 ID를 삭제한 경우
- 앱이 새 기기에서 복원되었을 경우
- 사용자가 앱을 제거 / 재설치한 경우
- 사용자가 앱 데이터를 지운 경우

만약 사용자가 앱을 제거 후 재설치한다면 새로운 토큰을 발급 받을 것이므로 기존 예약에 대한 푸시 알림을 받지 못한다.

2. 모바일 포어그라운드 메시지 수신 X

데스크톱에서는 웹 페이지가 열려 있거나 닫혀 있는 경우 모두 알림이 정상적으로 오는 것을 확인했지만, 모바일에서는 앱이 실행 중일 때는 알림이 오지 않았다.

```
"You must also keep in mind that to receive Messages sent from Firebase Console, App must be in background, not started neither hidden." --- According to @Laurent Russier's comment.
```

스택 오버플로우에서는 의도된 동작이라고 설명해주고 있지만, 사용자 입장에서 앱이 실행 중일 때 알림이 오는 것을 원치 않을지에 대해서는 고민해봐야 할 것 같다.

---

### 참고 자료

- https://wonsss.github.io/PWA/web-push-notification/
- https://velog.io/@hyunjoong/Next.js-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-PWA-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0
- https://www.youtube.com/watch?v=ARNN_zmrwcw&t=502s
- https://dev.to/emmanuelayinde/web-push-notifications-with-react-and-firebase-cloud-messaging-fcm-18kb
- https://stackoverflow.com/questions/37351354/firebase-cloud-messaging-notification-not-received-by-device
