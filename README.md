# Persona_DNA: Your Personal AI Career Agent 🧬

[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**당신의 모든 경험을 알고 추천해주는 개인 맞춤형 AI 자기소개서 에이전트**

---

## 🧐 프로젝트 소개 (Introduction)

**Persona_DNA**는 자기소개서 작성에 어려움을 겪는 취업 준비생과 이직자를 위한 **로컬-퍼스트(Local-First) AI 에이전트**입니다. 

이제 더 이상 자기소개서 문항 앞에서 어떤 경험을 써야 할지 막막해하지 마세요. 당신의 모든 경험 데이터를 기반으로, 각 문항의 숨은 의도에 가장 적합한 소재를 찾아내고 논리적인 초안까지 생성해 드립니다.

---

## ⚠️ 문제점 (The Problem)

- 수많은 경험 중에 어떤 것을 골라야 할지 결정하기 어렵습니다.
- 문항의 의도에 맞게 경험을 재해석하고 글로 풀어내는 데 너무 많은 시간이 걸립니다.
- 중요한 경험을 잊어버리거나, 더 좋은 소재가 나중에 떠올라 아쉬움을 느낍니다.

---

## ✨ 해결책 (The Solution)

**Persona_DNA**는 **RAG(검색 증강 생성)** 기술을 활용하여 이 문제를 해결합니다. 

당신의 PC에 저장된 경험 데이터베이스에서 자기소개서 문항과 의미적으로 가장 유사한 경험을 찾아내고, LLM(거대 언어 모델)이 이 경험을 바탕으로 **STAR 기법**에 맞춘 완성도 높은 답변 초안을 생성합니다. 

모든 데이터는 당신의 컴퓨터 안에서만 처리되므로, 민감한 개인 정보 유출 걱정 없이 안전하게 사용할 수 있습니다.

---

## 🚀 핵심 기능 (Key Features)

- **경험 데이터베이스 구축**: 흩어져 있는 당신의 모든 경험(프로젝트, 인턴, 아르바이트, 학업 등)을 체계적으로 관리합니다.
- **의미 기반 소재 추천**: 단순 키워드 검색을 넘어, 문항의 맥락과 의도를 파악하여 최적의 경험 소재를 AI가 추천합니다.
- **논리적 초안 자동 생성**: 추천된 소재를 바탕으로 STAR 기법(Situation, Task, Action, Result) 등 논리적 구조에 맞춰 설득력 있는 초안을 즉시 생성합니다.
- **완벽한 프라이버시 보장**: 모든 데이터와 연산은 100% 당신의 로컬 PC에서만 이루어집니다. 서버에 어떠한 정보도 저장하지 않습니다.

---

## 🛠️ 아키텍처 및 기술 스택 (Architecture & Tech Stack)

Persona_DNA는 서버 없이 동작하는 **로컬-퍼스트 아키텍처**를 기반으로 합니다.

- **Frontend (UI/UX)**: Terminal (CLI)
- **Backend (Application Logic)**: Python
- **AI (Core Engine)**:
  - **Orchestration**: LangChain
  - **Vector Database**: ChromaDB (파일 기반 로컬 저장)
  - **Embedding Model**: Hugging Face (Korean-specific models)
  - **LLM**: OpenAI, Anthropic 등 LLM API 연동

---

## 📄 라이선스 (License)

본 프로젝트는 **MIT License**를 따릅니다. 자세한 내용은 `LICENSE` 파일을 참고해주세요.
