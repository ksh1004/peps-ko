# 파이썬 개선 제안서(PEP) 한국어 번역

`peps-ko`는 파이썬 사용자를 위한 비공식 한국어 번역 프로젝트입니다. 파이썬의 문법과 기능이 어떻게 설계되었는지, 코딩 규칙에는 어떤 이유와 예외가 있는지 궁금할 때 읽을 수 있도록 주요 PEP(Python Enhancement Proposal)를 원문 순서대로 완역합니다. [공식 PEP 목록](https://peps.python.org/)

## 번역 문서

**[PEP 8 · 파이썬 코드 스타일 가이드](docs/pep-0008.md)** — 번역 완료. 들여쓰기, 줄 길이, 이름 짓기, 주석 작성 규칙을 코드 예제와 함께 읽을 수 있습니다. [영문 원문](https://peps.python.org/pep-0008/)

**[PEP 20 · 파이썬 젠](docs/pep-0020.md)** — 번역 완료. 팀 피터스가 글로 남긴 열아홉 가지 격언으로 파이썬의 설계 철학을 읽을 수 있습니다. [영문 원문](https://peps.python.org/pep-0020/)

**[PEP 257 · 독스트링 작성 규칙](docs/pep-0257.md)** — 번역 완료. 함수와 클래스에 어떤 내용을 기록하고 여러 줄 독스트링의 들여쓰기를 어떻게 처리하는지 예제로 살펴봅니다. [영문 원문](https://peps.python.org/pep-0257/)

**[PEP 1 · PEP의 목적과 지침](docs/pep-0001.md)** — 번역 완료. 아이디어를 제안서로 작성하는 방법과 PEP를 누가 심사하고 채택하는지 살펴봅니다. [영문 원문](https://peps.python.org/pep-0001/)

PEP 8을 담은 첫 미리보기 버전 `v0.1.0-preview.1`은 공개 준비 중입니다. 정식 버전 `v0.1.0`에 수록할 네 문서의 번역과 검토를 모두 마쳤습니다. [버전별 변경 이력](CHANGELOG.md)

## 원문과 대조하기

번역마다 기준이 된 영문 원본을 `sources/`에 보관합니다. 공식 문서가 나중에 바뀌더라도 당시 원문과 번역을 나란히 읽을 수 있습니다.

| 문서 | 영문 원본 파일 | 출처와 기준 커밋 |
| --- | --- | --- |
| PEP 8 | [스타일 가이드 원본](sources/pep-0008.rst) | [PEP 8 기준 정보](sources/pep-0008.source.json) |
| PEP 20 | [파이썬 젠 원본](sources/pep-0020.rst) | [PEP 20 기준 정보](sources/pep-0020.source.json) |
| PEP 257 | [독스트링 작성 규칙 원본](sources/pep-0257.rst) | [PEP 257 기준 정보](sources/pep-0257.source.json) |
| PEP 1 | [PEP의 목적과 지침 원본](sources/pep-0001.rst) · [흐름도](sources/pep-0001/process_flow.svg) | [PEP 1 기준 정보](sources/pep-0001.source.json) |

번역에서는 의무·권고·허용의 차이를 살리고, 코드의 들여쓰기와 식별자, 문자열을 보존합니다. 설명용 주석은 한국어로 옮길 수 있으며, 주석이나 독스트링의 형식 자체를 보여 주는 예제는 원문 그대로 싣습니다. 해석에 차이가 있으면 공식 영문 원문을 기준으로 합니다.

## 기여하기

오역, 오탈자, 깨진 링크를 발견하면 저장소의 Issues에 PEP 번호와 절 제목을 적어 주세요. 용어를 제안할 때는 영문 표현과 한국어 후보를 함께 적어 주시면 문맥을 대조하기 쉽습니다. 직접 수정할 때는 PEP 한 건의 변경을 하나의 Pull Request로 보내 주세요.

## 라이선스

이 프로젝트의 한국어 번역 기여분에는 CC0 1.0 Universal을 적용합니다. 영문 원본과 원문에서 가져온 코드 예제 및 그림은 해당 문서의 저작권 표기를 따릅니다. PEP 8, PEP 20, PEP 257 원문은 모두 퍼블릭 도메인입니다. PEP 1 원문에는 퍼블릭 도메인과 CC0 1.0 Universal 중 더 허용적인 조건이 적용됩니다.

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/deed.ko) · [PEP 8 저작권 표기](https://peps.python.org/pep-0008/#copyright) · [PEP 20 저작권 표기](https://peps.python.org/pep-0020/#copyright) · [PEP 257 저작권 표기](https://peps.python.org/pep-0257/#copyright) · [PEP 1 저작권 표기](https://peps.python.org/pep-0001/#copyright)
