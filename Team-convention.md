## commit convention

| type | 설명 |
| -- | -- |
| Feat | 새로운 기능 추가 |
| Fix | 버그 수정 |
| Env | 개발 환경 관련 설정 |
| Style | 코드 스타일 수정 (세미 콜론, 인텐트 등 스타일적인 부분) |
| Refactor | 코드 리팩토링 |
| Design | CSS 등 스타일 추가, 수정 |
| Comment | 주석 추가, 수정 |
| Docs | 내부 문서 추가, 수정 |
| Test | 테스트 코드 추가, 수정 |
| Chore | 빌드 관련 코드 추가, 수정 |
| Rename | 파일 및 폴더명 수정 |
| Remove | 파일 삭제 |

```
ex)
git commit -m "Feat: 로그인 기능구현 완료"
```
## git flow branch 전략

### 🔎 Work flow
- 공동 저장소를 개인 원격 저장소로 fork 한다.
- origin(개인 원격 저장소), upstream(공동 원격 저장소)로 저장소를 연결한다.
- 코드 리뷰를 통해 팀원 3명 이상의 approve 후 merge한다.

### 💡 브랜치 전략
- main : 배포되는 브랜치
- develop : 배포 버전을 준비하는 브랜치
- dev-set : 초기 설정을 작업하는 브랜치
- dev-login : 로그인 기능을 작업하는 브랜치
- **작업할 내용의 해당 브랜치에서 본인의 이름 이니셜을 추가하여 브랜치를 생성합니다.(예. dev-login-hgd(홍길동 이니셜)**

<br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/><br/>