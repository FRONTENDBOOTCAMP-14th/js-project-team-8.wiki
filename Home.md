Welcome to the js-project-team-8 wiki!
<h1>1. Git</h1>
<h2>1.1 Git Commit</h2>
<hr>
<p><strong>커밋 메세지 + 이슈번호</strong></p>
<p>🎉 init: 초기 설정
🎨 feat: 기능 추가, 변경
🔥 remove : 파일이나 코드 삭제
🐛 fix: 버그, 오류 수정
📝 docs: <a href="http://readme.md">readme.md</a>, json 파일 등 수정, 라이브러리 설치 (문서 관련, 코드 수정 없음)
💄 style: CSS 등 사용자 UI 디자인 변경 (제품 코드 수정 발생, 코드 형식, 정렬, 주석 등의 변경)
♻️ refactor: 코드 리팩토링
🧪 test: 테스트 코드 추가, 삭제, 변경 등 (코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)
🐎 ci: npm 모듈 설치 등
🐳 chore: 패키지 매니저 설정할 경우, etc 등</p>
<p><strong>커밋 예시</strong></p>
<pre><code class="language-bash">remove : 로그인페이지 파일 삭제

ex ) 어떤 파일을 삭제했을 때 
</code></pre>
<h2>1.2 Git Branch</h2>
<hr>
<p><strong>브랜치 타입</strong></p>

타입 | 설명
-- | --
main | 실제 서비스에 배포되는 브랜치(직접 작업 금지)
develop | 개발 중인 통합 브랜치
feature | 기능 개발 브랜치
fix | 버그 수정
refact | 리팩토링
style | 스타일 수정


<p><strong>브랜치 예시</strong></p>
<p>feature/기능/ 해당 개발자 이름</p>
<p>ex ) 사자가 로그인페이지를 만드는 브랜치 : feature/login/Login</p>
<h1>2. HTML/ CSS</h1>
<h2>2. 1 HTML</h2>
<hr>
<ul>
<li>클래스, 아이디 명은 <code>-</code>를 사용하는 <code>케밥 케이스</code>를 사용</li>
<li>들여쓰기  2칸</li>
<li>태그명, 속성명, 속성값 등에는 모두 소문자만 사용</li>
<li>의미 있는 클래스명 사용</li>
</ul>
<h2>2. 2 CSS</h2>
<hr>
<ul>
<li>클래스, 아이디 명은 <code>-</code>를 사용하는 <code>케밥 케이스</code>를 사용</li>
<li>들여쓰기  2칸</li>
<li>공통된 변수로 색상, 폰트, 사용</li>
</ul>
<!-- notionvc: 865b2486-1ee2-4cde-b19a-8182049c1390 --># 1. Git

## 1.1 Git Commit

---

**커밋 메세지 + 이슈번호** 

🎉 init: 초기 설정
🎨 feat: 기능 추가, 변경
🔥 remove : 파일이나 코드 삭제
🐛 fix: 버그, 오류 수정
📝 docs: [readme.md](http://readme.md/), json 파일 등 수정, 라이브러리 설치 (문서 관련, 코드 수정 없음)
💄 style: CSS 등 사용자 UI 디자인 변경 (제품 코드 수정 발생, 코드 형식, 정렬, 주석 등의 변경)
♻️ refactor: 코드 리팩토링
🧪 test: 테스트 코드 추가, 삭제, 변경 등 (코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)
🐎 ci: npm 모듈 설치 등
🐳 chore: 패키지 매니저 설정할 경우, etc 등

**커밋 예시**

```bash
remove : 로그인페이지 파일 삭제

ex ) 어떤 파일을 삭제했을 때 
```

## 1.2 Git Branch

---

**브랜치 타입**

| 타입 | 설명 |
| --- | --- |
| `main` | 실제 서비스에 배포되는 브랜치(직접 작업 금지) |
| `develop` | 개발 중인 통합 브랜치 |
| `feature` | 기능 개발 브랜치 |
| `fix` | 버그 수정 |
| `refact` | 리팩토링 |
| `style` | 스타일 수정 |

**브랜치 예시**

feature/기능/ 해당 개발자 이름

ex ) 사자가 로그인페이지를 만드는 브랜치 : feature/login/Login

# 2. HTML/ CSS

## 2. 1 HTML

---

- 클래스, 아이디 명은 `-`를 사용하는 `케밥 케이스`를 사용
- 들여쓰기  2칸
- 태그명, 속성명, 속성값 등에는 모두 소문자만 사용
- 의미 있는 클래스명 사용

## 2. 2 CSS

---

- 클래스, 아이디 명은 `-`를 사용하는 `케밥 케이스`를 사용
- 들여쓰기  2칸
- 공통된 변수로 색상, 폰트, 사용