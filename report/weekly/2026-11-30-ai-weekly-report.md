# AI 주간 동향보고서

> 분석기간: 2026년 11월 23일~11월 29일 | 발간일: 2026년 11월 30일

## 1. 시장동향

□ **국내 AI 데이터센터 투자가 계획 발표에서 GW급 착공 단계로 전환**

  ㅇ 과학기술정보통신부와 GS는 11월 28일 강원 동해시 북평제2일반산업단지에서 1.2GW급 AI 데이터센터 착공식을 열었다. 이는 2026년 6월 발표한 총 2.4GW 구축계획의 1단계로, 2028년부터 순차 완공해 2029년 준공·가동하는 것이 목표다.

  - 이번 착공은 국내 GW급 AI 데이터센터가 부지·인허가 단계를 넘어 건설 단계에 들어선 사례라는 의미가 있다. 다만 1.2GW는 현재 가동용량이 아니라 계획용량이며, 실제 공급능력은 전력계통 연결, 단계별 준공, 서버·가속기 반입과 고객 확보가 완료돼야 확정된다.
    * 출처: [과학기술정보통신부, 「초대형 사업 인공지능 데이터센터, 동해에서 떠오르다」](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156791260), 착공·발표 2026.11.28; [대한민국 정책브리핑, 「동해에 1.2GW AI 데이터센터 첫 삽」](https://m.korea.kr/news/policyNewsView.do?newsId=148976705), 보도 2026.11.29.

  ㅇ 정부는 공식 발표에서 국내 AI 데이터센터 관련 솔루션 국산화율을 현재 약 10%로 제시하고, 2027년 기술개발·대규모 실증 테스트베드를 포함한 클러스터 조성을 추진한다고 밝혔다.

  - 대형 데이터센터 건설이 국내 전력·냉각·네트워크·서버·운영 소프트웨어 기업의 시장으로 연결되려면 시설용량 확대와 국산 솔루션의 실증·조달이 함께 진행돼야 한다. 단순 건설투자보다 실제 워크로드 유치와 운영기술 검증이 전후방 산업 파급효과를 결정한다.
    * 출처: [대한민국 정책브리핑, 「동해에 1.2GW AI 데이터센터 첫 삽」](https://m.korea.kr/news/policyNewsView.do?newsId=148976705), 정부 지원계획 발표 2026.11.29.

□ **추론시장의 거래단위가 특정 가속기에서 비용·속도·서비스수준으로 이동**

  ㅇ 멀티실리콘 추론 클라우드 기업 Parasail은 11월 24일 동일 API 뒤에서 대화형 트래픽은 고속 가속기에, 장시간 에이전트 작업은 메모리 용량과 토큰 비용에 유리한 가속기에 배치하는 운영구조를 공개했다.

  - 11월 19일 발표한 Positron Titan 5MW 배치계획을 기술적으로 설명한 후속 공개로, 신규 계약 체결일은 11월 24일이 아니다. Titan 도입 시점도 2027년 말 계획이므로 현재 상용 공급능력으로 해석할 수 없다.
    * 출처: [Parasail, “Why We Added Positron Titan to Our Fleet”](https://www.parasail.io/blog/large-models-limited-by-memory-positron-titan), 기술설명 2026.11.24; [Parasail, “Parasail Adds Positron Titan”](https://www.parasail.io/blog/parasail-adds-positron-titan), 계약계획 발표 2026.11.19.

  ㅇ 리벨리온과 Parasail 경영진도 11월 23일 서울에서 열린 AI Wave 행사에서 추론 수요의 확대에 따라 최고성능보다 전력효율·자원이용률·비용, 워크로드별 자동 가속기 배분이 중요해지고 있다고 설명했다.

  - 개별 기업의 전망이지만, 클라우드 사업자가 하드웨어를 추상화하고 고객이 토큰 비용과 응답속도로 서비스를 구매하는 방향은 NPU 기업의 경쟁대상이 칩 성능에서 컴파일러·서빙·오케스트레이션까지 확대되고 있음을 보여준다.
    * 출처: [서울경제, “Rebellions, Parasail Bet on Efficiency as AI Inference Shifts to Cost”](https://en.sedaily.com/business/2026/11/24/rebellions-parasail-bet-on-efficiency-as-ai-inference), 행사 2026.11.23·보도 2026.11.24.

## 2. 기술동향

□ **분산학습 통신 병목을 작업 중단 없이 진단하는 관측기술이 상용화**

  ㅇ AWS는 11월 23일 SageMaker HyperPod 학습 작업용 NCCL Profiler 지원을 발표했다. 플러그인이 분산학습의 rank별 통신 대역폭과 시간을 수집해 Amazon CloudWatch 또는 Amazon Managed Service for Prometheus로 전송하며, 학습 코드를 바꾸지 않고 사용할 수 있다.

  - 기존에는 처리량이 낮아져도 오류가 발생하지 않으면 학습을 중단하고 별도 NCCL 시험을 실행해야 했으나, 새 기능은 동작 중인 작업에서 특정 GPU·노드의 지연과 전체 노드에 걸친 네트워크 저하를 구분하도록 설계됐다.
    * 출처: [AWS, “Amazon SageMaker HyperPod Now Supports NCCL Profiling for Training Jobs”](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-nccl-profiler/), 발표 2026.11.23.

  ㅇ 이 기능은 EKS와 Slurm으로 오케스트레이션된 HyperPod 클러스터에 적용되며, HyperPod가 제공되는 모든 AWS 리전에서 이용할 수 있다고 AWS가 밝혔다.

  - AI 인프라 운영의 병목이 개별 GPU 고장에서 GPU 간 통신·네트워크·열·전력의 복합 저하로 이동하면서, 평균 이용률만 보는 모니터링보다 rank·노드·링크 단위의 상관분석이 중요해졌다.
    * 출처: [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-nccl-profiler/), 2026.11.23.

□ **동일 애플리케이션을 여러 GPU 백엔드로 실행하는 이식성 경로 확대**

  ㅇ TornadoVM은 11월 24일 공개한 8.2.0에서 AMD GPU용 실험적 HIP 백엔드를 추가했다. Java 바이트코드를 런타임에 HIP C++로 변환하고 ROCm의 hipRTC를 통해 대상 GPU 아키텍처에 맞춰 컴파일하는 방식이다.

  - TornadoVM은 기존 CUDA·OpenCL·Apple Metal 백엔드에 HIP을 더해 동일한 Java 소스가 NVIDIA·AMD·Intel·Apple 계열 장치에서 실행될 수 있는 경로를 넓혔다. 다만 HIP 백엔드는 아직 실험 단계이므로 기능범위와 운영 안정성이 CUDA 백엔드와 동일하다고 볼 수 없다.
    * 출처: [TornadoVM 8.2.0 Changelog](https://tornadovm.readthedocs.io/en/latest/CHANGELOG.html), 릴리스 2026.11.24; [TornadoVM 공식 문서](https://tornadovm.readthedocs.io/en/latest/), 확인 2026.11.30.

  ㅇ 이번 업데이트에는 장치 간 지속 버퍼 공유, Java와 네이티브 배열 간 일괄복사, CUDA 연산용 cuBLASLt·cuDNN 확장도 포함됐다.

  - 이기종 컴퓨팅에서 실제 전환비용은 소스코드 이식뿐 아니라 연산 라이브러리, 메모리 이동, 디버깅과 운영도구의 성숙도에 좌우된다. 백엔드 확대는 선택권을 넓히지만 성능·정확도·장애복구를 워크로드별로 다시 검증해야 한다.
    * 출처: [TornadoVM 8.2.0 Changelog](https://tornadovm.readthedocs.io/en/latest/CHANGELOG.html), 2026.11.24.

## 3. 기업동향

□ **딥엑스, NPU 단품보다 기존 로봇·개발도구와의 호환을 상용화 축으로 제시**

  ㅇ 딥엑스는 11월 25일 K-팹리스 테크포럼에서 자사 NPU가 NVIDIA Isaac ROS 기반 로봇 소프트웨어와 연동되도록 호환시험을 진행했으며, 현재 약 17개 라이브러리 연동을 지원한다고 밝혔다.

  - 딥엑스의 DX-Newton은 지원되는 Isaac ROS 인식 노드를 교체하되 ROS 2 토픽·메시지·노드 그래프를 유지하는 구조를 제시한다. 이는 로봇업체가 전체 소프트웨어를 다시 작성하지 않고 추론장치를 바꾸게 하는 접근이다.
    * 출처: [아이뉴스24, 「딥엑스, 엔비디아 로봇 SW 호환 시험 통과…인텔·AMD와 협력 확대」](https://m2.inews24.com/v/2030468), 행사·발표 2026.11.25; [DEEPX, “DX-Newton”](https://deepx.ai/products/dx-newton/), 제품 설명 확인 2026.11.30.

  ㅇ 딥엑스는 인텔 OpenVINO 연동을 위한 MOU와 인텔코리아·KTNF와의 서버 개발 MOU를 설명했고, 11월 24일 공개한 CEO 메시지에서는 삼성전자 2나노 공정 기반 DX-M2를 개발 중이라고 밝혔다.

  - 현 단계는 호환시험·MOU·개발계획이며, NVIDIA와의 정식 공동제품이나 DX-M2 양산을 의미하지 않는다. 경쟁력은 지원 라이브러리 수보다 실제 로봇·서버에서의 장기 안정성, 모델 이식률, 전력당 처리량과 유지보수 책임으로 판별될 전망이다.
    * 출처: [아이뉴스24 보도](https://m2.inews24.com/v/2030468), 2026.11.25; [DEEPX CEO Message](https://newsroom.deepx.ai/insights/ceo-message-developers-build-physical-ai), 게시 2026.11.24.

□ **국산 NPU 실증이 금융결제 업무의 성능·안정성 검증으로 확장**

  ㅇ 정보통신산업진흥원과 금융결제원은 11월 20일 국산 AI 반도체 기반 금융 AI 서비스 활성화를 위한 MOU를 체결하고, 11월 24일 이를 공개했다. 금융결제원은 기존 NIPA 지원과제의 수요기관으로 은행권 공동 이상거래 탐지 플랫폼을 국산 AI 반도체 기반으로 구축하고 있다.

  - 양 기관은 금융업무 특화 모델·서비스 실증과 함께 처리속도·응답시간 등을 평가하는 K-Perf를 금융결제 업무에 적용할 계획이다. 발표자료에는 적용 NPU 기업과 완료된 성능수치가 공개되지 않았으므로 특정 기업의 납품이나 상용운영 성과로 해석할 수 없다.
    * 출처: [정보통신산업진흥원, 「금융결제원과 손잡고 국산 인공지능 반도체 금융권 실증 넓힌다」](https://www.nipa.kr/home/4-4-1/17012), 협약 2026.11.20·발표 2026.11.24; [연합뉴스](https://www.yna.co.kr/view/AKR20261124084300017), 보도 2026.11.24.

  ㅇ 금융결제는 연속운영·보안·오탐관리·지연시간을 동시에 요구하므로 일반 성능시연보다 운영요건이 엄격하다.

  - 실증이 공공조달과 다른 금융기관 확산으로 이어지는지는 장기간 가동률, 장애·오탐 수준, GPU 대비 총소유비용, 유상전환 여부가 확인돼야 판단할 수 있다.
    * 출처: [정보통신산업진흥원 공식 발표](https://www.nipa.kr/home/4-4-1/17012), 2026.11.24.

## 4. 글로벌 빅테크 동향

□ **Amazon, 자체 실리콘의 경쟁력을 소프트웨어 최적화 기술·인력 확보로 보완**

  ㅇ Amazon은 11월 23일 Decart Optimization Stack의 독점기술을 매입하고 공동창업자와 연구·엔지니어링 인력을 영입하는 계약을 체결했다고 발표했다.

  - 이는 Decart 법인 전체 인수 발표가 아니라 기술자산 매입과 팀 영입 계약이다. 거래 종결은 규제승인 등 선행조건을 충족해야 하며, Amazon은 Decart 기술을 Trainium과 기타 자체 실리콘의 학습·추론 성능 및 비용효율 개선에 활용할 계획이다.
    * 출처: [Amazon, “Amazon to Purchase Decart’s AI Optimization Technology”](https://www.aboutamazon.com/news/company-news/amazon-decart-ai-optimization), 계약 발표 2026.11.23.

  ㅇ Decart는 2025년부터 Trainium에서 하드웨어와 소프트웨어를 함께 최적화해 왔다고 양사가 밝혔다.

  - 자체 칩 경쟁이 설계·제조만으로 완결되지 않고 컴파일러, 커널, 모델 최적화와 전문인력 확보로 이어지는 사례다. 다만 거래 완료 전이므로 실제 제품 반영시점과 비용절감 효과는 아직 확정되지 않았다.
    * 출처: [Amazon 공식 발표](https://www.aboutamazon.com/news/company-news/amazon-decart-ai-optimization), 2026.11.23.

□ **Microsoft, 대규모 장기 강화학습을 위한 내부 인프라를 독립 경쟁자산으로 공개**

  ㅇ Microsoft AI는 11월 23일 내부 강화학습 프레임워크 Rocket을 공개했다. 수천 개 GPU에서 수천 단계의 학습을 수주~수개월간 안정적으로 수행하고, 제3자 모델 증류 없이 MAI Base 2를 후학습하는 것이 목표다.

  - Microsoft가 10월 15일 공개한 MAI Base 2는 활성 매개변수 800억 개, 총 매개변수 2.8조 개의 MoE 기반모델이다. 이번 주의 신규 사건은 기반모델 발표가 아니라 이를 장기간 후학습하기 위한 Rocket의 확장 구조 공개다.
    * 출처: [Microsoft AI, “RL Infrastructure at Microsoft AI”](https://microsoft.ai/news/rl-infrastructure-at-microsoft-ai/), 발표 2026.11.23; [Microsoft AI, “Frontier Pre-training at Microsoft AI”](https://microsoft.ai/news/frontier-pre-training-at-microsoft-ai/), 기반모델 발표 2026.10.15.

  ㅇ Rocket은 장기간 학습에서 누적되는 수치 불일치와 시스템 비효율을 줄이는 데 초점을 둔다.

  - 프런티어 모델 경쟁이 사전학습 규모뿐 아니라 보상 생성, 분산 rollout, 장애복구, 수치 재현성을 포함한 후학습 인프라로 확장되고 있다. 공개 설명만으로 외부 벤치마크 우위를 판단할 수는 없지만, 내부 운영스택이 모델 성능과 개발주기를 좌우하는 방향은 분명하다.
    * 출처: [Microsoft AI 공식 기술자료](https://microsoft.ai/news/rl-infrastructure-at-microsoft-ai/), 2026.11.23.

## 5. 정책·규제동향

□ **AI 반도체 정책의 초점이 개발지원에서 글로벌 협력·공급망 위험 대응으로 확대**

  ㅇ 과학기술정보통신부는 11월 23일 AMD·NVIDIA·Intel 한국지사와 퓨리오사AI·리벨리온·하이퍼엑셀·딥엑스·모빌린트 등 국내외 관련 기업 24개사가 참여한 현안 간담회를 개최했다.

  - 논의범위는 글로벌 기업과 국내 기업의 협력성과 확대, 메모리·기판 등 핵심 부품·소재 수급애로, 미국 정책과 대외 불확실성 대응을 포함했다. 신규 지원사업 확정이나 규제 개정이 아니라 업계 의견수렴 단계다.
    * 출처: [과학기술정보통신부, 「인공지능 반도체 업계 현안 점검…국제 협력·공급망 대응 모색」](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790264), 회의·발표 2026.11.23.

  ㅇ 산업통상부는 11월 25일 팹리스인의 날 행사를 ‘K-팹리스, 솔루션을 넘어 플랫폼 생태계로’를 주제로 열고 설계기업과 제조·소재·장비·수요기업 간 협력을 강조했다.

  - 국내 AI 반도체 정책이 개별 칩 개발보다 메모리·기판·서버·소프트웨어·수요처를 잇는 생태계 관점으로 이동하고 있다. 다만 행사 메시지가 실제 공동개발·조달·해외매출로 전환되는지는 후속 사업과 계약으로 확인해야 한다.
    * 출처: [산업통상부, 「AI 시대, K-팹리스 도약의 열쇠는 ‘상생’」](https://m.korea.kr/briefing/pressReleaseView.do?gubun=pressRelease&newsId=156790694), 행사·발표 2026.11.25.

□ **에이전틱·피지컬 AI의 영향평가와 품질관리가 산업표준 의제로 진입**

  ㅇ 국가기술표준원은 11월 26일 산업 AI 표준화 포럼 총회를 열고 단일 에이전트에서 다중 에이전트 협력으로 확장되는 에이전틱 AI와 물류·자동화 현장에서 작동하는 피지컬 AI의 표준화 방향을 논의했다.

  - 기업이 ISO/IEC 42005를 AI 시스템 영향평가에 적용하고, ISO/IEC 25058을 기반으로 기기 제어 정확도·음성인식 오류율·사물인식 정밀도 등 품질목표를 관리한 사례가 공유됐다.
    * 출처: [국가기술표준원·산업통상부, 「인공지능, 기술 진화에서 산업 대전환까지 표준이 함께 한다」](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790893), 행사·발표 2026.11.26.

  ㅇ 이번 발표는 신규 강제규제가 아니라 민관 표준화 논의와 활용사례 공유다.

  - 그러나 에이전트와 로봇이 실제 업무·설비를 제어할수록 정확도뿐 아니라 영향평가, 추적성, 사람의 개입조건과 다중 에이전트 간 상호운용성이 조달·인증의 기준으로 발전할 가능성이 커졌다.
    * 출처: [국가기술표준원·산업통상부 공식 발표](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790893), 2026.11.26.

## 6. 시사점 및 향후 전망

□ **결론 및 시사점: AI 인프라 경쟁은 용량·칩 성능에서 실행력·운영효율·생태계 통합으로 이동**

  ㅇ 동해 1.2GW 프로젝트의 착공은 국내 AI 인프라가 선언적 투자계획에서 물리적 구축으로 이동한 신호다.

  - 계획용량이 실제 서비스용량으로 전환되기까지 전력계통, 냉각, 인허가, 고객 워크로드, 서버·가속기 공급이라는 연속된 실행위험이 남는다. 국내 솔루션 기업의 시장기회도 국산화 목표보다 테스트베드 통과와 상용운영 실적으로 판별될 것이다.
    * 근거: [과기정통부 동해 AIDC 발표](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156791260), 2026.11.28.

  ㅇ 추론 인프라는 특정 칩을 구매하는 시장에서 비용·응답속도·가용성과 워크로드 적합성을 구매하는 시장으로 이동하고 있다.

  - 멀티실리콘 라우팅, Java·ROCm 이식경로, Isaac ROS·OpenVINO 호환은 모두 하드웨어 차이를 소프트웨어가 흡수하려는 흐름이다. 대체 가속기의 시장진입은 최고성능보다 기존 개발환경을 유지하면서 운영위험과 총소유비용을 낮출 수 있는지에 달려 있다.
    * 근거: [Parasail 기술설명](https://www.parasail.io/blog/large-models-limited-by-memory-positron-titan), 2026.11.24; [TornadoVM 8.2.0](https://tornadovm.readthedocs.io/en/latest/CHANGELOG.html), 2026.11.24; [DEEPX DX-Newton](https://deepx.ai/products/dx-newton/), 확인 2026.11.30.

  ㅇ 대규모 AI 시스템의 생산성은 가속기 수량보다 통신병목·장애·유휴자원을 얼마나 빨리 발견하고 재배치하는지에 좌우된다.

  - AWS의 NCCL 상시 프로파일링과 Microsoft의 장기 RL 인프라 공개는 관측성·수치 안정성·분산운영이 모델 개발의 핵심자산이 됐음을 보여준다. 국내 이기종 클러스터도 가동률 단일지표보다 통신효율, 작업성공률, SLO, 에너지와 복구시간을 함께 평가하는 방향이 적합하다.
    * 근거: [AWS NCCL Profiler](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-nccl-profiler/), 2026.11.23; [Microsoft Rocket](https://microsoft.ai/news/rl-infrastructure-at-microsoft-ai/), 2026.11.23.

  ㅇ 국내 NPU는 금융결제와 로봇처럼 운영요건이 명확한 수요처에서 호환성과 안정성을 검증하는 단계로 이동하고 있다.

  - 실증 건수보다 장기간 가동, 장애율, 모델 이식 소요시간, 전력당 처리량, 유상전환과 반복구매가 산업화의 질을 구분할 것이다. 표준화 논의가 확산되면 이러한 운영데이터가 기업별 홍보수치를 넘어 조달·인증·수출의 공통 근거로 발전할 수 있다.
    * 근거: [NIPA·금융결제원 협약](https://www.nipa.kr/home/4-4-1/17012), 2026.11.24; [국표원 산업 AI 표준화 포럼](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156790893), 2026.11.26.

## 별첨. 정책 제언(안)

| 구분 | 정책목표 | 실행내용 | 핵심 성과지표(예시) |
|---|---|---|---|
| GW급 AIDC 실행관리 | 계획용량의 실제 가동용량 전환과 전후방 산업 연계 | 전력계통·인허가·건설·장비반입·고객확보 단계별 이행관리, 국내 전력·냉각·네트워크·운영솔루션 실증 연계 | 계통연계 확정용량, 단계별 준공률, 상용 워크로드 확보율, 국내 솔루션 실증·유상전환 건수 |
| 이기종 추론 검증 | GPU·NPU·대체가속기의 워크로드별 객관적 비교 | K-Perf를 실제 금융·로봇·공공서비스에 적용하고 성능·SLO·에너지·TCO를 함께 측정, 시험구성과 원자료 공개범위 표준화 | 워크로드별 SLO 충족률, 토큰·건당 비용, 에너지당 처리량, 모델 이식 성공률, 유상전환율 |
| AI 인프라 운영기술 | 대규모 분산학습·추론의 장애 진단과 자원이용 효율 고도화 | GPU/NPU·네트워크·전력·냉각 통합 관측, rank·노드·링크 단위 병목분석, 자동 우회·복구 실증 | 평균 탐지시간, 평균 복구시간, 작업성공률, 통신효율, 유휴 가속기 비율 |
| 호환 생태계 | 국산 NPU의 기존 개발환경 진입비용 축소 | ROS 2·OpenVINO·PyTorch·vLLM·Kubernetes 등 주요 스택별 적합성 시험과 장기 유지보수 체계 구축 | 지원 프레임워크·모델 수, 재작성 없는 이식률, 버전갱신 대응기간, 호환성 회귀시험 통과율 |
| 에이전틱·피지컬 AI 표준 | 영향평가·품질·상호운용 기준의 산업 적용 | ISO/IEC 42005·25058 활용 가이드와 다중 에이전트·로봇 제어 분야 시험항목 개발, 조달·실증 평가와 연계 | 표준 적용 실증 수, 품질목표 충족률, 영향평가 완료율, 국내 제안 국제표준 반영 건수 |
