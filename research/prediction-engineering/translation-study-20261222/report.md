# LocalSecureKeyboard R16 rev.02 실시간 양방향 통역 개선 연구 최종보고서
2026-12-22 | 한국어 ↔ 영국식 영어(en-GB) | 01·04·07시 연구 및 10시 종합

## 1. 최종 결론
실제 영국인/한국어 화자의 음성, Android 실기기, GPT 서버, 신경망 ASR/MT는 이용하지 못했다. 따라서 **실제품 최선 엔진이나 1초 통역 성능을 입증하지 못했다.** 이번에 입증한 것은 Python 상태/정확 캐시 로직의 재현성과 합성 파형에서의 일부 음향 처리 성능, 그리고 명시적 가정하에서 병목이 어떻게 발생하는가이다. 

가장 현실적인 R16 개선은 예측에 의존하지 않고 **① 양방향 수음 상태 복구 및 원문 누락 원인 계측 → ② en-GB/ko-KR 명시 방향과 짧은 대답 처리 → ③ 확정 원문과 문맥을 확인하는 로컬 문장 캐시(선택) + GPT 기본 → ④ 입력·번역·출력 큐 분리 → ⑤ 신뢰도가 확인된 구간만 TTS** 순으로 적용하는 것이다. 스피커에서 양방향 동시 입력·출력은 AEC 실기기 시험 통과 전 금지; 헤드셋/버튼 교대 및 문자 먼저 출력 모드로 검증한다.

추천 후보는 07시 모형의 book_w1(현재 직렬 제약에 맞는 시작점) 또는 book_w2(공급자 동시 처리와 요율제한 확인 후). 네트워크 느림에 두 작업자가 효과적인 조건이 있었지만 기존 R16의 GPT 경로는 동시 요청을 거절한다. 사용자가 GPT번역을 원했으므로 로컬 MT를 기본 엔진으로 교체하지 않는다. 선택적 검증된 사전은 번역 엔진을 통째로 바꾸는 것이 아니다. 주파수 예측은 단어 후보의 보조 신호로만 채택하고 실제 번역이 맞다는 확인 없이 음성 출력하는 방식은 제외한다.

## 2. 자료 및 실행 내역
- 기존 00시 자료 두 개: 278,400 지연 모형 평가, 288,000 예측 정책 평가 및 합성 음성 135개; 기존 168.2ms는 반복률에 의존한 모델 값으로 철회/재해석. 예측 모형의 주제 정답 노출, 학습 화자 중복을 개선함.
- 01 Research: 실제 합성 음성 576개에 55,296 VAD 조건 평가(중복 파형). 문헌 조사와 R16 Java 소스 검사. 48문장 조각 TTS 파일 생성 host p50/p95 144.46/236.02ms. host 연산/파일 생성은 Android 음성 시작 지연이 아니다.
- 01B Context: 804,960 텍스트/N-best/캐시/문맥 예측 가정 평가, 164 합성 파형 및 1,568 prefix-method 비교. 분리된 dev/test 표현 스타일이나 동일 의도군 및 인공 후보 점수에 한정.
- 04 Pipeline: 134,400 이산 이벤트 평가 (3.122초 host); 1,920 개 합성 파형-정책 평가(320개 파형, 6.96초); 20,000 셔플 순서/오래된 콜백 테스트; 100,000 실제 해시맵 조회. 숫자 템플릿 1,440왕복은 기본 OFF(실제 인식 아님).
- 07 StressHoldout: 684,000 이산 이벤트 평가(10환경×19정책×12세션×300턴, host 10.88초/7.622초); 85,000 별도 seed 검증, 66 새 양방향 원문 exact cache reject; 합성 음성 종료 5,040 평가(240+240파형, 두 독립 seed이나 동일 문장군 재사용), AEC 648 평가(216 혼합 파형), DTW 1,632 평가(138 파형). 01B+04+07 새 합성 텍스트/이벤트 주 시험 1,623,360 turn-policy 평가 — 고유 문장/사람 수 아님. 이전/재실행/단위 테스트/파형 조건은 이 합계 제외.
- 10시 종합: Library에서 7개 ZIP 복구, 모두 unzip 무결성 통과. 07 stress/validate, 04 regression/guard/phrasebook 재실행(연구용 복사본만). 07 결과는 원래 CSV SHA-256과 재실행 후 동일. host 8.523초 및 전체 Python RSS 38,400KiB. 실제 20,000 guard 재검증 0.1857초, 100,000 lookup 0.03669초(평균 .3669µs; 실제 휴대폰 시간 아님). revalidation 폴더에 증거 보존. 기존 APK·Java 코드 변경/배포 없음. 추가 유료 API 및 사용자 실제 대화 저장 없음. 각 단계의 실행 시간은 프로그램 실행 시간이지 몇 시간 계속 CPU를 가동했다는 뜻이 아니다.

