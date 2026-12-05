# 모바일 청첩장 (GitHub Pages)

## 폴더 구조
```
wedding/
├── index.html      ← 청첩장 본체 (CONFIG 부분만 수정)
└── images/
    ├── main.jpg    ← 메인 사진 (세로 3:4 권장)
    ├── og.jpg      ← 카톡 미리보기 썸네일 (가로 1200x630 권장)
    └── 01.jpg ~ 06.jpg  ← 갤러리
```
사진은 장당 500KB 이하로 줄여서 올리세요 (모바일 로딩 속도).

## 배포 순서
1. GitHub 가입 → 우측 상단 `+` → **New repository**
   - 이름: `wedding` / **Public** 선택 → Create
2. **Add file → Upload files** 로 `index.html`과 `images` 폴더를 통째로 드래그 → Commit
3. **Settings → Pages**
   - Source: `Deploy from a branch` / Branch: `main`, `/ (root)` → Save
4. 1~2분 뒤 `https://아이디.github.io/wedding/` 접속 확인
5. `index.html` 상단 `og:image`, `og:url`의 `아이디` 부분을 실제 GitHub 아이디로 수정 후 다시 업로드

## 카톡 미리보기가 안 바뀔 때
카카오 캐시 때문이에요. https://developers.kakao.com/tool/debugger/sharing 에서 URL 넣고 **캐시 초기화**.

## 주의
- Public 저장소라 **계좌번호·전화번호가 GitHub에서 누구나 보입니다.** 청첩장 특성상 어차피 공개지만, 결혼식 끝나면 계좌 부분은 지우는 걸 권장.
- 영구 보관용으로 이 폴더 통째로 따로 백업해두세요. `index.html`을 더블클릭하면 오프라인에서도 열립니다.
