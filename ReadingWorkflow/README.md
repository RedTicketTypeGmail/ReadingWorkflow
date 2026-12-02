## 영어 독해 학습 에이전트
Gemini로 실제 영어 뉴스 기사를 지문의 일부를 가져와 독해 문제를 내고, 사용자의 답변을 평가한 뒤 추가 질문으로 정답을 유도하는 Workflow 방식의 프로그램입니다.
사용자가 한 기사의 모든 문제를 해결하면, 해당 기사의 핵심 주제와 연관된 새로운 기사를 제시하여 학습을 이어갈 수 있게 합니다.

## 선정이유
영어 단어와 문법을 많이 알고 있더라도 실제 문장에서 해당 표현이 어떤 맥락과 의미로 사용되는지 이해하지 못하면 독해에 활용하기 어렵습니다. 
또 단어의 의미만 암기할 경우 실제 문맥에서 사용되는 뉘앙스나 의미를 잘못 이해할 수도 있습니다.

이에 실제 영어 뉴스 기사를 활용하여 다양한 문맥 속에서 영어를 반복적으로 접할 수 있는 프로그램을 만들어보았습니다. 
특히 하나의 주제와 연관된 여러 기사를 연속적으로 학습하도록 구성하여, 새로운 어휘와 표현을 다양한 맥락에서 접할 수 있도록 하는것을 목표로 했습니다.

## 왜 Workflow 인가
기존의 단순한 AI 대화 방식에는 몇 가지 문제가 있습니다.
```text
AI에게 기사를 요청하면 실제로 존재하지 않는 가짜 기사를 생성할 수 있다.
이전 학습 내용이나 사용자의 약점이 대화가 길어지면서 누락될 수 있다.
이전 대화에서 형성된 학습 맥락을 매번 다시 설명해야 한다.
이 모든걸 사용자가 요청하고자 하는 핵심을 매번 이전 대화에서 긁어모아 전달해줘야하는 불편함이 있다.
```

반면 장점에는..
```text
AI를 이용해 빠른 속도로 기사를 모을 수 있다.
기사를 요구에 맞게 적절하게 변형하여 문제로 만들 수 있다.
이런 부분은 AI를 사용하지 않는다면 하기 힘듦.
```

따라서 모든 것을 하나의 큰 프롬프트로 요청하는게 아니라 문제 생성부분은 AI를 통해서 하되, 가짜 기사 생성을 하는것과 AI가 이전 대화 맥락을 잊어버리는걸 방지해서 시스템에서 맥락을 저장하여 매번 요청에 맞게 핵심 정보를 같이 전달해주는 걸 Workflow 에서 하게 만들었습니다. 

<details>
<summary>실행 영상</summary> 
https://drive.google.com/file/d/1a8M2N71i0j2yerIRLIYyldV5p83f6JS6/view
</details>

<details>
<summary>파일 구조</summary> 

```text
Project
├── README.md 
├── static/
│   ├── app.js         
│   └── style.css
├── templates/
│   └── index.html
├── app_web.py               # Flask 구동.
├── gemini_api.py            # Gemini API 관련.
├── prompts.py               # Gemini API 에 사용되는 프롬프트.
├── reading_session.py       # 독해 문제, 사용자 답변, 평가 상태 및 추가 질문 이력 관리하는 클래스 모음.
├── reading_workflow.py      # 전체적인 학습 흐름 관리. 
└── tavily_api.py            # tavily API 관련.
```
</details>


<details>
<summary>사용 클래스</summary> 
<img width="2124" height="748" alt="image" src="https://github.com/user-attachments/assets/ecec14c9-9b7f-47a8-b136-a35eec5f10e6" />