## 3. 기존 R16 병목(소스 확인 결과, 실기기 재현 아님)
|항목|소스|진단|
|---|---|---|
|부분 인식|VoiceActivity.java 120–121, 291, 308–324|EXTRA_PARTIAL_RESULTS=false; final 콜백으로만 원문 큐 등록|
|입력 공백|269–277, 345–347, 413–430|TTS 중 수음 중지, 끝난 뒤 650ms 재시작 타이머. 인식기 실제 준비시간 추가. 이 때문에 번역 동안 아직 발화하지 않은 음성은 RAM 큐에 존재하지 않음.|
|방향|VoiceDirection.java, VoicePair.java|자동 방향의 한글 2자/Latin 3자 조건에서 네/예/응/OK/No 등 보류 가능. 기본 영어 en-US 및 언어 일치 지역 대체 문제.|
|GPT|VoiceActivity.java 362–407, PlanSession.java 238–255|하나의 worker, INFERENCE.compareAndSet 전역 동시성 거절, 스트림 응답 미리보기 후 전체 결과 TTS. 요청 전역 active 연결도 단일.|
|측정|VoiceActivity.java 51, 400|TTS onStart 비어 있음. lastLatency는 item.received 이후 GPT 종료, 발화 시작/끝/실제 음성 시작 미포함.|
|대기/실패|VoiceQueue.java, VoiceActivity.java 277, 335, 349|원문 텍스트 32건/32768자. 20초 인식 강제 종료 및 5초 result deadline. 실제 정상 지연으로 취급하지 않음.|
|UK 스타일|VoicePair.java, Gateway.java|en-GB 음성 선택과 영국식 번역 프롬프트 보장 별개. 실제 언어팩 확인 필요.|

사용자 증상(한 번만 번역, 상대측 한국어 미동작)의 가능한 원인이지 확증은 아니다. direction 21개 인공 대조 케이스 기존 7정답/1오방향/13보류에서 짧은 한국어 allow 후보 10/0/11. 불명확한 언어감지 결과는 사용자 확인 또는 방향 버튼 제공, 시간 제한 후 원래의 대화 상태를 정상 재개해야 한다. 자동 언어 감지는 화자 구분이 아니다.

## 4. 07시 장기 대화 가정 기반 비교표
아래는 실제 ASR/MT/GPT/TTS 엔진을 실행하지 않은 **같은 합성 데이터 모형**. 정책당 3600턴, 평균 원 발화 2.0327초, 발화 간격 .747초, 신규 문장 설정 85%, ASR 오류4.5%, 방향불명2%, guard 오류 탐지80% 및 오탐2.5% 가정, endpoint+ASR .75초, GPT .55+.23×발화길이 및 지터, TTS setup .10초 + 길이×ratio .95. R16_like는 수음 시간 밖 발화 전체 누락 가정; continuous는 수음/화자 분리 성공 가정. 현재 R16의 실측 누락률은 아님.

표의 네 시간 열은 첫 확정 번역 텍스트 또는 첫 TTS음성의 지연 p50/p95(초), 각각 **원래 발화 시작/원래 발화 종료를 기준으로** 측정했다. TTS 종료 기준은 TTS가 끝난 시간이 아니라 원 발화 끝 기준 번역 음성 시작이다. 성공적으로 출력된 부분집합만 latency에 포함, 완료되지 않은 건은 별도로 표시. 정답+오역+미완료=전체100%(반올림). 정답/오역은 모형의 인식오류·의미 불일치 라벨, 실제 번역 정확도/WER 아님. API는 모형 요청 건수(재시도 포함); 실제 외부 API 0회.

