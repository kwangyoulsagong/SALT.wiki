**단일 WS 연결 + 자동 재연결 + 자동 재구독 + 리스너 인덱싱까지**

코인 가격/캔들 데이터를 실시간으로 보여주는 화면을 만들면서, WebSocket 클라이언트를 처음에는 정말 단순하게 작성했습니다.

```tsx
// (이전 버전 예시 느낌)
const ws = new WebSocket("ws://localhost:4002");

ws.onopen = () => {
  ws.send(JSON.stringify({ type: "subscribe", symbols: ["BTC", "ETH"] }));
};

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  // 여기서 바로 setState 호출하거나, 리액트 훅 안에서 상태 업데이트
};

```

당장은 돌아가지만, 실제로 서비스를 붙여서 돌리려니까 문제들이 한 번에 터졌습니다.

---

## 이전 방식의 문제들

### 컴포넌트마다 WebSocket 만들기

처음에는 다음처럼 **각 화면/컴포넌트 안에서 `new WebSocket()`를 호출**했습니다.

- 코인 리스트 페이지: `new WebSocket()`
- 코인 상세 페이지: 또 `new WebSocket()`
- 차트 탭: 또 하나…

결과적으로 **동일한 브라우저 탭 안에서 WebSocket 연결이 여러 개** 열렸습니다.

**문제:**

1. 서버 입장에서 불필요한 커넥션 폭발
    
    → 같은 유저가 같은 심볼(BTC)을 3개 화면에서 보고 있으면,
    
    서버는 BTC 시세를 같은 유저에게 3번 보내고 있는 셈.
    
2. 클라이언트 코드도 중복
    
    → onopen, onclose, onmessage, reconnect 로직 등을 매번 새로 작성해야 했음
    

---

### 연결이 끊기면 그대로 죽어버림

초기 구현에는 `onclose`와 `onerror` 핸들링이 거의 없었습니다..

- 와이파이 바꾸기
- 노트북 잠깐 sleep 후 다시 켜기
- 서버 재시작

이런 상황이 발생하면 WebSocket 연결이 끊기는데,

**자동으로 재연결을 시도하는 로직이 없어서** 화면이 그냥 멈췄습니다.

> “새로고침하지 않는 이상 다시 안 움직이는 차트”
> 

---

### 재연결되더라도, 구독 정보가 날아감

가끔은 수동으로 `connect()`를 다시 호출해서 재연결을 시키기도 했습니다.

하지만 **어떤 심볼을 구독하고 있었는지 기록이 없으니**,

연결이 다시 열려도 서버에 `subscribe`를 다시 안 보내게 됩니다.

결과:

- WebSocket 연결은 다시 살아 있는데
- 실시간 데이터는 전혀 안 들어오는 “유지보수 지옥” 상태

---

### 서버 메시지 처리와 WebSocket 관리가 뒤섞여 있음

초기 코드는 이런 구조였습니다:

```tsx
ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);

  if (msg.type === "price_update") {
    setPriceState((prev) => ({ ...prev, [msg.symbol]: msg.data }));
  }

  if (msg.type === "candle") {
    updateChart(msg.symbol, msg.timeframe, msg.data);
  }

  // 여기저기서 커스텀 로직 추가...
};

```

문제가 뭐냐면:

- **WS 연결 관리(연결/재연결) + UI 상태 업데이트가 한 곳에서 뒤섞여서**
    
    나중에 이벤트 타입이 더 늘어날수록, 이 파일이 진짜 고질병처럼 부풀어 오르게 생겼습니다.
    
- 재사용도 어렵고, 테스트도 어려움

---

## 개선 목표 설정

그래서 목표를 이렇게 잡았습니다:

1. **단일 WebSocket 연결**
    - 브라우저 탭당 하나의 WebSocket만 유지
2. **자동 재연결**
    - 네트워크/서버 재시작 정도로는 서비스가 죽지 않게
3. **재연결 시 자동 재구독**
    - 기존에 구독 중이던 심볼/타임프레임 정보를 기억하고, 다시 subscribe
4. **중복 구독 방지**
    - 동일한 symbol에 여러 리스너가 붙어도, 서버엔 subscribe 1번만 요청
5. **메시지 처리와 연결 관리 분리**
    - `WSClient`는 연결/구독 관리만,
    - 실제 “데이터를 UI로 전달하는 부분”은 핸들러로 분리

---

## 최종 구조: WSClient 중심 아키텍처

### 전체 구조 (Mermaid)