```text
# Flask
사용자의 HTTP 요청을 받는 서버의 입구.
사용의 요청에 따라 ReadingWorkFlow의 메서드를 호출한다.

# ReadingWorkFlow
전체적인 실행 흐름 제어.

# TavilySearcher
Tavily API의 호출, 응답값 검증, 응답 형식 변환 처리.

# GeminiClient
Gemini API의 호출, 응답값 검증, 응답 형식 변환 처리.

# ReadingSession
현재 학습 중인 기사 한 편에 필요한 정보를 묶어 관리하는 객체.
기사에 포함된 문제를 ReadingQuestion 객체 목록으로 관리    
다음 기사 자료가 정상적으로 준비되면 새 ReadingSession 으로 교체.

# ReadingQuestion
기사에 대한 문제 하나와 그 문제를 해결하는 과정을 관리하는 객체.

# FollowUpAnswer
ReadingQuestion에 사용자가 오답을 제시했을 때, 정답을 유도하기 위한 추가적인 질문을 표현한 객체.
```
</details>

<details>
<summary>간단한 실행도</summary> 
    <img width="1102" height="1056" alt="image" src="https://github.com/user-attachments/assets/47359186-e9de-48c2-8235-5b0ede865fa7" />
</details>

<details>
<summary>전체 실행도</summary> 
    
```mermaid
flowchart TD
    A[학습 시작] --> B[Tavily: 분야별 최신 기사 여러 개 검색]
    B --> C[Gemini: 검색 결과에서 학습할 기사 후보 선별]
    C --> D[사용자: 후보 목록에서 학습할 기사 선택]
    D --> E[Gemini: 사용자가 선택한 기사 기반으로 문제 생성]
    E --> F[사용자: 문제 풀이]

    F --> G[코드: 사용자의 답변 저장]
    G --> H[Gemini: 사용자의 답변과 추가 답변을 종합해 평가]
    H --> L{모든 문제가 정답으로 처리되었는가?}

    L -->|아니오| M{추가 답변 제출이 최대 10회에 도달했는가?}
    M -->|아니오| N[오답 문제에 대해 AI가 생성한 추가 질문 표시]
    N --> O[사용자: 추가 질문에 대한 답변 작성]
    O --> G
    M -->|예| P[추가 질문 한도에 도달하여 현재 학습 중단]

    L -->|예| Q[학습 완료: 모범 답안·기사 번역·추가 지식 공개]
    Q --> R[사용자: 다음 학습을 위한 추천 주제 선택 또는 관심사 입력]
    R --> S[Tavily: 정해진 주제로 관련 기사 검색 및 본문 추출]
    S --> T[Gemini: 관련 기사 기반의 새로운 독해 학습 자료 생성]
    T --> F
```
</details>

# WorkFlow 방식을 선택한 이유
<details>
<summary>1. 가짜 기사 생성 문제</summary>
    
```mermaid
sequenceDiagram
    autonumber

    participant User as 사용자
    participant RW as ReadingWorkflow
    participant RS as ReadingSession
    participant Gemini
    participant Tavily

    User->>RW: 문제에 대한 답변

    Note over RW: 모든 문제 해결

    RW->>RS: 해결한 문제에 대한 ReadingSession 요청
    RS-->>RW: ReadingSession 반환

    RW->>Gemini: ReadingSession을 종합해 다음 주제 추천 요청
    Gemini-->>RW: 주제 반환

    RW-->>User: 다음 주제 추천

    User->>RW: 주제 선택

    RW->>Tavily: 주제에 대한 기사 검색
    Tavily-->>RW: 기사 반환

    RW->>Gemini: 얻은 기사 소스를 바탕으로만 문제 생성
    Gemini-->>RW: 문제 반환

    RW-->>User: 문제 반환
```
```text
가짜 기사 생성문제 해결을 위해 tavily 로 기사 원문 추출 후 그걸 바탕으로만 Gemini 가 문제를 생성하게 하였습니다.
위 시퀸스 다이어그램은 사용자가 이전 기사 질문에 대해 모든 답변을 완료하여 다음 기사가 생성되는 과정입니다.

-- 시퀸스 다이어그램 부가설명 --
(4) 다음 기사는 사용자의 추가 학습을 위해 이전 기사와 맥락이 최대한 이어져야 하므로 Gemini에게 다음 기사 주제 추천을 요청할 때 이전 기사에 대한 ReadingSession을 포함시킵니다. Gemini 는 이를 보고 이전 기사가 무엇이었는지, 사용자는 어떤 문제를 틀렸는지, 어느 부분을 보완해야 할지 등을 판단하여 주제를 생성할 수 있습니다.

(5) 반환된 값에는 다음 주제, 검색 키워드, 해당 주제가 이전 기사와 어떻게 맥락이 연결되어 있는지. 가 포함되어 있어.. 아래 사진과 같이 사용자에게 주제를 추천해줄 수 있습니다.

(8) 사용자가 주제를 선택하게 되면 반환된 검색 키워드를 tavily 에게 전달하여 기사 원문을 추출합니다.

(10) 이전 ReadingSession, (5)에서 반환된 이전 기사와의 연결점, tavily가 반환한 기사 원문을 모두 Gemini 에게 전달하고, tavily가 반환한 기사 원문을 바탕으로만 사용자가 흥미로워할만한 문제를 생성하라고 요청합니다.
```