|정책|텍스트 시작|텍스트 종료|TTS 시작|TTS 종료|정답%|오역%|미완료%|음성 제공%|요청/턴|
|---|---|---|---|---|---:|---:|---:|---:|---:|
|R16_like|3.82/5.00|1.78/2.65|3.92/5.09|1.88/2.76|32.64|1.56|65.81|34.19|0.3481|
|full_w1|3.86/5.08|1.79/2.78|4.09/5.42|2.02/3.25|93.61|4.36|2.03|97.97|0.9994|
|guard_w2_no_book|3.85/5.05|1.78/2.75|4.08/5.37|2.01/3.17|91.56|0.75|7.69|92.31|0.9414|
|book_w1|3.82/5.07|1.74/2.76|4.06/5.38|1.98/3.21|91.56|0.75|7.69|92.31|0.8339|
|book_w2|3.81/5.05|1.74/2.74|4.06/5.37|1.98/3.17|91.56|0.75|7.69|92.31|0.8339|
|book_w4|3.81/5.05|1.74/2.74|4.06/5.37|1.98/3.17|91.56|0.75|7.69|92.31|0.8339|
|spec_w2|3.60/4.93|1.55/2.63|3.88/5.29|1.84/3.09|91.56|0.75|7.69|92.31|0.99|
|unsafe_early|3.42/4.83|1.38/2.55|3.74/5.21|1.71/3.04|76.78|15.53|7.69|92.31|0.8503|
|audio_budget2|3.81/5.05|1.74/2.74|4.04/5.23|1.97/3.00|91.56|0.75|7.69|91.22|0.8339|
|audio_budget4|3.81/5.05|1.74/2.74|4.06/5.37|1.98/3.17|91.56|0.75|7.69|92.31|0.8339|

정책 해석: R16_like=기존 수음 중단/최종 번역 모형, full_w1=연속 수음+GPT 직렬(guard 없음), guard_w2_no_book=검증+2worker(캐시 없음), book_w1/w2/w4=검증+정확 원문 사전+GPT 작업자 수, spec_w2=최종 원문/방향/context revision 동일일 때만 요청재사용(그 전 결과 격리), unsafe_early=불일치도 허용하는 위험한 대조군, audio_budget=대기시간 예산 이상은 명시적 text-only. 정상 book_w1/2가 92.306% 완료, 0.750% 오역인 대신 7.694% 미완료(대부분 재확인). guard가 실제로 이 오류를 검출하는 성능은 입증되지 않았다. 양방향 전체 대비 정답 book_w2 KO 원문 92.167%, en-GB 원문 90.944%(모형).
- 동일 guard/no_book 대비 book_w2 요청 .9414→.8339(11.4%↓), 발화끝 첫 텍스트 중앙값 1.785→1.739초(46ms↓). R16_like보다 요청이 늘어나는 이유는 입력 복구로 처리 발화가 늘기 때문.
- spec_w2는 book_w2보다 첫 텍스트 185ms, 첫 음성 140ms 개선되나 호출 18.7% 증가. confidence 조건 .45→.90에 따라 1.2056→.8789회/턴, 텍스트 중앙값 1.378→1.675초. 느린 네트워크에서는 더 느림. 기본 OFF.
- context revision을 무시한 spec은 오역3.333%, 불일치 허용 unsafe 15.528% (각 가정). 주파수 및 부분 문자만으로 확정하지 말 것.