```mermaid
flowchart LR
  subgraph App["React App"]
    UI1["PriceCard(BTC)"]
    UI2["Chart(BTC)"]
    UI3["MarketList"]

    WSClient["WSClient (Singleton)"]
  end

  subgraph Browser
    WS["WebSocket"]
  end

  subgraph Server["WS Server"]
    SPrice["price_update"]
    SCandle["candle_update"]
  end

  UI1 -->|subscribePrice BTC| WSClient
  UI2 -->|subscribeCandle BTC 1m| WSClient
  UI3 -->|subscribePriceBatch symbols| WSClient

  WSClient -->|send JSON| WS
  WS -->|onMessage| WSClient -->|dispatch| Handlers["Event Handlers"]

  Handlers -->|callback| UI1
  Handlers -->|callback| UI2

  WS <-->|connect or reconnect| Server
  SPrice --> WS
  SCandle --> WS


```

---

## 최종 코드 구조 설명

### 핵심 클래스: WSClient

```tsx
class WSClient {
  private ws: WebSocket | null = null;
  private url: string;
  private reconnecting = false;

  public priceListeners = new Map<string, Set<PriceListener>>();
  public candleListeners = new Map<
    string,
    Map<Timeframe, Set<CandleListener>>
  >();

  constructor(url: string) {
    this.url = url;
    this.connect();
  }

  // ...
}

```

- `priceListeners`
    - key: `"BTC"`, `"ETH"` ...
    - value: `Set<PriceListener>` → 해당 심볼 가격 업데이트가 올 때 실행할 함수들
- `candleListeners`
    - key: 심볼
    - value: `Map<Timeframe, Set<CandleListener>>`
    - 예:
        
        `"BTC" -> { "1m": Set(리스너들), "5m": Set(리스너들) }`
        

이 두 개의 Map이 **“현재 어떤 데이터를 구독 중인지” 클라이언트가 기억하고 있는 인덱스** 역할을 합니다.

---

### connect() – 연결 + 재구독의 핵심

```tsx
private connect() {
  this.reconnecting = true;
  this.ws = new WebSocket(this.url);

  this.ws.onopen = () => {
    console.log("웹소켓을 연결합니다, 재연결, 재구독 ....");

    // 가격 재구독
    const priceSymbols = Array.from(this.priceListeners.keys());
    if (priceSymbols.length > 0) {
      this.send({ type: "subscribe", symbols: priceSymbols });
    }

    // 캔들 재구독
    this.candleListeners.forEach((tfMap, symbol) => {
      tfMap.forEach((_, timeframe) => {
        this.send({ type: "subscribe_candle", symbol, timeframe });
      });
    });

    this.reconnecting = false;
  };

  this.ws.onclose = () => {
    console.log("웹소켓 종료, 재연결 ....");
    setTimeout(() => this.connect(), RECONNECT_TIME_PENDING);
  };

  this.ws.onerror = (err) => {
    console.error("웹소켓 에러 사유", err);
  };

  this.ws.onmessage = (event) => {
    const msg = JSON.parse(event.data) as WSClientReceiveMessage;
    dispatchMessage(this, msg);
  };
}

```

여기서 중요한 포인트 몇 가지:

1. **재연결 중 플래그**
    
    ```tsx
    this.reconnecting = true;  // connect 시작 시
    ...
    this.reconnecting = false; // onopen에서만 false
    
    ```
    
    → 이 플래그를 바탕으로, 재연결 동안에는 새 구독/해제 요청을 서버에 보내지 않도록 제어.
    
2. **재구독 로직**
    - `priceListeners`에 등록되어 있는 모든 심볼을 한 번에 subscribe
    - `candleListeners`는 (symbol, timeframe) 조합마다 subscribe
    
    → 이 때문에, **“연결이 끊겼다 다시 열려도 사용자는 아무 것도 안 해도 됨”**
    
3. **자동 재연결**
    
    ```tsx
    this.ws.onclose = () => {
      setTimeout(() => this.connect(), RECONNECT_TIME_PENDING);
    };
    
    ```
    
    - 갑자기 서버 죽어도/네트워크 끊겨도 → 일정 시간 후 재연결 시도
4. **메시지 처리 분리**
    
    ```tsx
    const msg = JSON.parse(event.data) as WSClientReceiveMessage;
    dispatchMessage(this, msg);
    
    ```
    
    - `WSClient`는 메시지 내용을 몰라도 됨
    - 들어온 메시지를 `dispatchMessage`에 던져서 타입별로 분기 처리

