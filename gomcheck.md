---
name: "gomcheck"
description: "토스증권 실시간 차트(거래량/거래대금/급상승 등) 상위 종목을 전수 추출해 지정 시각(기본 15시) 이후 호재·악재 공시와 뉴스를 대조해 리스트로 정리한다. \"gomcheck\", \"15시 이후 호재 종목 찾아줘\" 요청에 사용."
---

# gomcheck — 실시간 차트 상위 종목의 장 마감 후 호재 스캔

토스증권 실시간 차트에 뜬 종목 전부를 뽑아, **기준 시각(기본 오늘 15:00) 이후**에 나온 공시·뉴스를 전수 확인하고 호재 종목을 리스트로 만든다.

## 전제

- Claude in Chrome 브라우저 도구를 사용한다. 사용자 탭이 `tossinvest.com`에 있어야 한다.
- 작업용으로 **새 탭을 1개 열고**(DART·종목뉴스 순회용) 사용자 탭은 그대로 둔다. 끝나면 새 탭을 닫는다.
- 시작 시 `TaskCreate`로 3단계(① 종목 수집 ② 공시 확인 ③ 호재 판별) 작업 목록을 만든다.
- `TZ=Asia/Seoul date` 로 현재 시각을 확보한다. 뉴스가 상대시각("N시간 전")으로 표시되므로 환산 기준이 필요하다.

## 1단계 — 실시간 차트 종목 전수 추출

사용자 탭에서 원하는 탭(거래량/거래대금/급상승…)이 선택돼 있는지 스크린샷으로 확인한다. 리스트는 **가상 스크롤**이라 보이는 행만 DOM에 있다. 스크롤하며 누적 수집해야 100종목을 다 얻는다.

```js
// 1) 리스트 컨테이너 찾기 (클래스명은 수시로 바뀌므로 구조로 탐색)
function leaf(t){return Array.from(document.querySelectorAll('*')).filter(e=>e.children.length===0&&e.textContent.trim()===t);}
let p = leaf('<리스트 1위 종목명>')[0];
while(p && p.children.length < 50) p = p.parentElement;   // children ≈ 100 인 요소가 행 컨테이너
const container = p;
// 2) 스크롤 조상 찾기
let sc = container;
while(sc && sc !== document.body){
  if(sc.scrollHeight > sc.clientHeight + 50 && /auto|scroll/.test(getComputedStyle(sc).overflowY)) break;
  sc = sc.parentElement;
}
// 3) 스크롤하며 누적
window.__codes = {};
function grab(){
  Array.from(container.children).forEach(ch=>{
    const t = ch.innerText.replace(/\s*\n\s*/g,'|').trim().split('|');
    const a = ch.querySelector('a[href^="/stocks/"]');
    if(a && /^\d+$/.test(t[0]))
      window.__codes[t[0]] = {n:t[1], c:a.getAttribute('href').split('/')[2], chg:t[3], sector:t[8]||'', reason:t[9]||''};
  });
}
for(let y=0;y<=sc.scrollHeight;y+=250){ sc.scrollTop=y; await new Promise(r=>setTimeout(r,110)); grab(); }
sc.scrollTop = 0;
Object.keys(window.__codes).length;   // 100 이어야 함
```

행 텍스트는 `순위|종목명|현재가|등락률|거래량|시가총액|토스매도%|토스매수%|섹터|이유` 순이고, 종목코드는 `a[href="/stocks/A005930/order"]`에서 뽑는다.

**순위 변동 주의.** 실시간이라 수집 도중 종목이 교체된다. 처음 캡처한 목록과 나중 캡처를 **합집합**으로 다루고, 빠진 종목도 코드로 따로 조회한다. 최종 보고에 교체 사실을 한 줄 적는다.

## 2단계 — DART 당일 공시 전수 대조

작업 탭을 `https://dart.fss.or.kr/dsac001/mainAll.do` 로 이동시킨 뒤 **같은 출처에서** fetch 한다(다른 탭에서 하면 CORS 차단).

```js
async function page(n){
  const r = await fetch('https://dart.fss.or.kr/dsac001/mainAll.do?selectDate=YYYYMMDD&currentPage='+n);
  const d = new DOMParser().parseFromString(await r.text(),'text/html');
  return Array.from(d.querySelectorAll('table tbody tr'))
    .map(tr=>Array.from(tr.querySelectorAll('td')).map(x=>x.innerText.replace(/\s+/g,' ').trim()))
    .filter(a=>a.length>=3);
}
const all=[]; for(let n=1;n<=6;n++) all.push(...await page(n));   // 6페이지면 대략 14:20 이후까지 커버
window.__dart = all.filter(r=>/^\d\d:\d\d$/.test(r[0]) && r[0] >= '15:00');
```

행은 `[시간, '코 회사명', 보고서명, 제출인, 접수일자, 비고]`.

**대조 2종을 모두 돌린다.**

1. 정확 매칭 — 회사명에서 시장 접두사(`유/코/넥/기/채`)와 뒤의 `IR` 을 떼고 종목명과 비교.
2. 호재 유형 전체 추출 — 종목명과 무관하게 아래 정규식으로 뽑아 눈으로 한 번 더 훑는다 (종목명 표기 차이로 1번에서 놓치는 경우 대비).

```js
const 호재 = /단일판매|공급계약|수주|자기주식취득|무상증자|신규시설투자|영업실적|손익구조|배당결정|특허|기술이전|품목허가|임상|주식분할|자사주/;
const 악재 = /유상증자|전환사채권발행|신주인수권부사채|자본으로인정되는채무증권|소송등의제기|관리종목|상장폐지|감자|최대주주변경/;
```