## 5. 조건별 Pareto 후보 (모형; 발화 종료 기준 p95, 초)
|조건|정책|텍스트 완료%|전체턴 오역%|첫 텍스트 p95|첫 음성 p95|음성 제공%|호출/턴|
|---|---|---:|---:|---:|---:|---:|---:|
|느린망|book_w1|84.25|0.83|124.51|126.19|84.25|.8036|
|느린망|book_w2|91.69|0.92|12.97|18.04|91.69|.8847|
|느린망|book_w4|91.69|0.92|11.99|17.53|91.69|.8847|
|느린망|spec_w2|91.69|0.92|14.20|20.01|91.69|.9822|
|저성능(3배)|book_w2|89.53|1.72|4.35|5.27|89.53|.8861|
|잡음/echo|book_w2|75.44|4.06|2.71|3.13|75.44|.6936|
|긴 음성 출력|book_w2|91.89|0.86|2.82|229.50|91.89|.9053|
|긴 음성 출력|audio_budget4|91.89|0.86|2.82|5.92|65.53|.9053|
|복합 극한|book_w2|69.11|4.92|18.61|88.18|69.11|.7964|
|복합 극한|audio_budget4|69.11|4.92|18.61|21.09|47.58|.7964|
|반복 문장|book_w2|92.00|0.67|2.29|2.75|92.00|.2739|
|신규100%|book_w2|91.92|1.11|2.77|3.32|91.92|.9403|

표는 조건부 후보이며 실제 2·4개 GPT 동시 실행은 미검증. 느린 망 1worker overflow7.5%→2worker 0% 가정. 4worker 추가 효과는 작아 기기·서버 부담 확인 전 2 초과 권장 안 함. 길어진 음성 출력에서 audio_budget4는 전체 26.36%p가 음성에서 텍스트-only로 전환, 텍스트 완료률은 유지. '모든 발화 동시 음성'이 필요한 경우에는 발화 간 휴식 또는 헤드셋/별도 출력 등 다른 해법 필요. 반복 문장 2356/3600 사전 hit, 신규100% hit 0. 107개 비지배 행은 5개 목적(음성 p95, 오역, 미완료, 호출량, 음성 미제공)을 함께 최적화한 결과; 동일 지표의 정책 중복 가능. text-only 및 unsafe/context-blind는 제외. 전체 190행 tables/stress_summary.csv 및 tables/pareto.csv 참조. 

