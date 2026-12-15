# Alfred 3×5

**업무 기록을 한곳에 두고, 연결한 ChatGPT나 Claude 등 지원 AI에서 같은 맥락으로 일합니다.**

[![Alfred 3×5 웹사이트](https://img.shields.io/badge/Website-Alfred_3%C3%975-242424?style=flat-square)](https://alfred3x5.com) [![Windows용 Alfred 3×5 다운로드](https://img.shields.io/badge/Download-Windows-d90000?style=flat-square)](https://alfred3x5.com/download) [![Alfred 3×5 웹 앱](https://img.shields.io/badge/Web_app-Open-242424?style=flat-square)](https://alfred3x5.com/app/?lang=ko) [![MCP 지원](https://img.shields.io/badge/MCP-HTTPS_%2B_OAuth-242424?style=flat-square)](https://alfred3x5.com/guide/ai) [![지원 언어: 한국어, 영어, 일본어, 중국어, 베트남어](https://img.shields.io/badge/Languages-ko%20%C2%B7%20en%20%C2%B7%20ja%20%C2%B7%20zh%20%C2%B7%20vi-626262?style=flat-square)](https://alfred3x5.com/guide) [![Windows 10 및 Windows 11 지원](https://img.shields.io/badge/Platform-Windows_10%2F11-626262?style=flat-square)](https://alfred3x5.com/download)

Alfred 3×5는 문서, 일정, 이벤트를 한곳에 정리해 두는 업무 기록 보관함입니다. [웹 앱](https://alfred3x5.com/app/?lang=ko)과 [Windows 앱](https://alfred3x5.com/download)에서 직접 기록을 관리할 수 있으며, 승인한 MCP 연결을 통해 ChatGPT나 Claude 같은 외부 AI에서도 필요한 보관함 맥락을 불러와 이어서 작업할 수 있습니다.

[English](./README-EN.md)

- **AI를 바꿔도 남는 기록 (Bring Your Own Memory):** 업무 기록을 특정 AI 대화창에 종속시키지 않고 자신의 보관함에 보관하므로, 사용하는 AI 서비스를 옮겨도 기존 맥락을 유지한 채 일할 수 있습니다.
- **3×5 구조로 정리하는 업무 맥락:** 문서, 일정, 이벤트를 과거·현재·미래의 시간축과 기간·관계·프로젝트·자원·주제의 다섯 분류축으로 정리해 필요한 기록을 빠르게 찾고 연결합니다.
- **선택한 보관함만 여는 AI 접근과 PC 로컬 연동:** 서버 보관함는 승인한 대상과 권한 범위 안에서만 외부 AI에 연결하며, Windows 앱의 PC 로컬 보관함는 별도 로그인 없이 같은 PC의 호환 AI 앱과 직접 연동할 수 있습니다.

<picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/alfred-banner-dark.svg"><img src="./docs/images/alfred-banner-light.svg" alt="Alfred 3×5 브랜드 배너 — Bring Your Own Memory" width="100%"></picture>

<picture><source media="(max-width: 540px) and (prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-phone-present-dark.png"><source media="(max-width: 540px) and (prefers-color-scheme: light)" srcset="./docs/images/dashboard-ko-phone-present-light.png"><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-pc-present-dark.png"><img src="./docs/images/dashboard-ko-pc-present-light.png" alt="Alfred 3×5 현재 대시보드 화면" width="100%"></picture>

<table width="100%">
<thead><tr><th scope="col">PC</th><th scope="col">휴대폰</th></tr></thead>
<tbody>
<tr><td width="77%" align="center"><strong>과거</strong><br><a href="./docs/images/dashboard-ko-pc-past-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-pc-past-dark.png"><img src="./docs/images/dashboard-ko-pc-past-light.png" alt="Alfred 3×5 과거 화면 (PC)" width="612"></picture></a></td><td width="23%" align="center"><strong>과거</strong><br><a href="./docs/images/dashboard-ko-phone-past-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-phone-past-dark.png"><img src="./docs/images/dashboard-ko-phone-past-light.png" alt="Alfred 3×5 과거 화면 (휴대폰)" width="177"></picture></a></td></tr>
<tr><td width="77%" align="center"><strong>현재</strong><br><a href="./docs/images/dashboard-ko-pc-present-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-pc-present-dark.png"><img src="./docs/images/dashboard-ko-pc-present-light.png" alt="Alfred 3×5 현재 화면 (PC)" width="612"></picture></a></td><td width="23%" align="center"><strong>현재</strong><br><a href="./docs/images/dashboard-ko-phone-present-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-phone-present-dark.png"><img src="./docs/images/dashboard-ko-phone-present-light.png" alt="Alfred 3×5 현재 화면 (휴대폰)" width="177"></picture></a></td></tr>
<tr><td width="77%" align="center"><strong>미래</strong><br><a href="./docs/images/dashboard-ko-pc-future-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-pc-future-dark.png"><img src="./docs/images/dashboard-ko-pc-future-light.png" alt="Alfred 3×5 미래 화면 (PC)" width="612"></picture></a></td><td width="23%" align="center"><strong>미래</strong><br><a href="./docs/images/dashboard-ko-phone-future-light.png"><picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/dashboard-ko-phone-future-dark.png"><img src="./docs/images/dashboard-ko-phone-future-light.png" alt="Alfred 3×5 미래 화면 (휴대폰)" width="177"></picture></a></td></tr>
</tbody>
</table>

<sub>화면에 표시된 내용은 이해를 돕기 위해 작성한 가상의 예시 기록입니다.</sub>

**목차:** [시작하기](#시작하기) · [사용 예시](#사용-예시) · [MCP 도구 구성](#mcp-도구-구성) · [3×5 분류](#35-분류) · [팀과 조직](#팀과-조직) · [보안과 권한](#보안과-권한) · [자주 묻는 질문](#자주-묻는-질문) · [문서 링크](#문서-링크) · [요금](#요금) · [라이선스와 저작권](#라이선스와-저작권)

## 시작하기

사용 환경과 AI 연결 방식에 따라 아래 다섯 가지 경로 중 필요한 방법을 선택해 시작할 수 있습니다.

| 쓰는 곳 | 방법 | 설치 |
| --- | --- | --- |
| [웹 앱](https://alfred3x5.com/app/?lang=ko) | 브라우저 로컬 또는 서버 보관함 사용 | 불필요 |
| [Windows 앱](https://alfred3x5.com/download) | PC 로컬 또는 서버 보관함 사용 | Windows 앱 |
| ChatGPT | 호스팅 MCP(OAuth) 커넥터 연결 | 불필요 |
| Claude.ai | 호스팅 MCP(OAuth) 커넥터 연결 | 불필요 |
| Claude Desktop 및 로컬 MCP 지원 AI 앱 | 같은 PC 로컬 MCP(stdio 또는 localhost HTTP) 연결 | Windows 앱 |

### 방법 1. 웹 앱에서 바로 쓰기

1. 브라우저에서 [Alfred 3×5 웹 앱](https://alfred3x5.com/app/?lang=ko)을 엽니다.
2. 로그인 없이 브라우저 로컬 보관함를 사용하거나, 로그인한 뒤 권한이 있는 서버 보관함를 선택합니다.
3. 첫 텍스트 기록을 작성하고 정상적으로 열리는지 확인합니다.

### 방법 2. Windows 앱으로 쓰기

1. [Windows 다운로드 페이지](https://alfred3x5.com/download)에서 Windows 10/11 64비트 설치 파일을 내려받아 설치합니다.
2. Windows 앱을 실행해 PC 로컬 보관함를 열거나, 로그인 후 권한이 있는 서버 보관함를 선택합니다.
3. 첫 텍스트 기록을 작성해 저장하고 다시 열어 확인합니다.

**방법 3·4 연결 준비:** Alfred 웹 앱에서 로그인하고 연결할 서버 보관함을 엽니다. **앱 메뉴 › 설정 › 현재 보관함 AI 접근**에서 필요한 읽기·편집 범위를 확인한 뒤, **앱 메뉴 › 계정 › 외부 AI 연결**의 **연결**을 눌러 서버 주소 `https://alfred3x5.com/mcp`를 복사합니다.

### 방법 3. ChatGPT에서 연결하기

1. ChatGPT에서 **Plugins › + › Add custom MCP server** 메뉴를 엽니다. 계정에 따라 **Apps**에서 사용자 지정 앱을 추가합니다.
2. 이름에 `Alfred`, 서버 주소에 복사한 주소를 입력하고 OAuth 인증을 선택합니다. Alfred 승인 화면에서 계정·보관함·권한 범위를 확인하고 승인합니다.
3. 도구 확인과 등록을 마친 뒤 새 대화에서 `Alfred`를 선택합니다. 허용된 보관함의 작은 기록 하나를 읽어 달라고 요청해 연결을 확인합니다.

ChatGPT에서의 사용 가능 여부와 읽기·쓰기 허용 범위는 사용 중인 ChatGPT 요금제 및 조직 정책에 따라 달라집니다.

### 방법 4. Claude.ai에서 연결하기

1. Claude.ai에서 **Customize › Connectors › + Add › Add custom connector**를 엽니다.
2. 이름에 `Alfred`, 서버 주소에 복사한 주소를 입력하고 OAuth로 인증합니다. Alfred 승인 화면에서 계정·보관함·권한 범위를 확인하고, 추가 후 **Connect**가 표시되면 눌러 승인을 마칩니다.
3. 사용할 대화에서 `Alfred` 커넥터를 켠 뒤 허용된 기록 하나를 읽어 달라고 요청해 연결을 확인합니다.

사용자 지정 커넥터는 지원되는 Claude 계정(Pro, Max, Team, Enterprise 등)에서 사용할 수 있으며, 조직 계정의 경우 소유자나 관리자가 먼저 커넥터를 추가해야 할 수 있습니다.

### 방법 5. Claude Desktop 및 로컬 MCP 지원 AI 앱에서 연결하기

1. Windows 앱을 설치해 실행하고 PC 로컬 보관함를 엽니다(Alfred 로그인은 필요하지 않습니다).
2. **앱 메뉴 › 설정 › 현재 보관함 AI 접근**에서 **읽기만 허용** 또는 **읽기와 수정 허용**을 선택합니다.
3. **stdio:** Claude Desktop 등 같은 PC의 호환 AI 앱에 Windows 앱의 **stdio 설정 복사**로 받은 설정을 등록합니다. 앱에 표시된 경로를 사용하고 Node가 설치되어 있어야 합니다.
4. **localhost HTTP:** 호환 클라이언트를 쓰는 경우 **HTTP 시작**을 누른 뒤 **HTTP 설정 복사 · 토큰 포함**으로 받은 설정을 신뢰하는 같은 PC의 AI 앱에 등록합니다. 사용을 마치면 **HTTP 종료**를 누릅니다.
5. AI 앱에서 허용된 간단한 읽기 요청을 보내 PC 로컬 보관함가 응답하는지 확인합니다.

PC 로컬 MCP는 호스팅 HTTPS OAuth 커넥터(`https://alfred3x5.com/mcp`)와 별개의 방식입니다. 웹 브라우저에서는 PC 로컬 MCP를 실행할 수 없으며, `127.0.0.1` 주소를 Claude.ai 웹 커넥터에 입력해도 내 PC에 연결되지 않습니다.

## 사용 예시

연결된 AI에서는 기존 기록을 읽고 정리하거나, 실제 저장·등록 전에 후보와 변경 내용을 먼저 확인하는 방식으로 요청할 수 있습니다. 아래 문장은 대화창에 그대로 입력해 쓸 수 있는 예시입니다.

- "지난 분기 파트너십 프로젝트 관련 기록만 모아 핵심 결정 사항과 남아 있는 쟁점을 출처 문서 제목과 함께 요약해 줘."
- "전시회 운영 계획 문서의 이전 버전 목록을 확인하고, 직전 버전과 현재 내용에서 바뀐 부분만 먼저 비교해 줘."
- "지난주 주간 회의록에 적힌 날짜를 기준으로 후속 일정 후보를 정리하고, 기존 일정과 겹치는지 확인한 뒤 내가 승인하기 전에는 등록하지 말아 줘."
- "최근 고객 미팅 기록을 바탕으로 프로젝트 요약 초안을 먼저 보여 주고, 저장할 대상과 본문을 내가 확인한 뒤에만 기록으로 저장해 줘."

## MCP 도구 구성

아래 표는 호스팅 MCP 연결을 기준으로 한 도구 구성입니다. 실제로 사용할 수 있는 도구는 연결 방식, 계정 역할, 승인한 권한 범위에 따라 달라지며, 외부 공공 데이터 도구는 해당 데이터 소스가 활성화된 대상 계정에서만 사용할 수 있습니다.

| 분류 · 용도 · 도구 ID |
| --- |
| **보관함** — 연결된 보관함 조회, 생성, 이름 변경<br>`list_workspaces`, `get_workspace`, `create_workspace`, `rename_workspace` |
| **기록** — 문서·이벤트·일정 조회와 저장, 버전 확인 및 복원, 단건 삭제<br>`get_entry`, `get_entry_text`, `get_entry_outline`, `get_entry_section`, `save_entry`, `get_event`, `save_event`, `get_schedule`, `upsert_schedule`, `list_versions`, `restore_record`, `delete_record` |
| **탐색** — 조건 검색, 색인 조회, 대상 목록 및 연관 기록 탐색<br>`query_items`, `query_index`, `list_targets`, `list_related` |
| **내보내기·가져오기** — Markdown 및 번들 형식 내보내기, 가져오기 미리보기와 실행<br>`export_markdown`, `preview_markdown_import`, `import_markdown`, `export_bundle`, `import_bundle` |
| **스킬과 작성 지원** — 작업용 스킬 및 작성 프롬프트 조회<br>`list_skills`, `get_skill`, `get_writing_prompt` |
| **조직** — 조직 생성·조회, 구성원 초대·수락·역할 변경·제거, 보관함 이전<br>`list_organizations`, `get_organization`, `create_organization`, `invite_organization_member`, `accept_organization_invitation`, `update_organization_member_role`, `remove_organization_member`, `move_workspace_to_organization` |
| **목표** — 목표 기록 저장<br>`save_goal` |
| **친구** — 수락된 친구 목록 조회 및 명시적으로 요청한 허용 기록 전달<br>`list_friends`, `send_to_friend` |
| **에이전트 저장소** — 접근이 제어되는 개인 또는 구성원 공유 에이전트 메모 관리<br>`list_agent_storage`, `get_agent_storage`, `put_agent_storage`, `delete_agent_storage` |
| **외부 공공 데이터** — 활성화된 외부 데이터 소스 조회 및 호출(지원 계정 한정)<br>`list_sources`, `call_source` |
| **보안 문서 참조** — 개인 보관함 보안 문서의 허용된 메타데이터와 참조 토큰 조회(평문 미노출)<br>`list_secure_items` |

## 3×5 분류

Alfred 3×5는 기록을 **과거·현재·미래**의 세 시간축과 **기간·관계·프로젝트·자원·주제**의 다섯 분류축으로 구조화합니다. 아래 도식은 기록을 이해하고 연결하는 분류 모델을 설명하기 위한 것이며, 앱의 모든 화면에 격자 형태가 그대로 고정되어 표시된다는 뜻은 아닙니다.

예를 들어 이미 끝난 전시회 미팅 기록은 **과거**에서 해당 **관계**(참석 파트너)와 **프로젝트**에 연결하고, 예정된 후속 미팅 일정은 **미래**의 같은 프로젝트와 기간 맥락에 이어서 관리할 수 있습니다.

<picture><source media="(prefers-color-scheme: dark)" srcset="./docs/images/grid-ko-dark.svg"><img src="./docs/images/grid-ko-light.svg" alt="과거·현재·미래 시간축과 기간·관계·프로젝트·자원·주제 분류축을 보여주는 Alfred 3×5 분류 도식" width="100%"></picture>

## 팀과 조직

서버 환경에서는 개인 보관함와 팀·조직 보관함가 서로 구분되어 운영됩니다. 팀·조직 보관함의 구성원은 역할에 따라 권한이 나뉩니다.

- **소유자(Owner):** 팀 역할을 관리하고 보관함 구성을 운영합니다. 구성원 역할 변경은 소유자만 수행할 수 있습니다.
- **편집자(Editor):** 보관함 안의 기록을 읽고 편집할 수 있습니다.
- **뷰어(Viewer):** 보관함 안의 기록을 읽기 전용으로 확인할 수 있습니다.

구성원 초대는 이메일, `name#0000` 형식의 사용자 식별자, 또는 초대 코드를 통해 진행할 수 있습니다. 연결된 AI가 자체적으로 소유자·편집자·뷰어 역할을 갖는 것은 아니며, 항상 연결을 승인한 사용자의 역할과 부여한 권한 범위 안에서만 동작합니다.

## 보안과 권한

- **승인 기반 서버 접근:** 호스팅 MCP 연결은 사용자가 승인한 보관함에만 접근하며, 현재 계정의 역할과 승인한 권한 범위 안에서 동작합니다.
- **직접 쓰기 전 명시적 확인:** AI가 기록을 직접 저장하거나 수정할 때는 정확한 대상과 변경 내용을 먼저 검토하고 사용자의 명시적 확인을 거쳐야 합니다.
- **단건 삭제 원칙:** AI를 통한 삭제는 대상을 정확히 특정한 기록 한 건에 대해서만 대상과 영향을 확인한 뒤 수행하며, 일괄 삭제를 전제로 하지 않습니다.
- **보안 문서 메타데이터 제한:** 보안 문서 관련 MCP 도구(`list_secure_items`)는 개인 보관함에서 허용된 참조 토큰과 마스킹된 메타데이터만 제공하며, 실제 원문 값을 노출하지 않습니다.
- **같은 PC 로컬 MCP 경계:** PC 로컬 MCP는 같은 PC 내부에서만 동작하며 Alfred 로그인이 필요 없고 브라우저에서는 실행할 수 없습니다. 로컬 HTTP 토큰은 신뢰하는 같은 PC 클라이언트에만 사용하고 외부로 공유하거나 노출하지 마세요.
- **외부 AI 전달 범위 유의:** 연결된 외부 AI가 조회한 기록 내용과 도구 응답은 해당 외부 AI 서비스로 전달될 수 있으므로, 외부 AI 서비스 측의 데이터 보관 정책이나 완전한 비공개성은 Alfred가 보장하지 않습니다.

## 자주 묻는 질문

<details>
<summary>브라우저 로컬 보관함에 쓴 기록이 서버 보관함나 PC 로컬 보관함로 자동 이동되나요?</summary>

아니요. 브라우저 로컬 보관함, PC 로컬 보관함, 서버 보관함는 서로 분리되어 있으며 기록이 자동으로 이동하거나 동기화되지 않습니다.

</details>

<details>
<summary>Windows 앱의 PC 로컬 보관함를 Claude.ai 웹 커넥터에 직접 연결할 수 있나요?</summary>

아니요. PC 로컬 MCP는 같은 PC의 로컬 클라이언트를 위한 방식이며 웹 브라우저에서는 실행할 수 없습니다. `127.0.0.1` 주소를 Claude.ai 웹 커넥터에 입력해도 내 PC에 연결되지 않으므로, Claude.ai에서는 서버 보관함와 호스팅 OAuth 커넥터를 사용해야 합니다.

</details>

<details>
<summary>AI가 기록을 읽을 수는 있는데 수정이나 저장이 되지 않습니다.</summary>

먼저 해당 보관함에서 본인 계정의 역할이 편집 가능한지 확인하세요. 그다음 **앱 메뉴 › 설정 › 현재 보관함 AI 접근**과 OAuth 승인 화면에서 편집 범위가 허용되어 있는지, 외부 AI 서비스의 요금제나 조직 정책에서 쓰기 작업을 제한하는지 확인하세요.

</details>

<details>
<summary>요금제와 세부 조건은 어디에서 확인하나요?</summary>

요금제 구성과 세부 조건은 변경될 수 있으므로, 공식 [요금 페이지](https://alfred3x5.com/pricing)에서 최신 안내를 확인해 주세요.

</details>

## 문서 링크

- [사용자 가이드](https://alfred3x5.com/guide)
- [시작하기 가이드](https://alfred3x5.com/guide/getting-started)
- [AI 연결 가이드](https://alfred3x5.com/guide/ai)
- [기록 종류](https://alfred3x5.com/guide/records)
- [분류와 연결](https://alfred3x5.com/guide/groups)
- [문제 해결](https://alfred3x5.com/guide/troubleshooting)

## 요금

최신 요금제와 이용 조건은 [Alfred 3×5 요금 페이지](https://alfred3x5.com/pricing)에서 확인할 수 있습니다. 도입 및 영업 문의는 `sales@goonies.kr`로 연락해 주세요.

## 라이선스와 저작권

이 저장소는 Alfred 3×5의 공개 소개 문서와 이미지만 포함하며, 제품 소스 코드는 포함되어 있지 않습니다.

Alfred 3×5는 [(주)구니스](https://goonies.kr)에서 개발하고 운영합니다.

© GOONIES (Goonies Corp.). 모든 권리 보유.

<p align="center"><a href="https://github.com/GooniesCo"><img src="./docs/images/goonies-logo.png" alt="(주)구니스 GitHub 조직 로고" width="128"></a></p>
