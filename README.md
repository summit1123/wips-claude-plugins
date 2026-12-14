# WIPS Claude 플러그인

| 플러그인 | 설치 후 사용할 수 있는 기능 | 제출 경로 |
| --- | --- | --- |
| [WIPS Patent Search](plugins/wipsclip/README.md) | 선행기술 검색, 청구항 비교, 권리 상태와 심사 이력 조회 | `plugins/wipsclip` |
| [WIPS Patent My Folder](plugins/myfolder/README.md) | 내 폴더별 특허 수와 저장한 특허번호 조회 | `plugins/myfolder` |

## 연결

- [Claude 플러그인](https://claude.ai/customize/plugins)에서 필요한 제품을 설치한 뒤 해당 커넥터를 연결합니다.
- WIPS Patent Search는 WIPSCLIP MCP 이용 권한과 해당 MCP 키가 필요합니다.
- WIPS Patent My Folder는 WINTELIPS 계정과 MyFolder MCP 키가 필요합니다.
- 키와 계정 정보는 윕스 인증 화면에서만 입력합니다. [연결 가이드](https://mcphelp.wipsclip.co.kr/)

## 사용 예시

- **특허 검색**  “배터리 셀 사이의 열전파를 차단하는 미국 특허 5건을 찾아서 차단 방식별로 비교해 줘.”
- **폴더 조회**  “내 폴더별 특허 수를 보여 주고, 전기차 폴더에 저장된 특허번호를 5개만 알려 줘.”
- **두 제품 연결**  “전기차 폴더에 저장된 특허 중 처음 3건의 대표청구항을 비교해 줘.”

## 파일 구성

| 수정 항목 | 각 제품 폴더의 파일 |
| --- | --- |
| 제품명, 한 줄 소개, 버전, 정책 링크 | `.claude-plugin/plugin.json` |
| 상세 소개와 연결 안내 | `README.md` |
| 서버 주소 | `.mcp.json` |
| 로고 | `.claude-plugin/icon.png` |

자체 마켓플레이스의 제품 목록은 [marketplace.json](.claude-plugin/marketplace.json)에서 관리합니다. 제품명과 한 줄 소개를 바꾸면 목록에도 같은 문구를 반영합니다.

[Claude 디렉터리 제출](https://claude.ai/directory/manage/new/plugin) 시 같은 GitHub 저장소에서 제품별 제출 경로를 하나씩 지정합니다.