## 6. 사용자 아이디어에 대한 독립 검토
### 상황·장소·지난 대화 예측
01B 모형에서 상황 선택이 정확할 때 주제 Top1 19.70→68.64%, 완전 문장 Top1 4.44→6.77%. 오선택30%, 문맥 전환20%, 신규50%에서 과거 포함 완전 문장 Top1 1.26%, global 1.72%. 주제 상관관계를 인공 생성했으므로 실제 인식 성능 증명 아님. N-best 재순위는 acoustic 53.64→adaptive54.60%의 작은 개선과 critical 반대 후보 19.50→20.86% 증가. 실제 문맥 편향의 효과는 상황·용어 보조에 한정해서 검증. 
정확 원문 캐시조차 문맥이 달라지면 오역: exact+direction 추가 오류1.061%/hit4.495%, revision 추가 오류.202%/hit.657%, 미리 정의한 모호 표현회피+revision 추가오류0/hit.253%(인공 조건, 미지의 모호성에는 무효). 
07 신규 가족 holdout 및 66 reject 확인. 실제 제품 키는 **세션 epoch+화자/방향+원문 정확히(부정·수치·단위·방향·구두점 보존)+문맥 revision+용어 버전+locale/style+모델/프롬프트 버전**. 원문 확정 이전에는 후보만 RAM에 준비. 선택적 사전은 맥락 독립적 인사/감사 등 수기 검증 문장만. GPT 이전 결과 캐시는 의미 모호하면 우회, 대화 종료시 clear. GPS, 개인 식별 정보, 실제 대화 디스크 기록 사용하지 않음.
### 음소·주파수 후보
07 실제 합성 파형 12개 등록 대조 문장, dev30/test108(known72/unknown36, 새 음색 rms/slt). p50 host 검색(ms), 특징 추출/대기 제외:
|발화 경과|평균 스펙트럼 Top1|시간 MFCC Top1|DTW Top1|DTW Top3|DTW 승인 정/오|DTW 검색 p50|
|---|---:|---:|---:|---:|---|---:|
|0.6초|11.11%|27.78%|33.33%|56.94%|2/0|7.27ms|
|1.2초|11.27%|38.03%|40.85%|61.97%|3/0|24.22ms|
|전체|16.67%|40.28%|50.00%|68.06%|9/0|38.32ms|
두 template은 동일 순위/score, 검색 시간 약 2배. MFCC 전체는 잘못 승인2건. DTW 0오승인이라 해도 승인 2~9건뿐. 등록 후보에서만 비교한 수치, 실제 화자·음성 인식률 아님. 초기에 후보 순위만 보조할 수 있으나 말끝 부정·숫자·방향은 미래 음성이 들어오기 전에는 구분 불가. 단순 FFT 대역 접두사로 번역 확정 불가. 음소/서브워드 확률과 ASR의 contextual bias 결합 연구가 더 유망하다.
### VAD/endpoint
01 합성 white/hum 등에서 spectral 5dB/900ms 성공86.57%, 04 87.188%이나 07 다른 가족·pink/babble/step holdout 전체15%, miss80%, clean75%. 이전의 높은 성공율을 실제 카페에 외삽할 수 없음.
04 soft360/hard900: 유효 준비 lead p50 540ms, 취소39.286%; soft200/hard900: lead700ms, 취소66.528%. 이는 계산을 미리 할 수 있는 시간이지 번역이 빨라진 실측 시간이 아님. hard500 조기51.562%. 
07 adaptive energy: 개발에서 선택한 4dB/1200ms, test120개 고정55.83%→적응70.83%, 조기4.17→2.5%, miss40→26.67%, 성공건 지연 p50/p95 1.105/1.215초. babble 성공 8.33%. 1200ms가 절대적으로 안전하지도 빠르지도 않다. 360ms는 준비 신호(외부 요청/출력 없음), endpoint hard는 ASR final/안정 prefix 및 의미 확인 결합.
### 스피커 반향/AEC
216 혼합 파형에서 raw echo-only 오검출 약97%, 고정 reference 방식 72.94%/경로변경90.30%, mute near recall12.85%. 고정 reference near recall98.34%이나 출력 소리도 여전히 음성으로 검출됨. 실제 앱에서 full-duplex 안전성 확인 실패/미확정. 헤드셋/교대 버튼 기본, Android AEC 실제 AudioRecord session 및 echo reference/경로 변동을 검증. 겹치는 두 사람 음성은 별도 화자 분리/화자 지정 필요.

## 7. 기술 채택/보류/폐기
|기술|결정|근거|
|---|---|---|
|방향별 상태, epoch+capture turn ID, stale/duplicate 방지|우선 채택|20k 순서 및 85k 검증 PASS; 실기기 동시성 별도|
|ko-KR/en-GB 및 지역 유지, 짧은 대답 명시 방향|우선 채택|소스에서 en-US/짧은 문자 조건 확인|
|부분 전사 표시+최종 확인|우선 채택 후보|수정 가능한 화면과 수정 불가 오디오 분리|
|상황·장소·화자별 용어 후보|옵션|주제 예측 보조, 완성 문장 예측 실익 낮음|
|정확 사전/세션 캐시|옵션|반복에서 유리, 신규에서 0; 문맥/ASR 오류 주의|
|soft360ms 준비|실험|재개시 취소. 외부 호출·음성 금지|
|적응 VAD/실제 스트리밍 ASR|실험|합성 noise holdout 개선이나 부족. segmented 지원에 의존|
|1→2 GPT worker, admission/backpressure|조건부|느린망 모형에서 개선; 기존 PlanSession 구조 변경·서버 병렬 지원 필요|
|안정 의미 절분할/wait-k|실험|04 가정 첫 TTS 시작3.11초/오역2.25%; 위험 탐지90% 오라클 가정. 한국어 어순·부정 문제|
|로컬 MT+GPT|실험|04 assumed 최초 audio2.39초/오역6.625%, 모델 자체 안 돌림. GPT 기본 선호 유지|
|TTS 준비/기한 관리/재생 버튼|조건부|음성 처리량이 한계, 출력 보류는 사용자에게 명시|
|스펙트럼/DTW 직접 번역|폐기|후보 순위 제한, 신뢰도 부족|
|문장 예측으로 즉시 TTS|폐기|15.53~19.13% 가상 오역, 수정 불가|
|GPT 선제 요청|기본 OFF|신규/혼잡 시 호출·지연 증가|
|raw audio cloud 직접 s2s|보류|기존 GPT 텍스트 경로 및 개인정보/비용과 별개, 미검증|
|고정 짧은 silence로 강제 final|폐기|조기 종료 또는 miss 심각|
|스피커 mute만으로 연속 수음|폐기|상대 음성 손실, AEC 미해결|