`[기재정정]` 건은 **반드시 원문을 열어 변경 내용을 확인한다.** 금액 몇 백만 원 정정 같은 무의미한 건이 섞인다. 원문은 `https://dart.fss.or.kr/dsaf001/main.do?rcpNo=<접수번호>` 이고 본문이 iframe 안에 있으므로 `document.querySelector('iframe').contentDocument.body.innerText` 로 읽는다. 접수번호는 목록의 `a[href*="rcpNo"]` 에서 얻는다.

## 3단계 — 종목별 뉴스 전수 스캔

토스는 Next.js SPA다. **`window.next.router.push()` 로 클라이언트 라우팅**하면 전체 페이지 로드 없이 종목을 넘길 수 있어 100종목도 수 분이면 끝난다.

```js
window.__R = {};
window.__scan = async function(list, a, b){
  const re = /(\d+)\s*(분|시간)\s*전/;
  for(const {c:code, n:name} of list.slice(a,b)){
    try{
      await window.next.router.push('/stocks/'+code+'/news');
      await new Promise(x=>setTimeout(x,1500));
      const out=[];
      Array.from(document.querySelectorAll('span'))
        .filter(e=>e.children.length===0 && re.test(e.textContent))
        .forEach(e=>{
          const m=e.textContent.match(re);
          const mins = m[2]==='분' ? +m[1] : +m[1]*60;
          if(mins <= CUTOFF_MIN){                 // CUTOFF_MIN = 지금 - 기준시각 (분)
            let p=e,t='';
            for(let i=0;i<6;i++){ p=p.parentElement; if(!p)break; if(p.innerText.length>40){ t=p.innerText.split('\n')[0]; break; } }
            out.push(e.textContent.trim()+' || '+t.slice(0,70));
          }
        });
      window.__R[name]=out;
    }catch(err){ window.__R[name]=['ERR']; }
  }
  return Object.keys(window.__R).length;
};
```

- **한 번에 15~20종목씩** 끊어 호출한다. 그 이상이면 javascript_tool이 타임아웃 난다 (실패해도 루프는 끝까지 돌아 `window.__R`에 남는 경우가 많으니, 에러가 나면 바로 재실행하지 말고 `Object.keys(window.__R).length` 부터 확인한다).
- 뉴스는 **최신순** 정렬이 기본이다. 상대시각이라 경계가 뭉툭하다: 19:57 기준 "5시간 전"은 14:57이라 15시 **이전**이다. 경계에 걸린 건은 호재 목록에 넣지 말고 "경계선"으로 따로 적는다.

### 시황 기사 걸러내기

종목 뉴스에는 전체 시황·수급표가 잔뜩 섞인다. 반드시 제외한다.

```js
const skip = /^\[표\]|상위종목|순매수도|마감체크|마감시황|시황종합|마켓뷰|^코스피|^코스닥|코스피,|코스닥,|환율|국고채|다이제스트|기업 공시|\[부고\]|인사\]|증시/;
```

남은 기사 중 **제목에 종목명이 들어가거나** `특징주|급등|신고가|수주|계약|공급|실적|승인|목표가|등급` 이 들어간 것만 실질 재료로 본다.

## 4단계 — 호재 판별 및 보고

호재로 올릴 것: 수주·공급계약, 실적 서프라이즈·목표가 상향, 신용등급 상향, 정책/규제 수혜, 품목허가·임상 성공, 자사주 취득·소각, 오버행 해소(자기 CB 만기 전 취득), 수요 급증 보도.

악재로 따로 경고할 것: 유상증자·CB·BW·영구채 발행, 소송, 관리종목·상장폐지 우려, 대주주 매도, 해킹·사고, 업황 둔화 전망.

### 출력 형식

1. **호재 표** — `종목 | 시각 | 내용` (시각은 상대시각을 절대시각으로 환산해 `~16:00` 형태로)
2. **악재 주의 종목** — 글머리표
3. **참고** — ① DART 몇 건 중 몇 건이 해당됐는지 ② 경계선(15시 직전) 재료 ③ 재료 없는 종목 수 ④ 실시간 순위 교체 사실
4. 마지막에 투자 조언이 아니라는 점과 원문 공시 확인 권고를 한 줄 덧붙인다 (Claude는 투자자문가가 아니다).

## 막히는 지점 (미리 알고 피할 것)

- **finance.naver.com 은 차단된다.** 브라우저 navigate도, WebFetch도 실패한다. 재시도하지 말고 DART + 토스 뉴스로 간다.
- **교차출처 `fetch(..., {credentials:'include'})` 는 거부된다.** `wts-info-api.tossinvest.com` 뉴스 API를 직접 부르면 `invalid-client-state` 400이 뜨고, 쿠키를 붙이려 하면 권한 거부된다. 우회하지 말고 3단계의 라우터 순회를 쓴다.
- `performance.getEntriesByType('resource')` 로 URL 전체를 찍으면 쿼리스트링 때문에 블록된다. `.split('?')[0]` 으로 잘라서 본다. `outerHTML` 덤프도 같은 이유로 막히니 속성만 골라 출력한다.
- 이데일리 "N일 장 마감 후 주요 종목뉴스" 류를 검색으로 찾으면 **과거 연도 기사**가 걸린다. 반드시 기사 작성 연도를 확인한다.
- 토스 서버 HTML(`fetch('/stocks/.../news')`)에는 뉴스 데이터가 없다. 클라이언트 렌더링이므로 DOM에서 읽어야 한다.