---

### send(): 타입 안전한 전송

```tsx
private send<T extends WSClientSendMessage>(msg: T) {
  if (this.ws && this.ws.readyState === WebSocket.OPEN) {
    this.ws.send(JSON.stringify(msg));
  }
}

```

- `T extends WSClientSendMessage` 덕분에
    - `{ type: "subscribe_candles" }` 같은 오타는 컴파일 타임에 잡힘
- WebSocket이 `OPEN` 상태일 때만 전송

---

### 가격 구독/해제 로직

```tsx
subscribePrice(symbol: string, listener: PriceListener) {
  const upper = symbol.toUpperCase();
  let set = this.priceListeners.get(upper);
  const isFirst = !set || set.size === 0;

  if (!set) {
    set = new Set();
    this.priceListeners.set(upper, set);
  }
  set.add(listener);

  if (isFirst && !this.reconnecting) {
    this.send({ type: "subscribe", symbols: [upper] });
  }
}

```

- `isFirst`가 포인트:
    - 해당 심볼에 대해 **처음 리스너가 등록될 때만** 서버에 `subscribe` 요청 전송
- 이후 같은 심볼에 대한 리스너가 여러 개더라도 서버 요청은 1번만

해제 쪽:

```tsx
unsubscribePrice(symbol: string, listener: PriceListener) {
  if (this.reconnecting) return;

  const upper = symbol.toUpperCase();
  const set = this.priceListeners.get(upper);
  if (!set) return;
  set.delete(listener);
  if (set.size === 0) {
    this.priceListeners.delete(upper);
    this.send({ type: "unsubscribe", symbols: [upper] });
  }
}

```

- 재연결 중에는 서버와 상태가 어긋날 수 있으니 요청을 보내지 않고 무시
- 마지막 리스너까지 제거되면,
    - `priceListeners` Map에서도 심볼 제거
    - 서버에도 `unsubscribe` 요청

---

### 캔들 구독/해제 로직

```tsx
subscribeCandle(
  symbol: string,
  timeframe: Timeframe,
  listener: CandleListener
) {
  const upper = symbol.toUpperCase();
  let tfMap = this.candleListeners.get(upper);
  if (!tfMap) {
    tfMap = new Map();
    this.candleListeners.set(upper, tfMap);
  }
  let set = tfMap.get(timeframe);
  if (!set) {
    set = new Set();
    tfMap.set(timeframe, set);
  }
  set.add(listener);

  this.send({ type: "subscribe_candle", symbol: upper, timeframe });
}

```

- 캔들은 가격보다 granular 하게 관리해야 해서 `Map<Timeframe, Set<Listener>>` 구조 사용
- 이 부분은 **첫 구독 여부에 의한 최적화는 아직 안 들어간 상태**
    
    → 필요하다면 `isFirst` 체크 추가해서 중복 subscribe 줄이는 개선도 가능
    

해제는 가격과 거의 동일한 구조.

---

## 유저 플로우 관점에서의 WSClient

### 사용자가 실제로 하는 일은 딱 3가지다

1. 리스트에서 코인 목록 진입 → `subscribePriceBatch([...])`
2. 상세 페이지에서 차트 진입 → `subscribeCandle(symbol, timeframe, listener)`
3. 페이지 이동 시 → `unsubscribePriceBatch` / `unsubscribeCandle`

나머지는 전부 WSClient가 책임진다.

### 유저 플로우 시퀀스 (조금 더 자세히)

```mermaid
sequenceDiagram
  participant U as User
  participant UI as React Component
  participant C as WSClient
  participant WS as WebSocket
  participant S as WS Server

  U->>UI: BTC 차트 페이지 이동
  UI->>C: subscribePrice("BTC", listener1)
  UI->>C: subscribeCandle("BTC", "1m", listener2)

  C->>WS: send({ type:"subscribe", symbols:["BTC"] })
  C->>WS: send({ type:"subscribe_candle", symbol:"BTC", timeframe:"1m" })
  WS-->>S: JSON 메시지 전달

  loop 실시간 스트리밍
    S-->>WS: price_update(BTC)
    WS-->>C: onmessage
    C->>C: dispatchMessage(this, msg)
    C->>UI: listener1 호출 (가격 업데이트)
  end

  Note over WS, S: 네트워크 끊김

  WS--xC: onclose
  C->>C: setTimeout(connect)

  C->>WS: new WebSocket(url)
  WS-->>C: onopen

  C->>WS: subscribe 기존 priceSymbols
  C->>WS: subscribe_candle 기존 (symbol,timeframe)
  S-->>WS: price_update & candle
  WS-->>C: onmessage
  C->>UI: listener1/2 다시 호출 시작

```

