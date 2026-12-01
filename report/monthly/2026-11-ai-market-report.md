# 2026년 11월 AI 시장·기업·정책·기술 및 인프라 운영기술 월간보고서

> 분석대상: 2026년 11월 | 발간일: 2026년 12월 1일

## 전체 요약

□ **AI 시장의 성장축이 모델 경쟁에서 데이터센터·공급망·운영 소프트웨어를 포함한 시스템 경쟁으로 확대**

  ㅇ NVIDIA의 2027회계연도 3분기 매출은 1,158억 달러, 데이터센터 매출은 1,076억 달러로 전년 동기 대비 각각 103%, 110% 증가했다. 수요 고성장이 확인된 동시에 NVIDIA는 기판·첨단패키징·조립 분야의 장기 공급계약을 확대했다.

  - 11월의 시장 신호는 가속기 수요가 약화했다기보다 성장의 병목이 칩 설계에서 기판, CoWoS급 패키징, 전력, 냉각과 랙 조립로 이동했다는 점에 있다. AI 인프라 사업자의 경쟁력은 장비 확보량뿐 아니라 공급망과 실제 가동능력으로 평가되는 단계에 진입했다.
    * 출처: [NVIDIA 2027회계연도 3분기 실적](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027), 실적기간 2026.07.27~2026.10.25·발표 2026.11.17; [NVIDIA 공급망 계약 발표](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout), 2026.11.17.

