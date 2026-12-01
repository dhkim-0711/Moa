# AI 데일리 브리핑 — 2026년 12월 2일

- **선정 시간 범위:** 2026년 11월 30일 08:33:54 ~ 2026년 12월 2일 08:33:54 (한국시간)
- **선정 결과:** 기술·인프라 4건, 산업·시장 3건 / 국내 3건, 해외 4건
- **선정 기준:** 원문의 최초 발표·보도 시점, 실질적으로 새로 추가된 수치·제품·계약·정책 사실, 전날 브리핑과의 비중복 여부를 기준으로 선별

## 1. [해외·기술] 아마존, 오픈웨이트 에이전트 모델 ‘Ergo’와 SRAM 기반 추론 칩 ‘Trainium3SR’ 공개

![Amazon Trainium3SR](https://assets.aboutamazon.com/dims4/default/5b95b02/2147483647/strip/true/crop/2000x1125%2B0%2B0/resize/1320x743%21/quality/90/?url=https%3A%2F%2Fassets.aboutamazon.com%2Faf%2Ff5%2F3c065e9f4eef904c69a4c84010eb%2Fchips-9.jpeg)

### 주요 내용

- 아마존은 소프트웨어 엔지니어링·에이전트 워크플로용 오픈웨이트 모델 Ergo와, Trainium3의 입력 처리에 SRAM 기반 전용 칩의 토큰 생성을 결합한 Trainium3SR 시스템을 공개함.
- AWS 발표 기준 Ergo는 Bedrock에서 초당 400개 이상의 출력 토큰을 생성하며, 제한적 프리뷰인 Turbo 모드는 Trainium3SR 조합으로 최대 초당 2,200개 출력 토큰에 도달한다고 주장함.
- 표준 Ergo 가격은 입력 100만 토큰당 1달러, 출력 100만 토큰당 3달러이며, Trainium3SR은 제한적 프리뷰로 제공되고 수개월간 용량을 확대할 계획임.

### 중요성

- HBM 중심 가속기와 달리 디코드 병목을 대용량 온칩 SRAM으로 분리 처리하는 구조를 상용 클라우드 스택에 투입했다는 점에서 추론 아키텍처 경쟁의 축을 ‘연산량’에서 ‘메모리 이동·토큰 지연’으로 확장한 사례임.
- 최대 2,200토큰/초, 동급 대비 비용·속도 우위 등은 모두 AWS 자체 측정·주장이므로 독립 벤치마크와 실제 동시접속 환경의 성능 검증이 필요함.

### 시사점

- 국내 NPU·메모리 기업은 프리필과 디코드를 분리하는 이기종 추론 구조, SRAM/HBM 계층 최적화, 컴파일러·라우팅까지 묶은 공동 실증을 우선 과제로 검토할 필요.
- 공공 AI 인프라 조달도 단일 칩의 TOPS보다 토큰당 비용, 첫 토큰 지연, 지속 처리량, 전력당 처리량을 함께 평가하는 기준으로 전환 필요.

### 발행일 및 출처

- 아마존 공식 발표일은 2026년 12월 1일(공식 페이지 게시 시각 미표기)이며, 확인 가능한 시각 표기 보도는 12월 2일 02:48 KST에 송고됨.
- 출처: [Amazon 공식 설명](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip), [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/), [Reuters](https://www.reuters.com/business/retail-consumer/amazon-unveils-new-open-weight-ai-model-faster-chip-annual-conference-2026-12-01/)

## 2. [해외·기술] 엔비디아·스페이스X, 궤도 데이터센터용 ‘Kyber Galaxy’ 공동 설계

![NVIDIA Space Computing Platform](https://iprsoftwaremedia.com/219/files/202612/bd05cc4e817ccfe056c19e5fff2b369d/6b0e5be53d6332aeb6d60bf9_nvidia-space-computing-1600x900/nvidia-space-computing-1600x900_f38c28f4-b922-4adf-b4e0-832b17c2ffcf-prv.jpg?v=f38c28f4-b922-4adf-b4e0-832b17c2ffcf)

### 주요 내용

- 엔비디아는 스페이스X와 공동 설계한 궤도 데이터센터 참조 아키텍처 Kyber Galaxy를 공개했으며, Vera Rubin NVL72 기반으로 Rubin GPU 72개와 Vera CPU 36개를 NVLink로 연결하는 구조를 제시함.
- 방사선 내성, 단일사건오류 복구, 저가스 방출 소재, 케이블리스 설계를 포함하며, 지구관측 데이터를 궤도에서 처리하고 지상 추론 수요 일부를 우주로 이전하는 구상임.
- Reuters에 따르면 기존 NVL72 대비 크기·중량을 약 3분의 1 수준으로 줄여 약 0.5톤으로 설계했으며 2027년 발사를 목표로 하나, 실제 배치·경제성은 아직 검증 전 단계임.

### 중요성

- AI 데이터센터의 전력·냉각·부지 제약을 우주 인프라로 확장하려는 첫 대형 GPU 플랫폼 제안으로, 위성 엣지 추론과 지상 대규모 추론의 경계를 재설계할 가능성.
- 발사 비용, 방사선 신뢰성, 열 방출, 우주 잔해, 지상 왕복 지연 등 핵심 변수가 남아 있어 발표된 일정과 성능은 제품 계획이자 기업 전망으로 해석할 필요.

### 시사점

- 한국은 위성영상·재난·기후 분야를 중심으로 우주급 AI 모듈, 방사선 내성 패키징, 경량 열관리 기술을 묶은 실증사업을 검토할 필요.
- 국가 AIDC 정책과 별개로 우주항공청·과기정통부 공동의 ‘궤도 엣지 AI’ 기술 로드맵을 마련하면 위성 제작·반도체·통신 산업을 연결하는 신규 시장 선점 가능.

### 발행일 및 출처

- 엔비디아 공식 발표일은 2026년 12월 1일(공식 페이지 게시 시각 미표기)이며, 확인 가능한 시각 표기 보도는 12월 1일 19:03 KST에 송고됨.
- 출처: [NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex), [Reuters](https://www.reuters.com/business/media-telecom/nvidia-debuts-supercomputer-space-data-centers-amid-lawmakers-scrutiny-ceo-2026-12-01/)

## 3. [해외·기술] AWS, Vera Rubin 기반 EC2 P7 UltraServer·P7-Rubin 인스턴스 정식 제공

![NVIDIA and AWS Vera Rubin](https://blogs.nvidia.com/wp-content/uploads/2026/11/logo-lockup-press-aws-1920x1080-1-1280x720.jpg)

### 주요 내용

- AWS와 엔비디아는 Vera Rubin NVL72 기반 Amazon EC2 P7-VeraRubin UltraServer와 P7-Rubin 인스턴스의 일반 제공을 시작함.
- 엔비디아 발표 기준 P7-VeraRubin은 이전 P6e-GB300 UltraServer 대비 GPU 연산 성능 2.3배, P7-Rubin은 P6-B300 인스턴스 대비 2.6배를 제공한다고 주장함.
- 양사는 모델 학습·추론뿐 아니라 장문맥 추론, 데이터 처리, 엔터프라이즈 에이전트, 로보틱스 시뮬레이션·학습·배포를 연결하는 소프트웨어 통합을 확대함.

### 중요성

- 차세대 GPU 플랫폼이 발표 단계에서 벗어나 퍼블릭 클라우드의 즉시 사용 가능한 상품으로 전환되면서, 자체 데이터센터를 보유하지 않은 기업도 최신 가속기를 서비스 단위로 조달 가능해짐.
- 세대 간 2.3배·2.6배 성능은 엔비디아·AWS 발표치이며, 실제 비용 대비 처리량은 모델 구조·정밀도·네트워크 구성·예약 방식에 따라 달라질 수 있음.

### 시사점

- 국내 AI 사업은 GPU 구매와 클라우드 임차를 이분법적으로 보지 말고, 학습은 예약형 클라우드·지속 추론은 국내 인프라 등 워크로드별 혼합 조달 전략을 설계할 필요.
- 국산 NPU·GPU 실증은 동일 모델·동일 SLA에서 P7 계열과 토큰당 비용·전력·지연을 비교하는 공개 벤치마크를 마련해야 시장 신뢰 확보 가능.

### 발행일 및 출처

- 엔비디아 공식 블로그는 2026년 12월 1일 게시됐으며, 원문에는 세부 게시 시각이 표시되지 않음.
- 출처: [NVIDIA Blog](https://blogs.nvidia.com/blog/aws-vera-rubin-general-availability-amazon-ec2-agentic-physical-ai/), [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)

## 4. [국내·기술] CJ올리브네트웍스, GIST에 GPU 서버 26대·800Gbps AI·HPC 인프라 구축

![CJ OliveNetworks and GIST](https://www.cjolivenetworks.co.kr/file/editorUpload/image/ff87558b-a004-4b5c-8118-a9631a62fd7e)

### 주요 내용

- CJ올리브네트웍스는 다원컴퓨팅과 컨소시엄을 구성해 GIST 슈퍼컴퓨팅센터에 고성능 GPU 서버 26대와 800Gbps 초고속 패브릭 네트워크를 구축하는 사업을 수주함.
- 인프라는 AI 모델 학습·추론, 신소재·신약 개발, 물리·화학 시뮬레이션, 디지털트윈 등 대규모 병렬연산 연구를 지원하도록 설계됨.
- 과기정통부·한국연구재단의 ‘2026년도 AI 기반 대학 과학기술 혁신사업’과 연계해 16개 대학 연구센터가 1차 수요기관으로 자원을 공동 활용할 예정임.

### 중요성

- 개별 연구실 단위 GPU 구매에서 중앙 거점형 공유 인프라로 전환함으로써, 고가 연산자원의 가동률을 높이고 AI for Science 연구의 진입장벽을 낮추는 사례임.
- GPU 수량뿐 아니라 800Gbps 패브릭과 통합 연구플랫폼 연계를 함께 제시해 데이터 이동·작업 스케줄링이 병목이 되는 HPC 운영 문제를 겨냥함.

### 시사점

- 대학 공동 인프라는 장비 구축 이후의 사용자 할당, 데이터 반출입, 재현성, 민감 연구데이터 보안, 성과 측정까지 포함한 운영 규칙을 선제적으로 설계할 필요.
- 향후 국가 GPU 사업에서는 장비 보유량보다 연간 유효 GPU 시간, 평균 대기시간, 연구성과 전환율을 핵심 성과지표로 삼는 방식이 적절함.

### 발행일 및 출처

- CJ올리브네트웍스 공식 발표일은 2026년 12월 1일(세부 시각 미표기)이며, 최초 확인 가능한 시각 표기 보도는 12월 1일 11:05:43 KST임.
- 출처: [CJ올리브네트웍스 보도자료](https://www.cjolivenetworks.co.kr/news/press_release/detail/881), [이데일리](https://www3.edaily.co.kr/News/Read?mediaCodeNo=257&newsId=02643686645674256)

## 5. [국내·산업] 크래프톤, AI 데이터센터·GPU 확보에 5,270억원 투자 결정

![KRAFTON AI Infrastructure Investment](https://img9.yna.co.kr/etc/inner/KR/2026/12/01/AKR20261201146651008_01_i_P4.jpg)

### 주요 내용

- 크래프톤 이사회는 AI 데이터센터 구축·운영 자회사 ‘크래프톤 그리드’ 설립에 2,500억원, GPU 서버·네트워크·스토리지 확보에 2,770억원 등 총 5,270억원 투자를 의결함.
- 크래프톤 그리드는 크래프톤이 지분 100%를 보유하며, GPU 자산 취득 완료 예정일은 2027년 6월 30일로 공시됨.
- 새 인프라는 자체 AI 모델 개발과 사업화에 사용되며, 이번 GPU 투자액은 기존 약 1,000억원 규모 클러스터보다 약 2.7배 큰 수준임.

### 중요성

- 국내 게임사가 단순 GPU 임차를 넘어 데이터센터 법인과 가속기 자산을 동시에 내재화하는 결정으로, 콘텐츠 기업의 AI 인프라 투자 규모가 통신·클라우드 사업자 수준으로 확대되는 흐름임.
- 5,270억원은 이사회 의결·공시된 투자계획이며, 실제 장비 구성·가동률·수익모델은 향후 계약과 사업화 진행에 따라 달라질 수 있음.

### 시사점

- 정부 지원사업은 대기업의 자체 인프라 투자와 중복되지 않도록, 중소 게임사·콘텐츠 기업이 공동 활용할 추론·파인튜닝 인프라와 데이터 생태계에 집중할 필요.
- 데이터센터 전력계통·입지·냉각 인허가와 GPU 조달을 함께 다루는 민간 투자 패스트트랙이 마련되면 국내 기업의 대규모 연산투자 실행 속도 제고 가능.

### 발행일 및 출처

- 금융감독원 DART 공시는 2026년 12월 1일 15:48 KST 접수됐으며, 종합 보도는 같은 날 16:31 KST 송고됨.
- 출처: [DART 유형자산 취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261201800559), [연합뉴스](https://www.yna.co.kr/view/AKR20261201146651008)

## 6. [국내·시장] 11월 반도체 수출 629.8억달러·264.9% 증가…월간 역대 최대

![Korea Semiconductor Exports](https://sokatec.com/cdn/shop/articles/cover0409.png?v=1775706751&width=1024)

### 주요 내용

- 산업통상부가 확정 발표한 11월 전체 수출은 전년 동월 대비 100.2% 증가한 1,216.4억달러로 월간 역대 최대, 반도체 수출은 629.8억달러로 264.9% 증가해 역시 역대 최대를 기록함.
- HBM 수요 확대와 데이터센터용 기업용 SSD 수요·가격 강세가 반도체 실적을 견인했으며, 컴퓨터 수출도 71.3억달러로 410.3% 증가함.
- **새로 확정된 사실:** 전날의 수출 전망·설문이 아니라 정부가 집계한 11월 확정 실적으로, AI 인프라 수요가 반도체뿐 아니라 SSD·철강·냉각장비·전기기기 수출로 확산된 점이 확인됨.

### 중요성

- AI 수요가 메모리 단일 품목을 넘어 서버 저장장치, 변압기·전선, 칠러, 데이터센터용 소재·기계로 파급되면서 한국 수출 포트폴리오의 ‘AI 인프라 연쇄 효과’가 수치로 가시화됨.
- 다만 높은 증가율에는 전년 기저와 가격 상승 효과가 함께 반영돼 있어, 물량·단가·지역별 수요를 분리해 지속성을 판단할 필요.

### 시사점

- 정책은 HBM 생산 확대에 그치지 않고 eSSD, 전력기기, 냉각, 패키징, 데이터센터용 소재 등 연관 공급망의 병목 해소와 중견·중소기업 증설 금융을 연계해야 함.
- 대미·대중 수출이 모두 급증한 만큼, 수출통제·관세·현지조달 규정 변화에 대비한 품목별 시나리오와 공급망 다변화 지원 필요.

### 발행일 및 출처

- 산업통상부 ‘2026년 11월 수출입 동향’은 2026년 12월 1일 11:00 KST 최초 발표됨.
- 출처: [산업통상부 보도자료](https://www.motir.go.kr/kor/article/ATCL3f49a5a8c/172476/view), [원문 PDF](https://www.motir.go.kr/attach/down/095a2dda9c864e1d90d751f7668a1117/1c518cc2b46be58447d92230951193ec/778bdbf5db9ced7c8fd52756c00bf0cd)

## 7. [해외·산업] OpenAI·AWS, Bedrock 사이버 모델·최대 2,500만달러 크레딧·공동 엔지니어링 확대

![OpenAI and AWS Partnership](https://images.ctfassets.net/kftzwdyauwt9/4DyPHqWFzvKSbt5XNS0cCb/4b5da512c5bc9d6950c64d3ab2b85126/OAI_AWS_Partnership_1x1_Art_Card.png?fm=webp&q=90&w=828)

### 주요 내용

- OpenAI와 AWS는 GPT-6 Cyber를 Daybreak Red, GPT-6 Sol·Luna를 Daybreak Blue로 Amazon Bedrock에서 제공하고, GPT-6.2 Cyber도 추가할 계획이라고 발표함.
- 필수서비스 산업의 적격 AWS 고객을 대상으로 OpenAI가 총 최대 2,500만달러의 AWS 크레딧을 지원하며, 고객당 최대 5만달러를 2027년 3월 31일까지 사용할 수 있음.
- 양사는 고객 AWS 환경 안에서 공동 인력으로 배치형 엔지니어링을 제공하고, AWS Continuum의 취약점 맥락 분석과 Daybreak의 검증·수정 시험을 연계할 계획임.

### 중요성

- 범용 모델 API 제휴에서 금융·의료·에너지 등 중요산업의 실제 보안 운영과 현장 엔지니어링까지 결합한 산업별 배포 모델로 협력 범위가 확대됨.
- 모델 접근권, 클라우드 크레딧, 취약점 우선순위화, 현장 구축을 하나의 패키지로 묶어 기업 AI 도입의 기술·예산·운영 장벽을 동시에 낮추려는 전략임.

### 시사점

- 국내 공공·금융·에너지 분야도 보안 AI 도입 시 모델 성능뿐 아니라 데이터 경계, 승인 절차, 인간 최종판단, 취약점 공개·수정 책임을 포함한 운영 통제체계를 함께 조달해야 함.
- 국산 보안모델 지원정책은 학습비 지원만으로는 부족하며, 클라우드 크레딧·레드팀 실증·현장 엔지니어링을 결합한 수요산업 패키지가 필요.

### 발행일 및 출처

- OpenAI 공식 발표일은 2026년 12월 1일(원문 세부 시각 미표기)이며, 확인 가능한 게시 메타데이터는 12월 2일 01:30 KST임.
- 출처: [OpenAI 공식 발표](https://openai.com/index/openai-aws-reinvent-2026/), [OpenAI–AWS 파트너십 안내](https://openai.com/business/partners/aws/)

## 오늘 반드시 볼 핵심 이슈와 전체 흐름

- **오늘 반드시 볼 핵심 이슈:** 아마존 Trainium3SR은 프리필용 가속기와 디코드용 SRAM 칩을 분리·결합해 추론 병목을 재설계했다는 점에서, 국내 NPU·메모리·서버 기업의 공동 대응이 필요한 변화임.
- 글로벌 흐름은 차세대 GPU의 즉시 클라우드 제공, 전용 추론 칩, 궤도 데이터센터까지 연산 인프라의 형태와 위치가 동시에 다변화되는 국면임.
- 국내 흐름은 GIST 공동 HPC, 크래프톤의 5,270억원 민간 투자, 반도체 629.8억달러 수출로 이어져 ‘연구 인프라–민간 자본–수출 공급망’의 연결이 강화되는 모습임.