---

<h3>확장성: 유저가 늘어나도 문제가 없는 이유</h3>
<p>이번 리팩토링을 통해 얻은 가장 큰 효과 중 하나는, <strong>유저 수가 늘어나도 WebSocket 연결 수가 기하급수적으로 증가하지 않는다는 것</strong>입니다.</p>
<h3>❌ 리팩토링 전 구조의 문제</h3>

상황 | 결과
-- | --
같은 유저가 여러 화면을 열었을 때 | 동일한 브라우저 탭 안에서 WebSocket 연결이 3개, 4개 이상 생성
같은 심볼(BTC)을 여러 컴포넌트에서 사용 | 이벤트가 중복으로 전송되고, 콜백도 중복 호출
유저 수만 늘어도 WS 커넥션 수가 유저 × (화면 수)로 증가 | 서버 리소스 폭발

예시:

- 유저 1명: BTC를 3개 페이지에서 구독 → **WS 연결 3개**
- 유저 1,000명일 때: **총 3,000개의 WS 연결**

<p>웹소켓 서버의 병목과 비용은 <strong>커넥션 수에 비례</strong>하기 때문에,</p>
<p>이번 리팩토링은 단순한 코드 개선이 아니라 <strong>서버 비용 및 안정성 개선 효과도 있습니다.</strong></p>
---
<h3>리팩토링 후, 구조적으로 확장 가능해진 이유</h3>
<p>이번 개선을 통해, 단일 브라우저 탭에서는 <strong>WSClient 싱글톤 1개만 존재</strong>합니다.</p>
<ul>
<li>WebSocket 연결 = <strong>브라우저 탭당 1개</strong></li>
<li>리스너는 Set으로 관리하여 <strong>구독은 중복되어도 서버 요청은 1회만</strong></li>
<li>UI에 여러 컴포넌트가 붙어도 <strong>콜백만 여러 개 실행될 뿐, subscribe는 1번</strong></li>
</ul>
<h3>최종 결과</h3>

항목 | 이전 | 리팩토링 후
-- | -- | --
브라우저 탭당 WebSocket 연결 개수 | ≥ 컴포넌트 수 | 항상 1개
동일 심볼 구독 시 서버 요청 수 | N회 | 1회
UI 상태 업데이트 방식 | WS 내부에서 처리 | 핸들러 분리 → 확장성
재연결 후 구독 | 없음 | 자동 복구


<p>웹소켓 서버의 병목과 비용은 <strong>커넥션 수에 비례</strong>하기 때문에,</p>
<p>이번 리팩토링은 단순한 코드 개선이 아니라 <strong>서버 비용 및 안정성 개선 효과도 있습니다.</strong></p>

---

## 리팩토링하면서 느낀 점

1. **실시간 시스템에서는 “끊길 것을 전제로” 설계해야 한다**
    - 연결이 끊기지 않는다는 가정은 무조건 깨진다.
    - 따라서 “연결을 유지”하는 것이 아니라,
        
        **언제든 다시 복원할 수 있도록 상태를 잘 저장해두는 게 핵심**.
        
2. **클라이언트도 상태를 가진다**
    - 예전에는 “구독 상태는 서버만 알고 있겠지?”라는 생각이었는데,
    - 실제로는 클라이언트도
        
        “내가 지금 어떤 심볼/타임프레임을 보고 있는지”
        
        정확히 알고 있어야 재연결/재구독이 가능하다.
        
3. **WebSocket 연결/관리 로직과 UI 업데이트는 철저히 분리해야 한다**
    - `dispatchMessage` + 개별 핸들러 구조는 이걸 가능하게 해 준 패턴이었다.
    - 나중에 `"order_book"`, `"trade"`, `"alert"` 같은 새로운 이벤트가 추가돼도
        
        `WSClient`는 그대로 두고, **핸들러만 새로 붙이면 된다.**
        
4. **중복 구독 방지는 성능뿐 아니라, 버그를 줄이는 데도 중요하다**
    - 동일한 데이터를 여러 번 subscribe하면,
    - UI에서 콜백이 2번씩, 3번씩 호출되는 미친 상황도 만들 수 있다.
    - `isFirst` 플래그 하나로 이런 문제를 싹 정리할 수 있었다.