□ **국내 AI 인프라는 대규모 투자계획에서 착공·이기종 통합·현장 실증 단계로 진입**

  ㅇ 삼성전자 온양 HBM 패키징 팹과 동해 1.2GW AI 데이터센터가 11월 착공했고, NVIDIA·리벨리온·SK텔레콤은 GPU·NPU를 랙 단위에서 연결하는 시스템 개발 MOU를 발표했다.

  - 국내 생태계의 경쟁단위가 반도체 단품에서 패키징, 인터커넥트, 서버·랙, 모델, 데이터센터 운영으로 확대됐다. 다만 착공은 가동이 아니며 MOU는 상용배치를 의미하지 않으므로, 실제 경쟁력은 준공·고객 워크로드·장기가동·비용절감으로 확인돼야 한다.
    * 출처: [산업통상부 충청권 메가프로젝트 착공 발표](https://m.korea.kr/briefing/pressReleaseView.do?gubun=pressRelease&newsId=156788962), 2026.11.12; [과기정통부 동해 AIDC 착공 발표](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156791260), 2026.11.28; [SK텔레콤 GPU·NPU 통합 시스템 MOU](https://news.sktelecom.com/232944), 2026.11.09.

□ **정책은 시설 확대 지원과 함께 원격 연산 접근·에이전트 권한·품질관리까지 관리범위를 확장**

  ㅇ 한국은 AI 데이터센터 인정·신고·인허가 특례를 구체화한 하위법령안을 입법예고했고, 미국은 제3국 데이터센터를 통한 첨단 연산 원격접근을 수출통제 대상으로 다루는 규칙을 시행했다.

  - AI 정책의 대상이 물리적 시설과 칩 반출에서 실제 이용자, 원격접속, 에이전트 실행권한과 시스템 영향평가로 넓어졌다. 인프라 사업자는 성능·보안·고객확인·감사추적을 분리된 규제업무가 아니라 하나의 운영체계로 관리해야 하는 환경에 진입했다.
    * 출처: [과기정통부 AIDC 특별법 하위법령 입법예고](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790072), 2026.11.20; [미국 BIS 원격접근 규칙 발표](https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology), 2026.11.16·시행 2026.11.19.

□ **AI 인프라 운영기술은 단순 모니터링에서 워크로드별 자동배치·통신병목 진단·장기 후학습 안정성 관리로 고도화**

  ㅇ MLPerf Training v6.1은 에이전틱 시스템용 대규모 후학습을 신규 벤치마크로 편입했고, AWS는 GPU 간 통신 프로파일링과 다중 클러스터·리전 추론 라우팅을 공개했다. Microsoft는 수천 개 GPU에서 수주~수개월간 강화학습을 지속하는 내부 프레임워크를 공개했다.

  - 향후 인프라 효율은 평균 GPU 이용률보다 모델·트래픽·KV 캐시·통신·오류·전력상태를 함께 해석해 작업을 적정 자원으로 이동시키는 능력에서 결정될 가능성이 크다.
    * 출처: [MLCommons MLPerf Training v6.1](https://mlcommons.org/2026/11/mlperf-training-v6-1-results/), 2026.11.16; [AWS NCCL Profiler](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-nccl-profiler/), 2026.11.23; [Microsoft Rocket](https://microsoft.ai/news/rl-infrastructure-at-microsoft-ai/), 2026.11.23.

## 시장 동향

□ **AI 가속기 수요는 고성장을 유지하되 매출과 공급망 집중위험도 함께 확대**

  ㅇ NVIDIA는 11월 17일 2027회계연도 3분기 매출 1,158억 달러, 데이터센터 매출 1,076억 달러를 발표했다. 데이터센터 매출은 전체 매출의 약 93%이며 전년 동기 대비 110% 증가했다.

  - 데이터센터 중심의 매출구조는 AI 인프라 수요의 강도를 보여주지만, 고객 투자주기·전력확보·수출통제 변화가 공급사 실적에 미치는 영향도 커졌음을 의미한다. 회사는 4분기 전망에 중국향 데이터센터 컴퓨트 매출을 반영하지 않았다고 명시했다.
    * 출처: [NVIDIA, “NVIDIA Announces Financial Results for Third Quarter Fiscal 2027”](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027), 발표 2026.11.17.

  ㅇ NVIDIA는 같은 날 Kinsus·삼성전기와 기판능력을 늘리고 Amkor·SPIL과 첨단패키징능력을 확대하며 Foxconn의 글로벌 생산망을 차세대 GPU·네트워크 플랫폼에 활용한다고 발표했다.

  - Amkor와의 다년 계약은 2026년 7월·10월 발표분을 합쳐 약 30억 달러다. 추가 생산능력의 일부는 2027년 하반기부터 시작해 2028년 3분기를 목표로 하므로, 현재 공급능력과 미래 예약능력을 구분할 필요가 있다.
    * 출처: [NVIDIA, “NVIDIA Expands Commitments With Supply Chain Partners”](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout), 발표 2026.11.17.

□ **HBM 경쟁은 메모리 적층에서 패키징 생산능력·기판·고객 맞춤형 시스템 통합으로 확대**

  ㅇ 삼성전자는 11월 12일 충남 아산 온양캠퍼스에서 HBM 패키징 팹 착공식을 열었다. 회사 계획은 온양에 총 46조 원을 순차 투자해 HBM 생산라인 5개를 구축하는 것으로, 공장 건설 6조 원과 첨단장비 40조 원이 포함된다.

  - 신규 5라인은 2028년 6월 가동 목표이며 착공 당시 계획치다. HBM 공급확대의 병목이 D램 생산뿐 아니라 적층·연결·검사와 첨단기판으로 이동하면서 후공정 투자가 AI 가속기 공급망의 핵심요소가 됐다.
    * 출처: [산업통상부, 「충청권 메가프로젝트 착공식 개최」](https://m.korea.kr/briefing/pressReleaseView.do?gubun=pressRelease&newsId=156788962), 착공·발표 2026.11.12; [연합뉴스, 「삼성 온양캠퍼스, 최첨단 HBM 거점으로」](https://www.yna.co.kr/view/AKR20261112094900003), 보도 2026.11.12.

□ **AI 데이터센터 시장은 서버 조달에서 전력·인허가·지역산업·금융을 결합한 사업으로 전환**

  ㅇ GS는 11월 28일 동해 북평제2일반산업단지에서 1.2GW급 AI 데이터센터를 착공했다. 이는 2026년 6월 발표한 총 2.4GW 계획의 1단계이며 2028년부터 순차 완공해 2029년 준공·가동하는 것이 목표다.

  - 1.2GW는 현재 가동용량이 아닌 계획용량이다. 실제 공급능력은 전력계통연계, 단계별 준공, 가속기 반입, 통신망과 고객 워크로드 확보가 완료돼야 확정된다.
    * 출처: [과학기술정보통신부, 「초대형 사업 인공지능 데이터센터, 동해에서 떠오르다」](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156791260), 착공·발표 2026.11.28; [정책브리핑 상세기사](https://m.korea.kr/news/policyNewsView.do?newsId=148976705), 보도 2026.11.29.

  ㅇ 정부는 국내 AI 데이터센터 관련 솔루션 국산화율을 약 10%로 제시하고 2027년 기술개발·대규모 실증 테스트베드를 포함한 클러스터 조성을 추진한다고 밝혔다.

  - 대형 시설투자가 국내 산업가치로 전환되려면 전력·냉각·네트워크·서버·운영 소프트웨어의 현장실증과 유상조달이 병행돼야 한다. 시설규모보다 실제 국산 솔루션 채택과 장기가동 데이터가 파급효과를 좌우한다.
    * 출처: [대한민국 정책브리핑, 「동해에 1.2GW AI 데이터센터 첫 삽」](https://m.korea.kr/news/policyNewsView.do?newsId=148976705), 2026.11.29.

□ **추론시장은 특정 가속기 구매에서 토큰 비용·응답속도·가용성을 구매하는 구조로 이동**

  ㅇ Parasail은 11월 24일 동일 API 뒤에서 대화형 트래픽은 고속 가속기에, 장시간 에이전트 작업은 메모리 용량과 비용에 적합한 가속기에 배치하는 멀티실리콘 운영구조를 공개했다.

  - 11월 19일 발표한 Positron Titan 5MW 배치계획의 후속 기술설명으로, Titan 도입시점은 2027년 말 계획이다. 공급사 시뮬레이션 성능은 독립 검증 결과가 아니지만, 고객이 칩 SKU보다 출력·가격·SLO를 구매하는 방향은 분명하다.
    * 출처: [Parasail, “Why We Added Positron Titan to Our Fleet”](https://www.parasail.io/blog/large-models-limited-by-memory-positron-titan), 2026.11.24; [Parasail 배치계획](https://www.parasail.io/blog/parasail-adds-positron-titan), 2026.11.19.

## 주요 기업 동향

□ **NVIDIA: 랙 스케일 제품 출하와 공급망 선점으로 성장의 실행력을 강화**

  ㅇ NVIDIA는 Vera Rubin NVL72와 Vera CPU가 3분기 양산 출하를 시작했다고 발표하고, 기판·패키징·테스트·시스템조립 파트너와 다년 계약을 확대했다.

  - 회사전략은 가속기 판매에서 랙·네트워크·공급망까지 통제범위를 넓히는 방향이다. 공급능력을 미리 예약하는 전략은 납기위험을 낮추지만 특정 플랫폼을 중심으로 부품·생산능력이 집중되는 효과도 발생한다.
    * 출처: [NVIDIA 실적발표](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027), 2026.11.17; [NVIDIA 공급망 발표](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout), 2026.11.17.

□ **AMD: 범용 GPU·CPU에 특화 추론실리콘과 엣지 NPU 소프트웨어를 추가**

  ㅇ AMD는 11월 17일 특화 추론실리콘 기업 Taalas 인수를 완료했다. 회사는 Taalas 기술을 Instinct·EPYC·ROCm·Helios 랙 스케일 포트폴리오와 통합할 계획이다.

  - 2026년 8월 체결된 거래의 대가는 조건부 지급액 최대 14억 달러를 포함해 약 29억 달러로 공시됐다. 11월 사건은 계약체결이 아니라 인수완료이며, 제품통합과 매출발생 시점은 아직 공개되지 않았다.
    * 출처: [AMD, “AMD Completes Acquisition of Taalas”](https://newsroom.amd.com/news/amd-completes-acquisition-taalas-advance-ai-inference-innovation/), 완료 발표 2026.11.17; [AMD 2026년 3분기 Form 10-Q](https://ir.amd.com/financial-information/sec-filings/content/0000002488-26-000191/amd-20260926.htm), 제출 2026년 10월.

  ㅇ AMD와 Unsloth는 11월 19일 XDNA 2 NPU를 Unsloth Desktop이 지원하는 첫 NPU로 추가하고, OpenAI 호환 API를 통해 100개 이상의 호환 에이전트 앱·워크플로가 로컬 추론을 요청할 수 있다고 발표했다.

  - ‘100개 이상’은 연결 가능한 앱·워크플로 수이며 모든 기능이 NPU에서 실행된다는 뜻은 아니다. 지원모델 추론은 NPU가 담당하고 오케스트레이션 등 다른 기능은 CPU·GPU를 계속 사용한다.
    * 출처: [AMD, “AMD and Unsloth Bring NPU Support to 100+ Agentic AI Applications”](https://newsroom.amd.com/news/amd-unsloth-bring-npu-support-agentic-ai-applications/), 2026.11.19.

□ **국내 NPU 기업: 독립칩 경쟁에서 글로벌 인터커넥트·기존 소프트웨어·수요기관 통합으로 이동**

  ㅇ NVIDIA·리벨리온·SK텔레콤은 11월 9일 NVLink Fusion을 활용해 리벨리온의 차세대 R200 NPU를 NVIDIA 플랫폼과 연결하고 MGX 기반 랙 스케일 시스템을 개발·검증하는 MOU를 체결했다.

  - 계획은 NVIDIA GPU가 프리필을, 리벨리온 NPU가 디코드를 담당하는 분리형 추론을 포함한다. 이는 제품출시나 성능검증 완료가 아니라 개발협력 단계지만, 국내 NPU가 GPU 대체재가 아니라 이기종 시스템의 구성요소로 글로벌 공급망에 진입하려는 전략을 보여준다.
    * 출처: [NVIDIA·리벨리온·SK텔레콤 공동발표](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Rebellions-and-SK-Telecom-Announce-Collaboration-to-Advance-Sovereign-AI-Infrastructure-With-NVIDIA-NVLink-Fusion/default.aspx), 2026.11.09; [SK텔레콤 뉴스룸](https://news.sktelecom.com/232944), 2026.11.09.

  ㅇ 딥엑스는 Intel OpenVINO 연동 MOU, NVIDIA Isaac ROS 호환구조인 DX-Newton, 삼성전자 2나노 기반 차세대 DX-M2 개발계획을 공개했다. 회사는 DX-M1이 30개국 이상의 고객으로부터 누적 100건 이상의 구매주문을 받았다고 밝혔다.

  - 주문건수는 회사 발표이며 매출액·수량·반복구매가 공개되지 않았다. 상용화의 질은 지원 라이브러리 수보다 로봇·서버 현장의 장기 안정성, 모델 이식률, 전력당 처리량과 유지보수 책임으로 확인돼야 한다.
    * 출처: [DEEPX CEO Message](https://newsroom.deepx.ai/insights/ceo-message-developers-build-physical-ai), 게시 2026.11.24; [DEEPX DX-Newton](https://deepx.ai/products/dx-newton/), 확인 2026.11.30.

  ㅇ 정보통신산업진흥원과 금융결제원은 11월 20일 국산 AI 반도체 기반 금융 AI 서비스 활성화 MOU를 체결하고 24일 공개했다. 금융결제원은 은행권 공동 이상거래 탐지 플랫폼을 국산 AI 반도체 기반으로 구축 중이다.

  - 발표에는 적용 NPU 기업과 완료 성능이 공개되지 않았다. 금융결제 환경의 성과는 처리속도뿐 아니라 연속운영, 보안, 오탐, 지연시간, 장애복구와 유상전환으로 검증할 필요가 있다.
    * 출처: [정보통신산업진흥원 공식 발표](https://www.nipa.kr/home/4-4-1/17012), 협약 2026.11.20·발표 2026.11.24.

□ **하이퍼스케일러: 자체 실리콘 경쟁력을 소프트웨어 자산·운영기술로 보완**

  ㅇ Amazon은 11월 23일 Decart Optimization Stack의 독점기술을 매입하고 공동창업자와 연구·엔지니어링 인력을 영입하는 계약을 체결했다.

  - Decart 법인 전체 인수가 아니라 기술자산 매입과 팀 영입이며 규제승인 등 종결조건이 남아 있다. Amazon은 이를 Trainium과 기타 자체 실리콘의 학습·추론 성능 및 비용효율 개선에 활용할 계획이다.
    * 출처: [Amazon, “Amazon to Purchase Decart’s AI Optimization Technology”](https://www.aboutamazon.com/news/company-news/amazon-decart-ai-optimization), 2026.11.23.

  ㅇ Microsoft는 11월 23일 MAI Base 2의 대규모 후학습에 사용하는 내부 강화학습 프레임워크 Rocket을 공개했다.

  - 모델기업의 경쟁력이 사전학습 규모에서 분산 rollout, 보상생성, 가중치 동기화, 수치 재현성과 장기 장애관리로 확장됐다. Microsoft가 공개한 내부 벤치마크 우위는 외부 독립평가와 구분해야 한다.
    * 출처: [Microsoft AI, “RL Infrastructure at Microsoft AI”](https://microsoft.ai/news/rl-infrastructure-at-microsoft-ai/), 2026.11.23.

## 정책·규제 동향

□ **한국, AI 데이터센터 특별법의 인정·신고·인허가·특구 기준을 구체화**

  ㅇ 과기정통부는 11월 20일 AI 데이터센터 특별법 시행령·시행규칙 제정안을 입법예고했다. 일정 규모 이상의 AI 가속기와 전력·냉각설비를 갖추고 설계전력사용효율 기준을 충족하는 시설을 AIDC로 인정하며, 코로케이션 시설도 포함한다.

  - 구축·운영·변경 신고절차와 인허가 일괄처리 시한을 명시하고, 비수도권 계약전력 50MW 이하 AIDC는 전력계통영향평가를 면제하는 방안을 담았다. 의견수렴은 12월 30일까지이며 법률과 하위법령의 시행 목표일은 2027년 3월 10일이다.
    * 출처: [과학기술정보통신부, 「인공지능 데이터센터 특별법 하위법령 제정안 입법예고」](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790072), 2026.11.20.

  ㅇ 제도는 구축속도를 높이지만 전력망·용수·지역수용성 문제를 자동으로 해소하지는 않는다.

  - 인허가 단축과 계통평가 특례는 실행기간을 줄이는 수단이며, 전력비용·환경영향·지역편익과 실제 가동률을 함께 관리하지 않으면 계획용량과 가동용량의 격차가 커질 수 있다.
    * 출처: [대한민국 정책브리핑 정책기사](https://www.korea.kr/news/policyNewsView.do?newsId=148976211), 2026.11.20.

□ **미국, 첨단칩 수출통제를 제3국 데이터센터의 원격 연산접근까지 확대**

  ㅇ 미국 BIS는 11월 16일 임시최종규칙을 발표하고 11월 19일 시행했다. 규칙은 마카오 또는 국가그룹 D:5에 본사나 최종모회사를 둔 주체가 제3국 데이터센터를 통해 상당한 첨단 연산에 원격접근하는 경우를 허가대상으로 다룬다.

  - 데이터센터, 파운드리, 칩 수출자에 고객확인과 우회이용 방지 의무를 강화했다. 인도네시아·말레이시아·싱가포르·태국·브라질에는 별도 허가·보고 구조를 두고 미국 본사·최종모회사 고객에 대한 예외를 마련했다.
    * 출처: [미국 BIS 발표](https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology), 발표 2026.11.16; [미국 연방관보 원문](https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm), 시행 2026.11.19·의견마감 2027.01.19.

  ㅇ 통제대상이 칩의 물리적 이동에서 법인 소유구조·최종사용자·원격접속권으로 이동했다.

  - 해외 데이터센터와 클라우드 사업자는 물리보안뿐 아니라 계정·API·워크로드·실소유자 추적을 수출통제 준수체계에 포함해야 하며, 준수비용은 서버조립·프로젝트금융·보험으로 전이될 가능성이 크다.
    * 출처: [미국 BIS 원격접근 규칙](https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology), 2026.11.16.

□ **에이전틱 AI의 자율실행을 제로트러스트·영향평가·품질관리 대상으로 편입**

  ㅇ 과기정통부는 11월 6일 ‘에이전틱 AI 제로트러스트 안내서’를 공개했다. 안내서는 에이전틱 AI 아키텍처, 성숙도모델, 도입·운영방안을 제시한다.

  - 에이전트가 장기간 권한을 보유하고 외부 도구와 데이터에 접근하므로 지속적 인증, 최소권한, 실행추적과 정책집행이 모델 입출력 보안만큼 중요해졌다.
    * 출처: [과기정통부 보도자료](https://www.korea.kr/briefing/pressReleaseView.do?newsId=156788207), 2026.11.06; [에이전틱 AI 제로트러스트 안내서](https://www.korea.kr/archive/expDocView.do?docId=41939&group=S), 등록 2026.11.06.

  ㅇ 국가기술표준원은 11월 26일 산업 AI 표준화 포럼에서 에이전틱·피지컬 AI의 표준화 방향과 ISO/IEC 42005 기반 영향평가, ISO/IEC 25058 기반 품질평가 활용사례를 논의했다.

  - 이는 신규 강제규제가 아니라 표준화 논의이지만, 정확도·오류율·제어성능·추적성이 조달·인증·수출의 공통언어로 발전할 가능성을 보여준다.
    * 출처: [국가기술표준원·산업통상부, 「인공지능, 기술 진화에서 산업 대전환까지 표준이 함께 한다」](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790893), 2026.11.26.

## 기술 및 AI 인프라 운영기술 동향

□ **벤치마크의 범위가 사전학습에서 에이전틱 시스템용 후학습으로 확대**

  ㅇ MLCommons는 11월 16일 MLPerf Training v6.1을 발표하며 Qwen3.5-397B의 GRPO 대규모 후학습과 DLRMv4-HSTU 추천모델을 신규 벤치마크로 추가했다.

  - 24개 기관이 153개 시스템과 250개 결과를 제출했고 57개 시스템, 즉 37%가 클라우드 기반이었다. 12개 시스템은 1,000개 이상의 가속기를 사용했으며 최대 구성은 10,240개였다.
    * 출처: [MLCommons, “MLPerf Training v6.1 Results”](https://mlcommons.org/2026/11/mlperf-training-v6-1-results/), 발표 2026.11.16.

  ㅇ NVIDIA·AMD·Google 가속기가 같은 결과군에 포함되고 Rubin 세대 GPU와 Google TPUv7이 처음 등장했다.

  - 단일 칩의 이론성능보다 모델·소프트웨어·네트워크·대규모 시스템을 묶은 전구간 시간측정이 중요해졌고, 후학습이 별도 인프라 시장으로 성숙하고 있음을 보여준다.
    * 출처: [MLCommons 공식 결과발표](https://mlcommons.org/2026/11/mlperf-training-v6-1-results/), 2026.11.16.

□ **개방형 추론 런타임과 멀티백엔드가 하드웨어 이식성의 핵심계층으로 부상**

  ㅇ LMSYS는 11월 12일 NVIDIA·AMD·Intel·Google·Meta·Cloudflare 등과 SGLang Consortium을 출범했다. 컨소시엄은 프런티어 모델, 추론·멀티모달, 분산추론과 하드웨어 최적화를 공동 의제로 다룬다.

  - 유지관리자가 기술결정과 코드 수용권한을 유지하는 개방형 구조로, 가속기 사업자들이 공통 추론엔진을 통해 개발자 접근성을 높이면서도 자사 하드웨어 최적화를 경쟁하는 구도다.
    * 출처: [LMSYS, “LMSYS Org Launches SGLang Consortium”](https://www.lmsys.org/blog/2026-11-12-sglang-consortium), 출범 2026.11.12·갱신 2026.11.16.

  ㅇ TornadoVM은 11월 24일 8.2.0에서 AMD GPU용 실험적 HIP 백엔드를 추가했다. Java 바이트코드를 런타임에 HIP C++로 변환하고 ROCm hipRTC로 컴파일한다.

  - 기존 CUDA·OpenCL·Apple Metal에 HIP이 추가돼 동일 Java 소스의 선택권이 넓어졌다. 다만 HIP 백엔드는 실험 단계이므로 성능·정확도·운영 안정성을 워크로드별로 검증해야 한다.
    * 출처: [TornadoVM 8.2.0 Changelog](https://tornadovm.readthedocs.io/en/latest/CHANGELOG.html), 2026.11.24; [TornadoVM 공식 문서](https://tornadovm.readthedocs.io/en/latest/), 확인 2026.11.30.

□ **GPU 클러스터 관측성이 장치상태에서 통신·호스트·데이터파이프라인의 상관분석으로 발전**

  ㅇ AWS는 11월 20일 SageMaker HyperPod의 GPU·네트워크·호스트 통합관측 기능을, 23일에는 학습작업에 플러그인으로 삽입하는 NCCL Profiler를 발표했다.

  - rank별 대역폭과 시간을 CloudWatch 또는 Managed Service for Prometheus로 보내 특정 GPU·노드의 저하와 전체 네트워크 병목을 구분하도록 설계됐다. 학습을 중단하지 않고 통신저하를 진단하는 것이 핵심이다.
    * 출처: [AWS HyperPod 관측성 발표](https://aws.amazon.com/blogs/machine-learning/introducing-enhanced-observability-in-amazon-sagemaker-hyperpod-to-diagnose-gpu-training-issues/), 2026.11.20; [AWS NCCL Profiler](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-nccl-profiler/), 2026.11.23.

  ㅇ 대규모 클러스터에서는 한 장치의 성능저하가 전체 동기식 작업을 지연시킬 수 있어 평균이용률보다 이상치·통신경로·열·전력상태의 동시분석이 중요하다.

  - 운영기술의 가치는 장애발생 여부보다 성능저하의 위치와 원인을 조기에 찾고 작업중단·재실행 비용을 줄이는 데서 결정된다.
    * 출처: [AWS 공식 기술자료](https://aws.amazon.com/blogs/machine-learning/introducing-enhanced-observability-in-amazon-sagemaker-hyperpod-to-diagnose-gpu-training-issues/), 2026.11.20.

□ **추론 라우팅은 Pod 단위에서 클러스터·리전 단위의 자원·장애 최적화로 확장**

  ㅇ AWS는 11월 20일 HyperPod Global Inference Gateway를 발표했다. 단일 엔드포인트가 KV 캐시 여유, 대기열 깊이, 리전 근접성, 오류율을 기준으로 클러스터를 평가하고, 선택된 클러스터 안에서 다시 적합한 Pod로 요청을 전달한다.

  - 장애 클러스터에서 정상 클러스터로 자동 전환하며 13개 리전에서 제공된다. 이는 추론오케스트레이션이 GPU 수량 배분을 넘어 캐시상태·지연·가용성과 데이터 이동을 함께 최적화하는 방향으로 발전했음을 보여준다.
    * 출처: [AWS, “SageMaker HyperPod Global Inference Gateway”](https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-hyperpod-global-gateway/), 발표 2026.11.20.

□ **장기 강화학습 인프라에서 수치일관성·가중치동기화·장애내성이 성능요소로 부상**

  ㅇ Microsoft AI는 11월 23일 수천 개 GPU에서 수천 단계의 강화학습을 수주~수개월간 수행하는 내부 프레임워크 Rocket을 공개했다.

  - 장기간 실행에서는 작은 수치 불일치와 시스템 비효율이 누적되므로 sampler와 learner 사이의 확률 일치, 정책가중치 전송과 안정적 rollout이 핵심 운영문제가 된다.
    * 출처: [Microsoft AI, “RL Infrastructure at Microsoft AI”](https://microsoft.ai/news/rl-infrastructure-at-microsoft-ai/), 2026.11.23.

  ㅇ Rocket은 MAI Base 2의 후학습에 사용 중이며 제3자 모델 증류 없이 능력을 높이는 것을 목표로 한다.

  - 회사 내부 벤치마크 성능은 독립평가와 구분해야 하지만, 모델 경쟁에서 장기 후학습 운영스택이 데이터와 컴퓨트 못지않은 보완자산이 됐다는 점은 분명하다.
    * 출처: [Microsoft AI 공식 기술자료](https://microsoft.ai/news/rl-infrastructure-at-microsoft-ai/), 2026.11.23.

## 시사점 및 향후 전망

□ **AI 인프라의 가치평가 기준이 발표용량에서 실제 서비스 산출량으로 전환**

  ㅇ 11월에는 GPU·데이터센터·HBM 패키징의 대규모 수요와 투자가 동시에 확인됐지만 상당수는 향후 가동계획이다.

  - 시장은 계획 전력과 장비대수보다 계통연계가 완료된 용량, 상용 워크로드, 가동률, 토큰·업무당 비용, 현금회수와 반복구매를 기준으로 프로젝트의 지속가능성을 구분할 가능성이 크다.

□ **국산 NPU의 사업화는 GPU 대체보다 이기종 풀스택의 역할분담에서 현실화될 가능성**

  ㅇ 리벨리온의 GPU 프리필·NPU 디코드 구상, 퓨리오사·AMD·망고부스트의 CPU·GPU·NPU·DPU 결합, 딥엑스의 ROS·OpenVINO 호환은 공통적으로 기존 생태계를 유지하면서 특정 워크로드를 국산 NPU로 이전하는 접근이다.

  - 최고성능 비교만으로는 상용성을 설명하기 어렵고 모델 이식시간, 지원 연산자, KV 캐시·서빙, 장애대응, 전력당 처리량과 유지보수 책임이 반복매출을 결정할 전망이다.

□ **AI 데이터센터 정책은 신속구축과 전력·지역·보안 책임의 균형이 핵심**

  ㅇ 인허가 일괄처리와 계통영향평가 특례는 구축기간을 줄일 수 있지만 전력망 비용, 용수·냉각, 지역고용과 환경영향을 대신 해결하지 않는다.

  - 대형 프로젝트가 지역산업 기반으로 정착하려면 시설 준공과 함께 운영인력 양성, 국산 솔루션 현장검증, 지역편익과 전력·환경정보의 투명한 공개가 병행돼야 한다.

□ **운영기술은 정책·산업 경쟁력을 연결하는 공통기반으로 부상**

  ㅇ 수출통제의 원격접속 추적, 에이전트의 최소권한, GPU 통신병목 진단과 다중리전 라우팅은 모두 신원·워크로드·자원·실행기록을 연결해야 해결할 수 있다.

  - 관측성·정책집행·과금·성능데이터를 통합한 운영계층을 확보한 사업자가 이기종 하드웨어의 복잡성을 낮추고 규제준수와 비용최적화를 동시에 제공할 가능성이 높다.

□ **개방형 소프트웨어는 하드웨어 선택권을 넓히지만 검증비용을 없애지는 않음**

  ㅇ SGLang·ROCm·TornadoVM과 OpenAI 호환 API는 대체 가속기의 진입장벽을 낮추지만 백엔드별 정확도·성능·장애복구·버전호환은 계속 검증해야 한다.

  - 국내 정책과 기업전략은 ‘지원 가능’이라는 기능목록보다 실제 서비스의 회귀시험, 장기지원, 재현 가능한 벤치마크와 운영데이터를 축적하는 방향으로 평가체계를 전환할 필요가 있다.

## 별첨. 정책 제언(안)

| 구분 | 정책목표 | 실행내용 | 핵심 성과지표(예시) |
|---|---|---|---|
| GW급 AIDC 실행관리 | 계획용량을 안정적인 상용 가동용량으로 전환 | 전력계통·인허가·건설·장비반입·고객확보의 단계별 이행관리, 지역 전력·용수·고용정보 연계 | 계통연계 확정용량, 단계별 준공률, 상용 워크로드 확보율, 지역 전문인력 고용률 |
| AIDC 전후방 산업 | 대형 시설투자를 국내 솔루션의 유상매출과 수출로 연결 | 전력·냉각·네트워크·서버·운영SW의 테스트베드 검증과 조달·수출 연계, 수요기업 공동검증 | 국산 솔루션 실증 수, 유상전환율, 반복구매율, 해외 레퍼런스 수 |
| 이기종 AI 컴퓨팅 | GPU·NPU·DPU·CPU의 워크로드별 최적 조합 검증 | 프리필·디코드·임베딩·추천·비전 등 기능별 K-Perf와 SLO·에너지·TCO 공동평가, 시험구성 공개 | 모델 이식 성공률, SLO 충족률, 토큰·업무당 비용, 에너지당 처리량 |
| AI 인프라 운영기술 | 대규모 분산학습·추론의 장애·유휴·통신병목 최소화 | 장치·네트워크·전력·냉각 통합관측, rank·노드·링크 단위 진단, 자동 우회·복구 실증 | 평균 탐지시간, 평균 복구시간, 작업성공률, 통신효율, 유휴가속기 비율 |
| 원격 연산 준수체계 | 수출통제와 클라우드 접근통제의 운영 일체화 | 실소유자·최종사용자 확인, 계정·API·워크로드 접근기록, 고위험 지역 원격접속 탐지와 감사체계 구축 | 고객확인 완료율, 고위험 접속 차단률, 감사추적 완결률, 규제위반 건수 |
| 에이전틱·피지컬 AI 신뢰성 | 자율실행 시스템의 권한·영향·품질을 검증 가능한 형태로 관리 | 제로트러스트 성숙도모델과 ISO/IEC 42005·25058 적용, 다중에이전트·로봇 제어 시험항목 개발 | 최소권한 적용률, 영향평가 완료율, 품질목표 충족률, 표준 적용 실증 수 |
| 개방형 소프트웨어 생태계 | 국산 NPU의 기존 개발환경 진입·유지비용 절감 | PyTorch·SGLang·vLLM·ROCm·OpenVINO·ROS 2·Kubernetes 호환시험과 버전별 회귀검증 지원 | 지원 모델·프레임워크 수, 재작성 없는 이식률, 버전대응 기간, 회귀시험 통과율 |