## 8. 구현 블록도(연구 설계, 아직 앱 변경 아님)
```text
[상황/장소/화자 수동 태그(옵션)] ──> [용어 prior/RAM 후보]
                                           │ 보조만
[Mic / AudioRecord / 적합성 검사] ──> [ASR ko-KR / en-GB]
     │ PCM ring (지원시)                   │ partial + final/segment
     └──── [AEC: 실기기 검증 시만]         ▼
                         [soft endpoint / prefix 안정화]
                              │                 │ tentative
                              │                 └──> [수정 가능 원문 자막]
                              ▼
          [화자·언어·의미·숫자/부정/단위 확인 / epoch+turn ID]
                 │불확실                    │확정 원문
                 ▼                          ▼
            [재확인/재발화]       [세션 revision/정확 캐시 검사]
                                          /        \
                                     검증 hit       miss
                                       │      [GPT final queue]
                                       │       1worker, 조건부 2
                                       └──────┬─────┘
                                              ▼
                      [순서/중복/기한 검증 → 번역 확정 텍스트]
                                              │
                         [오디오 대기/기한 + TTS locale 검사]
                               /                         \
                         정상 TTS                  지연/혼잡
                      [실제 first audio]        [텍스트 즉시 + 재생 선택]
                               │
                      스피커 모드: 재수음 준비 확인
                      헤드셋/AEC 검증: 입력 별도 지속
```
부분 원문은 번역이 아니라 ASR 자막. GPT 스트리밍 delta는 임시 번역(회색/수정 가능)로 분리. 확정 음성은 동일 epoch/turn/direction/revision/current key로 검증한 결과만. 숫자/부정/방향은 임시 출력 금지, 모호하면 재확인. 원문 전체 final이 와도 인식 오류가 없다는 뜻은 아님.

## 9. 지연의 실질 한계와 자원
일괄 번역 첫 TTS 지연 = 발화 길이 + endpoint + ASR final + 번역 큐 + 네트워크/생성 + TTS 큐 + TTS startup. 부분 처리시 말하는 시간과 병렬화할 수 있으나 의미를 뒤집는 표현 도착 전에는 확정 불가능. 말끝 기준과 시작 기준은 독립 분포이므로 p50을 단순 차감해서 실제 발화시간을 추정하지 않는다.
- 04 모형 local MT에서 첫 음성 발화끝 p50 .856초 / 시작2.393초는 가정. 기존 zero-compute oracle의 시작 중앙값1.198/1.296초도 특정 인공 문장군의 의미증거 가정 하한이다. 전체 실제 통역에 보편적인 한계치 없음. 논문 모델별 상대 지연은 실제 휴대폰 end-to-end와 다름.
- 07 audio_long 평균 원문2.0715초, 간격 .1137초, 음성 서비스3.2128초. offered 부하=1.4705, 검증된 턴만도1.3526(서비스율<도착율); 계속 재생하면 대기는 발산. 모두 음성을 들으려면 이 가정에서 평균 간격 최소1.1413초 또는 더 빠른/짧은 TTS/다른 채널. 출력 드롭이 아니라 명시 선택, 원문·번역 텍스트를 큐에 보존.
- 04 실제 host 26쌍 사전+문자열 약14930B, 32개×1023 한글 pending peak 78476B, 전체 Python RSS12288KiB. 100k exact lookup 평균 .3769µs, 10시 재실행 .3669µs. 이는 해시맵 연산만.
- PCM 16kHz×16bit mono=32,000 B/s; 5s=160kB, 10s=320kB(산술, 버퍼 겹침/모델/객체 제외). max32 text requests/32768문자 cap부터, PCM ring은 입력 고유 ID 및 overflow 명시. 모델 가중치/decoder state는 이 수치에 미포함.
- 07 전체 Python stress RSS 약37.5MiB, 이전 반복 38,272KiB. 실제 CPU 시간/전력/온도/사용자 폰 RAM 한계는 미측정; phase01 host TTS 144/236ms 전체 WAV 합성, actual TTS startup 아님. DTW/search/VAD CPU는 host만. 로컬 MT·ASR 모델 크기, CPU/RAM, 전력/thermal throttling은 실기기 확인 전 판단 보류.