<img width="1328" height="364" alt="image" src="https://github.com/user-attachments/assets/7afdeba4-ae2b-447c-b1d5-f684782997d9" />
</details>



<details>
<summary>2. 내용 누락 문제</summary>
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/7405b1d2-1e93-4317-9893-322f54a8ef16" />

```text
Agent AI방식에는 대화가 지속되면 이전의 요구사항들이 점차 누락되는 문제가 있습니다.
ReadingSession 클래스는 이를 방지하기 위해 한 기사 세션에 대해 모든 정보를 가지고 있다가 각 프롬프트에 필요한 정보를 제공해줍니다.

아래 코드가 그 예입니다.
article이 tavily가 추출한 기사에 대한 원문으로, 적절한 프롬프트와 그에 대한 입력 데이터를 동적으로 추가해주는 것입니다.
```
```python
def generate_questions_prompt(article):
    return GENERATE_QUESTIONS_PROMPT + _json(article)

GENERATE_QUESTIONS_PROMPT = """
    # 작업 목표
     제공된 실제 영어 뉴스 기사를 분석하여 영어 독해 학습에 필요한 콘텐츠를 생성한다.

     입력으로 제공된 기사의 내용을 기반으로 영어 지문, 한국어 번역,
     독해 질문, 모범 답안, 관련 TMI 및 관련 주제를 생성한다.

     **가장 중요한 원칙은 제공된 기사를 학습 콘텐츠 생성의 유일한 원문으로 사용하는 것이다.**
     기사를 임의로 변경하거나 존재하지 않는 사실을 만들어내지 않는다.

        ...

     # 입력 데이터
"""
```

</details>


## 사용 기술    
```text
Flask, Tavily API, Gemini API
HTML, CSS, JS
```

## AI 에게 도움 받은 내용 
``` text
- prompts.py에서 Gemini API에 전달할 프롬프트를 목적에 맞게 생성.
- Flask 와 프론트엔드 구현.
```

## 실행 방법
<details>
<summary>실행 환경</summary>
    
- Python 3.12
- Flask
- google-genai
- tavily-python
</details>

<details>
<summary>필요 환경변수</summary>
    
| 환경변수 | 설명 |
|---|---|
| `GEMINI_API_KEY` | Gemini API 키 |
| `TAVILY_API_KEY` | Tavily API 키 |
| `GEMINI_MODEL` | 사용할 Gemini 모델 이름 (기본값: `gemini-3.1-flash-lite`) |
</details>


<details>
<summary>실행</summary>
    
1. 라이브러리 설치
```bash
pip install Flask google-genai tavily-python
```

2. Windows PowerShell
```powershell
$env:GEMINI_API_KEY="your_gemini_key"
$env:TAVILY_API_KEY="your_tavily_key"
$env:GEMINI_MODEL="gemini-3.1-flash-lite"

python app_web.py
```
</details>


