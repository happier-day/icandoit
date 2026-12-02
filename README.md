# I can do it! 영어 읽기 홈스쿨 앱

아이패드 Safari에서 바로 녹음되는 독립 실행형 앱이에요.

- 책·시리즈·영상 링크·퀴즈: 구글 시트 「I can do it 책 목록」에서 읽어 와요. 시트를 고치면 앱을 다시 열 때 반영돼요.
- 날짜·퀴즈 점수·녹음: 앱을 쓰는 기기 안에 저장돼요.

## 파일

| 파일 | 역할 |
|---|---|
| index.html | 앱 전체 |
| manifest.webmanifest, icon-*.png | 홈 화면 아이콘 |
| netlify.toml | Netlify 설정 |

## 배포 순서

1. GitHub에서 새 저장소(예: `icandoit`)를 만들고, 이 폴더의 파일을 모두 올려요.
2. Netlify에서 **Add new site → Import an existing project → GitHub**를 고르고 저장소를 선택해요.
3. Build command는 비우고, Publish directory는 `.`로 두고 **Deploy**를 눌러요.
4. 나온 주소(예: `https://icandoit.netlify.app`)를 아이패드 Safari에서 열고, 공유 → **홈 화면에 추가**를 눌러요.

이후 GitHub에서 파일을 바꾸면 Netlify가 자동으로 다시 배포해요. 책·퀴즈 수정은 시트에서만 하면 돼요.