## 10. 다음 버전 적용 및 승인 기준(제안값, 보장 아님)
사용자 버전 규칙: 오류 수정만 rev.03 후보, 새 기능은 R17 후보. 이번 연구에서 실제 빌드 없음.
1. rev.03 후보: 입력·재시작 로그, 에러 복구, 명시 방향 및 짧은 답변 처리, en-GB 언어팩 TTS/ASR 및 GPT locale, 기존 GPT 직렬 보존. onReadyForSpeech/onBeginningOfSpeech/onEndOfSpeech/onResults/onError/tts.onStart/onDone event에 epoch/turn/direction 단조 timestamp. 마이크 off 정책 존중(다른 앱 권한 변경 안 함).
2. R17 후보: 지원 여부 검증 후 partial/segmented 인식 사용. 캡처/번역/출력 분리, 헤드셋 우선, 순서 보장, bounded queue 및 명시 overflow/재질문. 편집 가능한 partial 원문 자막. 상황/장소 옵션은 정보 수집 없이 사용자 선택. 검증된 사전 OFF 기본 선택지.
3. R17 후속 후보: local 스트리밍 ASR(시작/정지/언어 전환/CPU), 의미 절분할, 적응 endpoint, 혼잡제어 및 TTS 구간 재생. 병렬 API 지원·요율 및 비용 승인 없이 서버 호출 늘리지 않음. 번역 엔진은 기존 GPT 유지, 로컬 MT 별도 offline 테스트(옵션). 
4. R16 기준 및 후보 동일 입력 A/B: 실제 동의된 테스트 전용 녹음(사용자 실제 대화 저장 금지), 100문장/방향 이상; 30 짧은 답, 30 부정·숫자·방향·단위, 긴 복문 및 주제 전환 포함, 새 화자/UK accents·한국어 화자 각 3명 이상 목표, 300턴 반복, 기기/망/잡음/헤드셋/스피커 단독 분리. 상황 오선택 0/30/50%, 실제 새 문장 비율. 사용자 단말 제공 없으면 이번처럼 합성까지만.
5. 측정: 물리 음성 시작/끝(동기화한 시험 재생 원본 및 외부 측정) → 첫 ASR partial/final → GPT submit/first delta/end → 번역 확정 → 실제 TTS first sound/end. API onStart는 실제 음향이 아닌 proxy. 정답 분모는 전체 발화, 오류/누락/보류/중복/오방향/순서/조기 노출 분리. WER/CER 및 양방향 human adequacy, 영국식 표현, critical 숫자·부정·방향 정확도. CPU(avg/peak), PSS/RSS, mWh/min 및 15/30분 발열/throttling, 요청수/재시도, 네트워크 RTT, ring overflow. 실제 배터리는 에너지 측정/충전 상태 통제.
6. 합격 기준 제안: 실측 baseline보다 발화 종료 기준 p50/p95 개선(우선 목표1.5/3초 텍스트, 2/4초 첫 오디오, 정상망/짧은 발화, 연구 가정에서 설정한 목표이지 보장 아님), 양방향 300턴에서 silent loss≤1% 및 중복/옛 콜백0, 중요 단어 오류가 baseline보다 증가하지 않음, 보류도 누락과 따로 전수 집계. 전체 정확도 하락 없이 개선, 배터리/열 허용범위는 실제 단말 결과로 결정. 만족할 때만 다음 릴리스 활성화; 실패 시 안전한 full-final/교대 모드 복구. 

## 11. 주요 논문·공식 문서(실험 시 검토한 자료)
각 링크의 연구 대상/평가 지연 정의가 다르기 때문에 R16 속도로 전용하지 않음. 01 Research/기존 latency README에 더 많은 출처 및 당시 검토 기록.
- Android SpeechRecognizer: https://developer.android.com/reference/android/speech/SpeechRecognizer (대개 서비스 인식; 연속 사용 권장되지 않음, on-device 별도 검사)
- RecognizerIntent: https://developer.android.com/reference/android/speech/RecognizerIntent (API33 segment/bias/audio-source, 공급자 지원 조건)
- RecognitionListener: https://developer.android.com/reference/android/speech/RecognitionListener
- Android TTS callback: https://developer.android.com/reference/android/speech/tts/UtteranceProgressListener (onAudioAvailable과 onStart 구분)
- Android AEC: https://developer.android.com/reference/android/media/audiofx/AcousticEchoCanceler.html (AudioRecord session 연결 및 사용 가능 여부)
- Emformer: https://arxiv.org/abs/2010.10759 (가용 왼쪽 문맥 cache)
- CTC dynamic latency: https://arxiv.org/abs/2203.15613
- RNN-T endpoint: https://arxiv.org/abs/2505.17070
- FastEmit: https://research.google/pubs/fastemit-low-latency-streaming-asr-with-sequence-level-emission-regularization/
- Contextual prediction: https://research.google/pubs/contextual-prediction-models-for-speech-recognition/
- Phoneme contextualization: https://research.google/pubs/phoneme-based-contextualization-for-cross-lingual-speech-recognition-in-end-to-end-models/
- STACL wait-k: https://aclanthology.org/P19-1289/ (문장 순서 및 지연 제어)
- SimulEval: https://aclanthology.org/2020.emnlp-demos.19/
- Re-translation vs streaming: https://aclanthology.org/2020.iwslt-1.27/ (수정 가능한 자막)
- SeamlessStreaming: https://arxiv.org/abs/2312.05187 (다국어 adaptive read/write)
- WhisperStreaming: https://arxiv.org/abs/2307.14743 (local agreement)
- sherpa-onnx streaming transducer: https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/index.html (한국어/영어 후보; 단말 성능 및 라이선스 확인)
- Local MT: https://developers.google.com/ml-kit/language/translation ; https://aihub.qualcomm.com/mobile/models/opus_mt_ko_en ; https://aihub.qualcomm.com/mobile/models/opus_mt_en_ko (모델 후보, 실기기 미검증/기본 GPT 유지)
- Speculative decoding: https://arxiv.org/abs/2211.17192 (서버 토큰 내부 검증 방식; 앱 요청 prefetch와 다름)
- VoXtream: https://arxiv.org/abs/2509.15969 (streaming TTS 모델, GPU 논문 지연)
- StreamSpeech: https://aclanthology.org/2024.acl-long.485/
- 사용자 기존 GPT 경로 외 direct realtime audio 후보(연구만): https://developers.openai.com/api/docs/guides/realtime-translation . 추가 유료 호출 하지 않음.

## 12. ZIP 안내와 재현
previous/ 에 저장됐던 6개 연구 ZIP 원본(00시 2개, 01·01B·04·07). 원본 앱 소스 ZIP은 변경하지 않았으며 해시와 Library 식별자는 revalidation/source_archive_sha256.txt 및 각 연구 README에 기록; 연구 ZIP에는 APK/원본 앱 소스/자격증명 중복 포함 안 함. tables/ 핵심 CSV를 복사해 비교 편의 제공. aggregate.py 실행하면 normal_table.md 내용을 다시 산출한다. revalidation/ 10시 재검증 결과, 비교 해시 포함. 각 ZIP 내부 README의 명령으로 원자료 재생성(일부 host 시간만 달라짐).
