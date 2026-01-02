---
title: "EPUB/PDF 변환을 위한 마크다운 작성 가이드"
subtitle: "최고 품질의 전자책을 위한 완전한 가이드"
author: "Claude Code"
version: "2.0.0"
date: "2025-12-29"
---

# EPUB/PDF 변환을 위한 마크다운 작성 가이드

이 가이드는 마크다운 파일을 EPUB과 PDF로 변환할 때 최적의 결과물을 얻기 위한 작성 지침입니다. EPUB 3.3 표준, WCAG 2.1 AA 접근성, EAA 2025 법안 준수, 그리고 주요 플랫폼 (Kindle, Apple Books, Kobo) 최적화를 포괄합니다.

---

## 목차

1. [문서 구조](#문서-구조)
2. [EPUB 3.3 확장 메타데이터](#epub-33-확장-메타데이터)
3. [이미지 작성 가이드](#이미지-작성-가이드)
4. [텍스트 서식](#텍스트-서식)
5. [고급 CSS 타이포그래피](#고급-css-타이포그래피)
6. [접근성 가이드라인 (WCAG 2.1 AA / EAA 2025)](#접근성-가이드라인)
7. [멀티미디어 & 인터랙티브 콘텐츠](#멀티미디어--인터랙티브-콘텐츠)
8. [고급 내비게이션](#고급-내비게이션)
9. [플랫폼별 최적화 가이드](#플랫폼별-최적화-가이드)
10. [Obsidian 특화 변환 가이드](#obsidian-특화-변환-가이드)
11. [Pandoc 고급 활용](#pandoc-고급-활용)
12. [파일 최적화 & 성능](#파일-최적화--성능)
13. [종합 검증 워크플로우](#종합-검증-워크플로우)
14. [국제화 (i18n) & 다국어 지원](#국제화-i18n--다국어-지원)
15. [문제 해결](#문제-해결)
16. [빠른 참조](#빠른-참조)

---

## 문서 구조

### 권장 YAML 프론트매터

파일 맨 위에 메타데이터를 추가하세요:

```yaml
---
title: "문서 제목"
subtitle: "부제목 (선택)"
author: "저자명"
date: "2025-01-01"
---
```

**주의**: 프론트매터는 변환 시 자동으로 제거되며 메타데이터만 추출됩니다.

### 제목 구조

문서에는 반드시 **하나의 H1 제목**만 사용하세요:

```markdown
# 책 제목

## 1장: 소개
### 1.1 배경
### 1.2 목적

## 2장: 본론
### 2.1 첫 번째 주제
### 2.2 두 번째 주제

## 3장: 결론
```

**권장 사항**:
- H1(`#`): 책 제목 (1개만)
- H2(`##`): 장/챕터 제목
- H3(`###`): 절/섹션 제목
- H4(`####`): 소절 제목

---

## EPUB 3.3 확장 메타데이터

EPUB 3.3과 전자책 유통 플랫폼을 위한 고급 메타데이터입니다.

### Dublin Core 필수 요소

**기본 메타데이터**:
- `dc:identifier`: 고유 식별자 (ISBN, UUID, DOI)
- `dc:title`: 책 제목
- `dc:creator`: 저자명
- `dc:language`: 언어 코드 (ko, en-US, ja)
- `dc:publisher`: 출판사
- `dc:rights`: 저작권 정보
- `dc:date`: 출판일 (YYYY-MM-DD 형식)
- `dc:subject`: 주제/카테고리

### EPUB 3.3 특화 메타데이터

**고급 설정**:
- `dcterms:modified`: 수정일 (자동 생성)
- `belongs-to-collection`: 시리즈/컬렉션명
- `group-position`: 시리즈 내 순서
- `page-progression-direction`: 페이지 진행 방향 (ltr, rtl)

### 접근성 메타데이터 (EAA 2025 필수)

2025년 6월부터 시행되는 **유럽 접근성 법안(EAA)**은 EU 내 판매되는 모든 전자책에 접근성 메타데이터를 의무화합니다.

```yaml
---
title: "AI 가이드"
subtitle: "완전 입문서"
author: "홍길동"
language: "ko"
identifier: "urn:uuid:12345678-1234-1234-1234-123456789012"
publisher: "테크 출판사"
date: "2025-12-29"
rights: "© 2025 홍길동. All rights reserved."
subjects:
  - "인공지능"
  - "머신러닝"
  - "Python"
accessibility:
  conformsTo: "WCAG 2.1 AA"
  accessMode:
    - "textual"
    - "visual"
  accessModeSufficient:
    - "textual"
  accessibilityFeature:
    - "alternativeText"
    - "readingOrder"
    - "structuralNavigation"
    - "tableOfContents"
  accessibilityHazard:
    - "none"
  accessibilitySummary: "모든 이미지에 대체 텍스트 제공. 완전한 키보드 탐색 지원. 화면 판독기 호환."
---
```

### UUID 생성 방법

고유 식별자(UUID)는 다음 명령어로 생성할 수 있습니다:

```bash
# macOS/Linux
uuidgen

# 결과 예시
E621E1F8-C36C-495A-93FC-0C247A3E6E5F
```

**YAML에 적용**:
```yaml
identifier: "urn:uuid:E621E1F8-C36C-495A-93FC-0C247A3E6E5F"
```

### 언어 코드 레퍼런스

| 언어 | 코드 | 예시 |
|------|------|------|
| 한국어 | `ko` | `language: "ko"` |
| 미국 영어 | `en-US` | `language: "en-US"` |
| 영국 영어 | `en-GB` | `language: "en-GB"` |
| 일본어 | `ja` | `language: "ja"` |
| 중국어(간체) | `zh-CN` | `language: "zh-CN"` |
| 중국어(번체) | `zh-TW` | `language: "zh-TW"` |
| 프랑스어 | `fr` | `language: "fr"` |
| 독일어 | `de` | `language: "de"` |
| 스페인어 | `es` | `language: "es"` |
| 아랍어 | `ar` | `language: "ar"` |

### 접근성 메타데이터 필드 상세

#### accessMode (접근 방식)
콘텐츠에 접근하는 데 필요한 방식:
- `textual`: 텍스트 기반
- `visual`: 시각적 요소
- `auditory`: 청각적 요소 (오디오북)
- `tactile`: 촉각적 요소 (점자)

#### accessModeSufficient (충분한 접근 방식)
콘텐츠를 완전히 이해하는 데 충분한 방식의 조합:
```yaml
accessModeSufficient:
  - "textual"          # 텍스트만으로 충분
  - "textual,visual"   # 텍스트와 시각 요소 모두 필요
```

#### accessibilityFeature (접근성 기능)
제공되는 접근성 기능:
- `alternativeText`: 이미지 대체 텍스트
- `readingOrder`: 명확한 읽기 순서
- `structuralNavigation`: 구조적 탐색 (목차, 랜드마크)
- `tableOfContents`: 목차 제공
- `index`: 색인 제공
- `MathML`: 수학 공식 (MathML 형식)
- `describedMath`: 수식 설명
- `longDescription`: 상세 설명 제공

#### accessibilityHazard (접근성 위험)
잠재적 위험 요소:
- `none`: 없음
- `flashing`: 깜빡이는 효과 (간질 위험)
- `motionSimulation`: 움직임 시뮬레이션
- `sound`: 큰 소리
- `noFlashing`: 깜빡임 없음
- `noMotionSimulation`: 움직임 없음
- `noSound`: 소리 없음

---

## 이미지 작성 가이드

### 기본 문법

**표준 마크다운**:
```markdown
![이미지 설명](images/photo.jpg)
```

**Obsidian 문법** (자동 변환됨):
```markdown
![[photo.jpg]]
![[photo.jpg|대체 텍스트]]
```

### 이미지 권장 사항

#### 1. 이미지 크기

| 용도 | 권장 크기 | DPI | 설명 |
|------|----------|-----|------|
| 표지 | 1400x2100px 이상 | 300 | 2:3 비율, 최소 요구사항 |
| 전체 페이지 | 1200x1600px 이상 | 150-300 | 페이지 전체를 차지 |
| 본문 삽입 | 800x600px 이상 | 150 | 본문 너비에 맞춤 |
| 인라인 | 400x300px 이하 | 72-150 | 텍스트와 함께 배치 |
| 아이콘 | 64x64px ~ 256x256px | - | SVG 권장 |

#### 2. 파일 형식

| 형식 | 권장 용도 | 장점 | 단점 |
|------|----------|------|------|
| JPG | 사진, 복잡한 이미지 | 파일 크기 작음 | 투명 배경 불가 |
| PNG | 다이어그램, 스크린샷 | 투명 배경 지원, 무손실 | 파일 크기 큼 |
| SVG | 로고, 아이콘, 다이어그램 | 확대해도 선명, 파일 작음 | 복잡한 이미지 불가 |
| WebP | 모던 웹 이미지 | 우수한 압축률 | 구형 리더기 지원 제한 |

**권장 전략**:
- **사진**: JPG (80-85% 품질)
- **다이어그램/차트**: PNG 또는 SVG
- **스크린샷**: PNG
- **아이콘**: SVG (fallback PNG 제공)

#### 3. 파일명 규칙

**좋은 예**:
```
chapter1-diagram.png
product-screenshot-2025.jpg
logo-main.svg
figure-3-1-algorithm-flow.png
```

**피해야 할 예**:
```
IMG_20250101_123456.jpg  # 의미 없는 이름
스크린샷 2025-01-01.png   # 공백 포함 (URL 인코딩 문제)
image (1).png            # 특수문자
图片.jpg                 # 비ASCII 문자 (호환성 문제)
```

**파일명 작성 원칙**:
- 소문자 사용
- 공백 대신 하이픈(`-`) 또는 언더스코어(`_`) 사용
- ASCII 문자만 사용 (영문, 숫자, 하이픈)
- 의미 있는 설명적 이름
- 버전/날짜 포함 (필요시)

### 이미지 배치 팁

#### 페이지 분할 방지

큰 이미지는 자동으로 한 페이지 내에 맞춰집니다:
- **EPUB**: 화면 높이의 85% 이내
- **PDF**: 22cm 이내 (A4 기준)

**CSS로 페이지 분할 방지**:
```css
figure, img {
  page-break-inside: avoid;
  break-inside: avoid;
}
```

#### 이미지와 텍스트 간격

이미지 전후에 빈 줄을 넣어 구분하세요:

```markdown
본문 텍스트입니다.

![다이어그램](diagram.png)

다음 본문 텍스트입니다.
```

#### 연속 이미지

여러 이미지를 연속으로 배치할 때:

```markdown
## 갤러리

![사진 1: 풍경](photo1.jpg)

![사진 2: 인물](photo2.jpg)

![사진 3: 정물](photo3.jpg)
```

**주의**: 이미지 사이에 빈 줄을 넣어 분리하세요.

#### 캡션 추가

마크다운에서는 이미지 바로 아래 텍스트를 캡션으로 사용할 수 있습니다:

```markdown
![알고리즘 흐름도](algorithm-flow.png)

**그림 3-1**: 주요 알고리즘의 흐름도. 입력 검증 → 처리 → 출력 단계를 보여줍니다.
```

### 이미지 최적화

#### 파일 크기 가이드라인

| 이미지 유형 | 최대 크기 | 최적 크기 | 설명 |
|------------|----------|----------|------|
| 표지 | 2MB | 500KB-1MB | JPG 85% 품질 |
| 본문 사진 | 500KB | 200-300KB | JPG 80% 품질 |
| 다이어그램 | 200KB | 50-100KB | PNG-8 또는 SVG |
| 스크린샷 | 300KB | 100-200KB | PNG 최적화 |
| 아이콘 | 50KB | 5-20KB | SVG 또는 PNG |

**전체 EPUB 크기 제한**:
- Apple Books: 2GB (권장 50MB 이하)
- Amazon KDP: 650MB (권장 50MB 이하)
- Kobo: 100MB (권장 50MB 이하)

#### ImageMagick으로 최적화

```bash
# JPG 최적화 (80% 품질)
convert input.jpg -quality 80 -strip output.jpg

# PNG 최적화
pngquant --quality 65-80 input.png -o output.png

# 이미지 리사이즈
convert input.jpg -resize 800x600 output.jpg

# 일괄 처리
find images/ -name "*.jpg" -exec convert {} -quality 80 -strip {} \;
```

#### Python Pillow로 최적화

```python
from PIL import Image

# JPG 최적화
img = Image.open('input.jpg')
img.save('output.jpg', optimize=True, quality=80)

# PNG 최적화
img = Image.open('input.png')
img.save('output.png', optimize=True)

# 리사이즈
img = Image.open('input.jpg')
img.thumbnail((800, 600))
img.save('output.jpg', quality=85)
```

---

## 텍스트 서식

### 강조

```markdown
**굵은 글씨** - 중요한 용어, 키워드
*기울임* - 외래어, 강조
~~취소선~~ - 삭제된 내용
==하이라이트== - Obsidian 문법 (자동 **굵은 글씨**로 변환)
```

### 목록

**순서 없는 목록**:
```markdown
- 항목 1
- 항목 2
  - 하위 항목 2-1
  - 하위 항목 2-2
- 항목 3
```

**순서 있는 목록**:
```markdown
1. 첫 번째
2. 두 번째
   1. 하위 항목
   2. 하위 항목
3. 세 번째
```

**체크리스트** (Obsidian):
```markdown
- [ ] 미완료 항목
- [x] 완료 항목
- [ ] 다른 미완료 항목
```

### 인용문

```markdown
> 이것은 인용문입니다.
> 여러 줄로 작성할 수 있습니다.
>
> 새 단락도 포함할 수 있습니다.
```

**Obsidian 콜아웃** (자동 변환):
```markdown
> [!note]
> 참고 사항입니다.

> [!warning]
> 주의 사항입니다.

> [!tip]
> 유용한 팁입니다.
```

### 링크

#### 외부 링크

```markdown
[링크 텍스트](https://example.com)

# 명시적 링크 (권장)
[EPUB 3.3 공식 명세](https://www.w3.org/TR/epub-33/)

# 비추천
[여기를 클릭하세요](https://example.com)
```

#### Obsidian 내부 링크 (자동 변환)

```markdown
[[문서명]]          → "문서명"으로 변환
[[문서명|표시]]     → "표시"로 변환
[[#섹션제목]]       → "섹션제목"으로 변환
[[문서#섹션|표시]]  → "표시"로 변환
```

**주의**: 내부 링크는 EPUB/PDF에서 일반 텍스트로 변환됩니다. 크로스 레퍼런스는 명시적 링크를 사용하세요.

---

## 코드

### 인라인 코드

```markdown
`변수명`이나 `함수명()`을 표시할 때 사용합니다.
```

### 코드 블록

````markdown
```python
def hello():
    print("Hello, World!")
```
````

**권장 사항**:
- 언어 태그 명시 (python, javascript, bash, css, html 등)
- 코드는 80자 이내로 작성 (PDF에서 잘림 방지)
- 긴 코드는 줄바꿈으로 분리

### 긴 코드 처리

```markdown
# ✅ 좋은 예 - 줄바꿈
result = very_long_function_name(
    parameter1,
    parameter2,
    parameter3
)

# ❌ 피해야 할 예 - 한 줄로 작성
result = very_long_function_name(parameter1, parameter2, parameter3, parameter4, parameter5)
```

### 지원 언어 태그

| 언어 | 태그 | 예시 |
|------|------|------|
| Python | `python` | ` ```python ` |
| JavaScript | `javascript`, `js` | ` ```javascript ` |
| TypeScript | `typescript`, `ts` | ` ```typescript ` |
| Bash | `bash`, `shell` | ` ```bash ` |
| HTML | `html` | ` ```html ` |
| CSS | `css` | ` ```css ` |
| JSON | `json` | ` ```json ` |
| YAML | `yaml` | ` ```yaml ` |
| SQL | `sql` | ` ```sql ` |
| C++ | `cpp`, `c++` | ` ```cpp ` |
| Java | `java` | ` ```java ` |
| Rust | `rust` | ` ```rust ` |
| Go | `go` | ` ```go ` |

---

## 표

### 기본 표

```markdown
| 헤더 1 | 헤더 2 | 헤더 3 |
|--------|--------|--------|
| 셀 1   | 셀 2   | 셀 3   |
| 셀 4   | 셀 5   | 셀 6   |
```

### 정렬

```markdown
| 왼쪽 | 가운데 | 오른쪽 |
|:-----|:------:|-------:|
| L    |   C    |      R |
```

### 표 작성 팁

**권장 사항**:
- 셀 내용은 20자 이내
- 열 수는 5개 이내
- 복잡한 데이터는 여러 표로 분리
- 표에는 반드시 헤더 행 포함 (접근성)

**피해야 할 사항**:
- 매우 긴 셀 내용 (잘림)
- 너무 많은 열 (좁아짐)
- 셀 안에 복잡한 마크다운

---

## 고급 CSS 타이포그래피

전문가급 조판을 위한 CSS 기법입니다.

### 페이지 분할 제어

```css
/* 제목 다음에는 항상 페이지 유지 */
h1, h2, h3 {
  page-break-after: avoid;
  break-after: avoid-page;
}

/* 이미지는 페이지 중간에 분할 금지 */
figure, img {
  page-break-inside: avoid;
  break-inside: avoid;
}

/* 코드 블록 분할 방지 */
pre {
  page-break-inside: avoid;
}

/* 강제 페이지 분할 */
.chapter-end {
  page-break-after: always;
}
```

**마크다운 적용**:
```markdown
## 1장: 소개

내용...

<div class="chapter-end"></div>

## 2장: 본론
```

### 고아/과부 제어 (Orphans & Widows)

**고아(Orphan)**: 페이지 끝에 홀로 남은 줄
**과부(Widow)**: 새 페이지 시작에 홀로 있는 줄

```css
p {
  orphans: 3;  /* 페이지 끝에 최소 3줄 유지 */
  widows: 3;   /* 새 페이지 시작에 최소 3줄 */
}
```

### 하이픈 연결 규칙

```css
/* 언어별 하이픈 규칙 */
:lang(ko) {
  word-break: keep-all;  /* 한글: 단어 중간 분리 금지 */
  line-break: strict;    /* 엄격한 줄바꿈 */
}

:lang(en) {
  hyphens: auto;  /* 영어: 자동 하이픈 */
  hyphenate-limit-chars: 6 3 3;  /* 최소 6자, 앞3/뒤3자 */
}

:lang(ja) {
  line-break: strict;  /* 일본어: 엄격한 줄바꿈 */
}
```

### 초성/중성/종성 제어 (한글 전용)

```css
/* 한글 글자 분리 방지 */
p {
  word-break: keep-all;
  line-break: strict;
}
```

### Drop Cap (단락 첫 글자 장식)

```css
.chapter-start::first-letter {
  font-size: 3em;
  line-height: 0.9;
  float: left;
  margin: 0.1em 0.1em 0 0;
  font-weight: bold;
}
```

```markdown
<p class="chapter-start">
옛날 옛적에 한 나라가 있었습니다...
</p>
```

### CSS Grid/Flexbox 레이아웃

**2단 레이아웃**:
```css
.two-column {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2em;
}
```

```markdown
<div class="two-column">

왼쪽 열 내용...

오른쪽 열 내용...

</div>
```

### 반응형 타이포그래피

```css
/* 화면 크기별 폰트 조정 */
body {
  font-size: 16px;
}

@media (min-width: 600px) {
  body { font-size: 18px; }
}

@media (min-width: 1200px) {
  body { font-size: 20px; }
}

/* Clamp를 사용한 유동 타이포그래피 */
h1 {
  font-size: clamp(1.5rem, 2vw + 1rem, 3rem);
}
```

### 다크 모드 대응

```css
/* 시스템 테마 감지 */
@media (prefers-color-scheme: dark) {
  body {
    background-color: #1a1a1a;
    color: #e0e0e0;
  }

  code {
    background-color: #2d2d2d;
    color: #f0f0f0;
  }

  a {
    color: #58a6ff;  /* 다크 모드용 링크 색상 */
  }
}

/* Apple Books 다크 모드 */
.ibooks-dark-theme {
  background-color: #000;
  color: #fff;
}

.ibooks-dark-theme code {
  background-color: #1a1a1a;
  color: #e0e0e0;
}
```

---

## 접근성 가이드라인

**WCAG 2.1 AA / EAA 2025 준수**

2025년 6월부터 전면 시행되는 **유럽 접근성 법안(European Accessibility Act, EAA)**은 유럽 연합 내에서 판매되는 모든 전자책에 대해 엄격한 접근성 표준 준수를 의무화합니다. 이는 사실상 EPUB 제작자에게 웹 콘텐츠 접근성 가이드라인인 **WCAG 2.1의 Level AA** 수준을 달성할 것을 요구합니다.

### 필수 접근성 요구사항

#### 1. 이미지 대체 텍스트 (Alt-text)

**모든 유의미한 이미지에 alt 속성 필수**:

```markdown
# ✅ 좋은 예
![파이썬 데이터 구조를 보여주는 다이어그램: 리스트, 딕셔너리, 튜플의 메모리 구조 비교](data-structures.png)

# ✅ 좋은 예 (차트)
![2025년 1분기 매출 그래프: 1월 100만원, 2월 150만원, 3월 200만원으로 상승 추세](sales-q1-2025.png)

# ❌ 나쁜 예
![](screenshot.png)
![이미지](diagram.png)
![그림 3-1](figure.png)
```

**대체 텍스트 작성 원칙**:
1. **125자 이내**로 핵심 정보 전달
2. 이미지를 보지 않고도 내용을 이해할 수 있게 작성
3. "이미지", "사진", "그림" 등의 불필요한 단어 제외
4. 장식용 이미지는 빈 alt 사용: `![](decoration.png)`
5. 차트/그래프: 핵심 데이터와 트렌드 설명
6. 코드 스크린샷: 코드 내용을 텍스트로 제공하고 이미지는 보조

**유형별 대체 텍스트 예시**:

| 이미지 유형 | 나쁜 예 | 좋은 예 |
|------------|---------|---------|
| 차트 | "매출 차트" | "2025년 분기별 매출: Q1 100만원, Q2 150만원, Q3 180만원, Q4 200만원. 꾸준한 상승세" |
| 다이어그램 | "프로세스 다이어그램" | "사용자 로그인 프로세스: 이메일 입력 → 비밀번호 입력 → 인증 → 대시보드 이동" |
| 스크린샷 | "앱 화면" | "GitHub Issues 페이지 스크린샷: 'New Issue' 버튼이 오른쪽 상단에 위치" |
| 인물 사진 | "사진" | "홍길동 대표이사, 정장 차림으로 미소 짓는 모습" |
| 장식용 | "장식" | ` ` (빈 alt-text) |

#### 2. 수학 공식 접근성

**MathML 사용 (EPUB 3.3 권장)**:

```markdown
# 인라인 수식
피타고라스 정리: $a^2 + b^2 = c^2$

# 블록 수식
$$
E = mc^2
$$
```

**대체 텍스트 필수**:
```html
<math alttext="E equals m times c squared">
  <mrow>
    <mi>E</mi>
    <mo>=</mo>
    <mi>m</mi>
    <msup>
      <mi>c</mi>
      <mn>2</mn>
    </msup>
  </mrow>
</math>
```

**복잡한 수식 설명 추가**:
```markdown
$$
\int_{a}^{b} f(x) dx = F(b) - F(a)
$$

**설명**: a에서 b까지 함수 f(x)의 정적분은 F(b) 빼기 F(a)와 같습니다. 여기서 F는 f의 부정적분입니다.
```

#### 3. 시맨틱 HTML 구조

**의미론적 마크업 사용**:

| HTML 요소 | 용도 | 마크다운 자동 변환 |
|-----------|------|-------------------|
| `<section>` | 장/챕터 구분 | `## 장 제목` |
| `<aside>` | 사이드바, 노트 | `> [!note]` (Obsidian) |
| `<figure>` | 이미지 컨테이너 | `![](image.jpg)` |
| `<figcaption>` | 이미지 캡션 | 이미지 바로 아래 **텍스트** |
| `<code>` | 인라인 코드 | `` `code` `` |
| `<pre>` | 코드 블록 | ` ```language ` |
| `<nav>` | 내비게이션 | 목차 (자동 생성) |
| `<article>` | 독립적 콘텐츠 | 각 챕터 |
| `<header>` | 헤더 | 문서 시작 |
| `<footer>` | 푸터 | 문서 끝 |

**피해야 할 것**:
```html
<!-- ❌ 의미 없는 div 남용 -->
<div class="title">제목</div>
<div class="content">내용</div>

<!-- ✅ 시맨틱 태그 사용 -->
<h1>제목</h1>
<p>내용</p>
```

#### 4. 제목 계층 구조

**올바른 제목 계층**:
```markdown
# 책 제목 (H1 - 하나만)

## 1장: 소개 (H2)
### 1.1 배경 (H3)
#### 1.1.1 역사적 맥락 (H4)
### 1.2 목적 (H3)

## 2장: 본론 (H2)
### 2.1 주제 (H3)
```

**피해야 할 것**:
```markdown
# 제목 (H1)
### 건너뛰기 (H3) ❌ - H2를 건너뜀
## 다시 돌아옴 (H2)
```

**중요**: 제목 레벨을 건너뛰지 마세요. 화면 판독기 사용자는 제목 계층으로 문서 구조를 파악합니다.

#### 5. 언어 선언

**문서 언어 명시 (필수)**:
```yaml
---
language: "ko"  # 한국어
---
```

**문서 내 다국어 혼용 시**:
```markdown
한국어 문장입니다. <span lang="en">This is English text.</span> 다시 한국어.

이 기술은 <span lang="ja">機械学習</span>이라고도 불립니다.
```

#### 6. 표 접근성

**헤더 행 필수**:
```markdown
| 제목 1 | 제목 2 | 제목 3 |
|--------|--------|--------|
| 데이터 | 데이터 | 데이터 |
```

**복잡한 표는 설명 추가**:
```markdown
**표 3-1**: 2025년 분기별 매출 현황 (단위: 백만원)

| 분기 | 제품 A | 제품 B | 합계 |
|------|--------|--------|------|
| Q1   | 100    | 80     | 180  |
| Q2   | 120    | 90     | 210  |
```

#### 7. 링크 접근성

**명시적 링크 텍스트**:
```markdown
# ✅ 좋은 예
[EPUB 3.3 공식 명세](https://www.w3.org/TR/epub-33/)
[Pandoc 사용자 가이드](https://pandoc.org/MANUAL.html)

# ❌ 나쁜 예
[여기를 클릭하세요](https://example.com)
[더 보기](https://example.com)
[링크](https://example.com)
```

#### 8. 색상 대비

**WCAG 2.1 AA 기준**:
- **일반 텍스트**: 최소 4.5:1 대비율
- **큰 텍스트** (18pt+ 또는 14pt+ 굵게): 최소 3:1 대비율

```css
/* ✅ 충분한 대비 */
body {
  background-color: #ffffff;
  color: #000000;  /* 21:1 대비율 */
}

/* ❌ 불충분한 대비 */
body {
  background-color: #ffffff;
  color: #cccccc;  /* 1.6:1 대비율 - 부족 */
}
```

**색상만으로 정보 전달하지 않기**:
```markdown
# ❌ 나쁜 예
중요한 내용은 빨간색으로 표시되어 있습니다.

# ✅ 좋은 예
**중요**: 다음 내용을 반드시 숙지하세요.
```

### 접근성 체크리스트

**변환 전 확인**:
- [ ] 모든 이미지에 의미 있는 alt 텍스트 제공 (125자 이내)
- [ ] 제목 계층 구조 올바름 (H1→H2→H3, 건너뛰지 않음)
- [ ] H1 제목이 하나만 있음
- [ ] 모든 표에 헤더 행 있음
- [ ] 링크 텍스트가 의미 있음 ("여기 클릭" 금지)
- [ ] 색상만으로 정보 전달하지 않음
- [ ] 언어 메타데이터 명시
- [ ] 수학 공식에 대체 텍스트 제공
- [ ] 코드 블록에 언어 태그 명시

**변환 후 확인**:
- [ ] EPUBCheck 통과
- [ ] ACE 접근성 검증 통과
- [ ] 화면 판독기로 테스트 (VoiceOver, NVDA 등)
- [ ] 키보드만으로 모든 기능 접근 가능
- [ ] 색상 대비 검증 (WebAIM Contrast Checker)

---

## 멀티미디어 & 인터랙티브 콘텐츠

EPUB 3.3은 오디오, 비디오, 인터랙티브 콘텐츠를 지원합니다.

### 오디오 임베딩

**지원 형식**: MP3, MP4 (AAC), OGG

```html
<audio controls="controls" src="audio/narration.mp3">
  <p>오디오를 지원하지 않는 리더기입니다.
     <a href="audio/narration.mp3">오디오 파일 다운로드</a></p>
</audio>
```

**접근성 필수 요소**:
- `controls` 속성: 재생 제어 제공
- Fallback 텍스트: 오디오 지원하지 않는 기기 대응
- **Transcript (대본) 제공**: 청각 장애 사용자를 위한 텍스트 버전

**예시 with Transcript**:
```markdown
<audio controls src="interview.mp3">
  <a href="interview.mp3">인터뷰 오디오 다운로드</a>
</audio>

**오디오 대본**:
> Q: 프로젝트의 목표는 무엇인가요?
> A: 저희 프로젝트는...
```

### 비디오 임베딩

**지원 형식**: MP4 (H.264), WebM

```html
<video controls="controls" poster="video-poster.jpg">
  <source src="video/demo.mp4" type="video/mp4"/>
  <p>비디오를 지원하지 않는 리더기입니다.
     <a href="video/demo.mp4">비디오 파일 다운로드</a></p>
</video>
```

**권장 사항**:
- **파일 크기**: 50MB 이하 (EPUB 전체 크기 제한 고려)
- **해상도**: 1280x720 (HD) 이하
- **비트레이트**: 1Mbps 이하
- **자막**: WebVTT 형식으로 제공 (접근성)

**자막 포함 예시**:
```html
<video controls>
  <source src="demo.mp4" type="video/mp4"/>
  <track kind="subtitles" src="subtitles-ko.vtt" srclang="ko" label="한국어"/>
  <track kind="subtitles" src="subtitles-en.vtt" srclang="en" label="English"/>
</video>
```

### 인터랙티브 콘텐츠

#### JavaScript 사용

```html
<button onclick="checkAnswer()">정답 확인</button>

<script>
function checkAnswer() {
  // Apple Books, Google Play Books에서 작동
  alert("정답입니다!");
}
</script>
```

**호환성 주의**:
- ✅ **Apple Books**: JavaScript 지원
- ✅ **Google Play Books**: JavaScript 지원
- ❌ **Kindle**: JavaScript 미지원
- ❌ **Kobo E-Ink**: JavaScript 미지원

**권장 대안**:
- 외부 링크로 웹 기반 퀴즈 제공
- PDF에서는 JavaScript 대신 폼 필드 사용

### 미디어 폴백 전략

```markdown
# 레벨 1: 임베딩 시도 (Apple Books, Google Play)
<video src="demo.mp4" controls></video>

# 레벨 2: 외부 링크 (Kindle, Kobo)
[동영상 보기 (YouTube)](https://youtube.com/watch?v=...)

# 레벨 3: 스크린샷 + 설명 (모든 플랫폼)
![동영상 주요 장면 스크린샷: 프로그램 실행 화면](video-screenshot.png)

**동영상 요약**: 이 영상에서는 프로그램을 실행하는 3단계 과정을 보여줍니다...
```

### 플랫폼별 멀티미디어 지원

| 기능 | Kindle | Apple Books | Kobo | Google Play |
|------|--------|-------------|------|-------------|
| 오디오 | ❌ | ✅ MP3, AAC | ❌ | ✅ MP3 |
| 비디오 | ❌ | ✅ MP4 | ❌ | ✅ MP4 |
| JavaScript | ❌ | ✅ | ❌ | ✅ |
| 인터랙티브 | ❌ | ✅ | ❌ | ✅ |
| 자막 (WebVTT) | ❌ | ✅ | ❌ | ✅ |

---

## 고급 내비게이션

### 목차 (TOC) 최적화

#### 자동 TOC 생성

```yaml
---
toc: true
toc-depth: 3  # H1, H2, H3까지 포함
toc-title: "목차"
---
```

#### 커스텀 TOC 순서

```markdown
# 서문 {.unnumbered}  # 목차에서 번호 제거

# 1장. 소개 {#intro}  # 커스텀 ID 지정

## 1.1 배경 {#background}
```

#### TOC에서 특정 섹션 제외

```markdown
## 부록 A {.unlisted}  # 목차에 표시하지 않음
```

### Page List (페이지 목록)

**인쇄판 페이지 번호 매핑** (학술 문서에 유용):

```html
<nav epub:type="page-list">
  <h2>페이지 목록</h2>
  <ol>
    <li><a href="chapter1.xhtml#page1">1</a></li>
    <li><a href="chapter1.xhtml#page2">2</a></li>
    <li><a href="chapter2.xhtml#page3">3</a></li>
  </ol>
</nav>
```

**마크다운에서 페이지 마커**:
```markdown
<span id="page1" epub:type="pagebreak" role="doc-pagebreak" aria-label="페이지 1"/>

# 1장 시작

내용...

<span id="page2" epub:type="pagebreak" role="doc-pagebreak" aria-label="페이지 2"/>

계속...
```

### Landmarks (랜드마크)

**주요 섹션 빠른 접근**:

```html
<nav epub:type="landmarks">
  <h2>가이드</h2>
  <ol>
    <li><a epub:type="cover" href="cover.xhtml">표지</a></li>
    <li><a epub:type="toc" href="toc.xhtml">목차</a></li>
    <li><a epub:type="bodymatter" href="chapter1.xhtml">본문 시작</a></li>
    <li><a epub:type="bibliography" href="references.xhtml">참고문헌</a></li>
    <li><a epub:type="index" href="index.xhtml">색인</a></li>
  </ol>
</nav>
```

### 내부 크로스 레퍼런스

**챕터 간 링크**:
```markdown
자세한 내용은 [3장 고급 기법](#chapter-3)을 참조하세요.

## 3장: 고급 기법 {#chapter-3}
```

**각주 참조**:
```markdown
이것은 중요한 개념입니다[^note1].

[^note1]: 자세한 설명은 Smith (2024) 참조.
```

**그림/표 참조**:
```markdown
[그림 3-1](#fig-3-1)에서 보듯이...

![알고리즘 흐름도](flow.png)
**그림 3-1**: 알고리즘 흐름도 {#fig-3-1}
```

### 외부 리소스 관리

```markdown
# ✅ 권장: 명시적 링크 텍스트
[EPUB 3.3 공식 명세](https://www.w3.org/TR/epub-33/)
[Pandoc 사용자 가이드](https://pandoc.org/MANUAL.html)

# ❌ 비추천: 의미 없는 링크
[여기를 클릭하세요](https://example.com)
[더 보기](https://example.com)
```

---

## 플랫폼별 최적화 가이드

동일한 EPUB 파일이라도 플랫폼마다 렌더링 방식이 다릅니다.

### Amazon Kindle (KFX)

#### Enhanced Typesetting 보장 전략

Kindle의 **Enhanced Typesetting** 엔진은 자동 하이픈 연결, 자간(Kerning), 합자(Ligatures) 등 고급 타이포그래피 기능을 제공합니다.

**CSS 강제 금지**:
```css
/* ❌ 피해야 할 스타일 */
body {
  font-family: "NanumGothic" !important;
  font-size: 14px !important;  /* 사용자 설정 무시 */
}

/* ✅ 권장 스타일 */
body {
  font-family: serif;  /* Kindle이 최적 폰트 선택 */
  font-size: 1em;      /* 사용자 설정 존중 */
}
```

**Kindle 최적화 메타데이터**:
```yaml
---
# Kindle X-Ray 기능 활성화
kindle-features:
  - word-wise
  - x-ray
  - page-flip
---
```

**긴 단어 처리**:
```css
/* 하이픈 연결 활성화 */
p {
  hyphens: auto;
  -webkit-hyphens: auto;
}
```

**테스트 방법**:
1. **Kindle Previewer** 사용 (무료)
2. KFX 형식으로 변환 확인
3. Enhanced Typesetting 활성화 여부 확인

### Apple Books

#### 팝업 각주 구현

Apple Books는 터치 인터랙티브 팝업 각주를 지원합니다.

**마크다운 문법**:
```markdown
본문 내용입니다[^1].

[^1]: 이것이 팝업으로 표시될 각주입니다.
```

**HTML 변환 시**:
```html
<p>본문 내용입니다<a href="#fn1" epub:type="noteref">1</a>.</p>

<aside id="fn1" epub:type="footnote">
  <p>이것이 팝업으로 표시될 각주입니다.</p>
</aside>
```

#### 다크 모드 색상 유지

Apple Books는 다크 모드에서 색상을 자동 변환하는데, 코드 블록은 원래 색상을 유지해야 합니다.

```html
<div class="ibooks-dark-theme-use-custom-text-color">
  <pre><code>... code here ...</code></pre>
</div>
```

```css
.ibooks-dark-theme-use-custom-text-color pre {
  background-color: #2d2d2d !important;
  color: #f0f0f0 !important;
}
```

#### Fixed Layout 페이지 삽입

표지나 특정 페이지만 고정 레이아웃으로 설정:

```yaml
---
apple-books:
  fixed-layout-pages:
    - cover.xhtml
---
```

### Kobo

#### 이미지 크기 최적화

Kobo E-Ink 기기는 화면 크기가 다양하므로 상대 단위 사용이 필수입니다.

```markdown
# ✅ 상대 단위 사용
![설명](image.jpg){width=100%}

# ❌ 절대 단위 금지
![설명](image.jpg){width=600px}
```

**CSS**:
```css
img {
  max-width: 100%;
  height: auto;
  page-break-inside: avoid;
}
```

#### RTL 언어 지원

Kobo는 아랍어, 히브리어 등 RTL(Right-to-Left) 언어를 잘 지원합니다.

```yaml
---
language: "ar"  # 아랍어
page-progression-direction: "rtl"
---
```

```css
html[dir="rtl"] {
  direction: rtl;
  text-align: right;
}
```

#### 챕터 분할 (성능 최적화)

Kobo E-Ink 기기는 큰 파일을 느리게 로드하므로 챕터 분할이 중요합니다.

```yaml
---
# H2마다 새 파일 생성 (권장)
epub-chapter-level: 2

# 단일 파일 최대 크기
max-file-size: 300KB
---
```

### Google Play Books

#### 표지 요구사항

- **최소 크기**: 1400x2100px
- **종횡비**: 2:3 (세로형)
- **파일 형식**: JPG (RGB 컬러)
- **텍스트**: 표지 이미지에 직접 포함 (YAML 메타데이터는 무시됨)
- **최대 파일 크기**: 2MB

```bash
# ImageMagick으로 표지 생성
convert -size 1400x2100 xc:white \
  -font Arial -pointsize 80 -gravity north \
  -annotate +0+200 "책 제목" \
  -font Arial -pointsize 50 -gravity south \
  -annotate +0+200 "저자명" \
  cover.jpg
```

### 크로스 플랫폼 테스트 매트릭스

| 기능 | Kindle | Apple Books | Kobo | Google Play |
|------|--------|-------------|------|-------------|
| **팝업 각주** | ❌ | ✅ | ✅ (iOS) | ❌ |
| **MathML** | ❌ | ✅ | ✅ | ✅ |
| **커스텀 폰트** | 제한적 | ✅ | ✅ | ✅ |
| **JavaScript** | ❌ | ✅ | ❌ | ✅ |
| **오디오/비디오** | ❌ | ✅ | ❌ | ✅ |
| **SVG** | 제한적 | ✅ | ✅ | ✅ |
| **다크 모드** | ✅ | ✅ | ✅ | ✅ |
| **RTL 언어** | ✅ | ✅ | ✅ | ✅ |
| **세로쓰기** | ❌ | ✅ | ✅ | ✅ |

---

## Obsidian 특화 변환 가이드

Obsidian 마크다운 문법을 EPUB으로 변환할 때의 특화 가이드입니다.

### Callout 변환

**Obsidian Callout → EPUB**:

```markdown
> [!note] 참고
> 중요한 내용입니다.

> [!warning] 경고
> 주의가 필요합니다.

> [!tip] 팁
> 유용한 팁입니다.

> [!danger] 위험
> 매우 중요한 경고입니다.

> [!info] 정보
> 추가 정보입니다.
```

**HTML 변환 결과**:
```html
<aside class="callout callout-note">
  <h4>📝 참고</h4>
  <p>중요한 내용입니다.</p>
</aside>
```

**권장 CSS**:
```css
.callout {
  padding: 1em;
  margin: 1em 0;
  border-left: 4px solid #666;
  background-color: #f5f5f5;
}

.callout-note {
  border-left-color: #3498db;
}

.callout-warning {
  border-left-color: #f39c12;
}

.callout-danger {
  border-left-color: #e74c3c;
}
```

### 위키 링크 처리

```markdown
# Obsidian 문법
[[다른 문서]]
[[다른 문서|표시 텍스트]]
[[다른 문서#섹션]]
[[#현재문서섹션]]

# EPUB 변환 후
다른 문서
표시 텍스트
다른 문서 > 섹션
현재문서섹션
```

**크로스 레퍼런스 유지 전략**:

```markdown
# ✅ 옵션 1: 챕터 ID 사용 (권장)
[[#chapter-3|3장 참조]]
→ [3장 참조](#chapter-3)

# ✅ 옵션 2: 명시적 링크
자세한 내용은 [3장: 고급 기법](#chapter-3)을 참조하세요.

## 3장: 고급 기법 {#chapter-3}
```

### Dataview 쿼리 제거

**Dataview는 EPUB에서 작동하지 않으므로 제거 또는 대체 필요**:

```markdown
# ❌ 제거해야 함
```dataview
TABLE file.name, file.mtime
FROM "folder"
SORT file.mtime DESC
```

# ✅ 정적 테이블로 대체
| 파일명 | 수정일 |
|--------|--------|
| 문서1.md | 2025-01-01 |
| 문서2.md | 2025-01-02 |
```

### Embed 처리

```markdown
# Obsidian 임베드
![[other-note]]

# EPUB 변환 옵션
1. 섹션 제목만: "다른 문서 참조"
2. 전체 내용 포함: (자동 통합 - Pandoc 설정)
3. 외부 링크: [다른 문서 보기](other-note.md)
```

### 태그 변환

```markdown
# Obsidian 태그
#AI #머신러닝 #Python

# EPUB 메타데이터로 변환
keywords: "AI, 머신러닝, Python"
subjects:
  - "AI"
  - "머신러닝"
  - "Python"
```

### Mermaid 다이어그램

Mermaid 다이어그램은 이미지로 변환 필수:

```markdown
# ❌ Mermaid 코드는 EPUB에서 렌더링 안됨
```mermaid
graph LR
A[시작] --> B[처리]
B --> C[종료]
```

# ✅ 사전에 이미지로 내보내기
![프로세스 흐름도: 시작 → 처리 → 종료](mermaid-diagram.png)
```

**Mermaid → PNG 변환 방법**:

```bash
# Mermaid CLI 사용
mmdc -i diagram.mmd -o diagram.png -w 1200 -H 800

# Obsidian에서: 다이어그램 우클릭 → "Export as PNG"
```

### Obsidian 하이라이트

```markdown
==하이라이트 텍스트==

# EPUB 변환
**하이라이트 텍스트** (굵은 글씨로 변환)
```

---

## Pandoc 고급 활용

markdown-to-document 스킬은 내부적으로 Pandoc을 활용합니다.

### Pandoc 변환 옵션

#### 기본 EPUB 3.3 변환

```bash
pandoc input.md -o output.epub \
  --to epub3 \
  --epub-metadata=metadata.xml \
  --epub-cover-image=cover.png \
  --css=styles.css \
  --toc --toc-depth=3 \
  --epub-chapter-level=2
```

#### 고급 옵션

**목차 제어**:
```yaml
---
toc: true
toc-title: "목차"
toc-depth: 3  # H1~H3까지 목차 포함
---
```

**챕터 분할**:
- `--epub-chapter-level=1`: H1마다 새 파일 (Kobo 최적화)
- `--epub-chapter-level=2`: H2마다 새 파일 (기본값)
- `--epub-chapter-level=3`: H3마다 새 파일 (세분화)

**Subtitle 설정**:
```yaml
---
title: "메인 제목"
subtitle: "부제목"
# Pandoc이 자동으로 content.opf에 추가
---
```

### 커스텀 CSS 적용

**YAML에서 CSS 파일 지정**:
```yaml
---
css:
  - custom-styles.css
  - code-highlighting.css
  - typography.css
---
```

**명령줄에서 CSS 지정**:
```bash
pandoc input.md -o output.epub \
  --css=styles.css \
  --css=custom.css
```

**인라인 CSS** (권장하지 않음):
```html
<div style="page-break-after: always;"></div>
```

### 수식 렌더링 옵션

```bash
# MathML (EPUB 3.3 표준, 권장)
pandoc input.md -o output.epub --mathml

# 이미지로 변환 (호환성 우선)
pandoc input.md -o output.epub --webtex

# KaTeX (Apple Books 최적화)
pandoc input.md -o output.epub --katex
```

### Pandoc Filter 사용

**Python Filter 예시**:
```python
#!/usr/bin/env python3
# custom-filter.py

from pandocfilters import toJSONFilter, Str

def caps(key, value, format, meta):
    if key == 'Str':
        return Str(value.upper())

if __name__ == "__main__":
    toJSONFilter(caps)
```

**사용 방법**:
```bash
pandoc input.md -o output.epub --filter custom-filter.py
```

### Pandoc Template 커스터마이징

**템플릿 추출**:
```bash
pandoc -D epub3 > my-template.epub
```

**템플릿 수정 후 사용**:
```bash
pandoc input.md -o output.epub --template=my-template.epub
```

---

## 파일 최적화 & 성능

EPUB 파일 크기와 로딩 속도를 최적화합니다.

### 이미지 최적화

#### ImageMagick으로 최적화

```bash
# JPG 최적화 (80% 품질)
convert input.jpg -quality 80 -strip output.jpg

# PNG 최적화
pngquant --quality 65-80 input.png -o output.png

# 이미지 리사이즈 (최대 800px 너비)
convert input.jpg -resize 800x> output.jpg

# 일괄 처리 (현재 디렉토리의 모든 JPG)
find . -name "*.jpg" -exec convert {} -quality 80 -strip {} \;

# 메타데이터 제거 (파일 크기 감소)
convert input.jpg -strip output.jpg
```

#### Python Pillow로 최적화

```python
from PIL import Image
import os

def optimize_image(input_path, output_path, max_width=800, quality=80):
    """이미지 최적화"""
    img = Image.open(input_path)

    # 리사이즈 (너비가 max_width 초과 시)
    if img.width > max_width:
        ratio = max_width / img.width
        new_height = int(img.height * ratio)
        img = img.resize((max_width, new_height), Image.LANCZOS)

    # 저장
    img.save(output_path, optimize=True, quality=quality)

    # 파일 크기 비교
    original_size = os.path.getsize(input_path)
    optimized_size = os.path.getsize(output_path)
    reduction = (1 - optimized_size / original_size) * 100

    print(f"{input_path}: {original_size/1024:.1f}KB → {optimized_size/1024:.1f}KB ({reduction:.1f}% 감소)")

# 사용 예시
optimize_image('input.jpg', 'output.jpg')
```

### 챕터 분할 전략

**파일 크기 기준**:
- 단일 XHTML 파일: 최대 300KB (Kobo 권장)
- 총 EPUB 크기: 50MB 이하 (Apple Books/Kindle 제한)

**자동 분할 설정**:
```yaml
---
# H2마다 새 파일 생성 (권장)
epub-chapter-level: 2

# 또는 더 세분화
epub-chapter-level: 3
---
```

**수동 분할 마커**:
```markdown
# 1장: 소개

내용...

---  # 파일 구분

# 2장: 본론

내용...
```

### CSS 최적화

**중복 제거**:
```css
/* ❌ 비효율적 */
h1 { font-size: 2em; color: #333; font-weight: bold; }
h2 { font-size: 1.5em; color: #333; font-weight: bold; }
h3 { font-size: 1.2em; color: #333; font-weight: bold; }

/* ✅ 효율적 */
h1, h2, h3 {
  color: #333;
  font-weight: bold;
}
h1 { font-size: 2em; }
h2 { font-size: 1.5em; }
h3 { font-size: 1.2em; }
```

**미사용 스타일 제거** (PurgeCSS):
```bash
# PurgeCSS 설치
npm install -g purgecss

# 사용하지 않는 CSS 제거
purgecss --css styles.css --content *.xhtml --output clean.css
```

**CSS 압축** (cssnano):
```bash
# cssnano 설치
npm install -g cssnano-cli

# CSS 압축
cssnano styles.css clean.min.css
```

### 폰트 임베딩 최적화

**서브셋 생성** (pyftsubset):

```bash
# pyftsubset 설치 (fonttools)
pip install fonttools brotli

# 한글 상용 2,350자만 포함
pyftsubset NanumGothic.ttf \
  --output-file=NanumGothic-subset.woff2 \
  --flavor=woff2 \
  --unicodes=U+AC00-D7A3

# 텍스트 파일 기반 서브셋
pyftsubset NanumGothic.ttf \
  --output-file=NanumGothic-subset.woff2 \
  --flavor=woff2 \
  --text-file=book-text.txt
```

**권장 사항**:
- **WOFF2 형식** 사용 (최고 압축률, 60-80% 감소)
- **한글**: KS X 1001 상용 한글 2,350자만 포함
- **영문**: Latin Extended 제외
- **파일 크기**: 서브셋 후 500KB 이하 목표

### EPUB 압축 최적화

```bash
# 최대 압축 (배포용)
zip -X -r -9 book.epub mimetype META-INF/ OEBPS/

# 빠른 압축 (테스트용)
zip -X -r -1 book.epub mimetype META-INF/ OEBPS/

# mimetype은 압축하지 않음 (EPUB 표준)
zip -X -0 book.epub mimetype
zip -X -r -9 book.epub META-INF/ OEBPS/
```

**주의**: `mimetype` 파일은 반드시:
1. 압축되지 않아야 함 (`-0` 옵션)
2. 아카이브의 첫 번째 파일이어야 함

---

## 종합 검증 워크플로우

배포 전 필수 검증 프로세스입니다.

### 1단계: EPUBCheck 검증 (필수)

**설치**:
```bash
# macOS (Homebrew)
brew install epubcheck

# 모든 플랫폼 (Java 필요)
# https://github.com/w3c/epubcheck/releases 에서 다운로드
java -jar epubcheck.jar --version
```

**실행**:
```bash
# 기본 검증
epubcheck book.epub

# 상세 모드
epubcheck -v book.epub

# JSON 보고서 생성
epubcheck -j book.epub -o report.json

# 특정 EPUB 버전 검증
epubcheck -v 3.0 book.epub
```

**오류 해석**:

| 오류 코드 | 의미 | 해결 방법 |
|----------|------|----------|
| `RSC-005` | 파일 참조 오류 | manifest에 모든 파일 등록 확인 |
| `RSC-007` | 파일 없음 | 참조된 파일 존재 확인 |
| `RSC-016` | 치명적 리소스 오류 | 파일 경로 및 확장자 확인 |
| `OPF-012` | 중복 ID | 고유한 ID 사용 |
| `OPF-027` | metadata 오류 | 필수 메타데이터 확인 |
| `HTM-014` | 잘못된 HTML | HTML5 구문 수정 |
| `CSS-008` | 잘못된 CSS | CSS3 표준 준수 |
| `MED-001` | 미디어 오버레이 오류 | 미디어 파일 경로 확인 |
| `NAV-001` | 내비게이션 문서 오류 | toc.xhtml 구조 확인 |

**일반적인 오류와 해결책**:

```
ERROR(RSC-005): book.epub/OEBPS/chapter1.xhtml(15,23):
referenced resource "images/diagram.png" could not be found

해결: images/diagram.png 파일 추가 또는 참조 경로 수정
```

```
ERROR(OPF-012): book.epub/OEBPS/content.opf:
duplicate id "ch1"

해결: content.opf에서 중복된 id 제거 또는 변경
```

### 2단계: ACE 접근성 검증

**ACE (Accessibility Checker for EPUB)** by DAISY Consortium

**설치**:
```bash
# Node.js 필요
npm install -g @daisy/ace
```

**실행**:
```bash
# 기본 검증
ace book.epub

# 보고서 디렉토리 지정
ace -o ace-report book.epub

# Force 모드 (이전 보고서 덮어쓰기)
ace -f -o ace-report book.epub
```

**주요 체크 항목**:
- [ ] 모든 이미지에 alt 속성 있음
- [ ] 제목 계층 구조 올바름 (H1→H2→H3)
- [ ] 언어 선언 존재
- [ ] 색상 대비 4.5:1 이상
- [ ] 표에 헤더 행 있음
- [ ] 링크 텍스트가 의미 있음
- [ ] 폼 요소에 레이블 있음
- [ ] 키보드 접근 가능

**ACE 보고서 해석**:

```json
{
  "earl:outcome": "fail",
  "violations": [
    {
      "impact": "critical",
      "description": "Images must have alternate text",
      "count": 3,
      "locations": [
        "chapter1.xhtml:45",
        "chapter2.xhtml:23",
        "chapter3.xhtml:67"
      ]
    }
  ]
}
```

### 3단계: 실기기 테스트 매트릭스

| 플랫폼 | 기기 | 필수 확인 사항 |
|--------|------|---------------|
| **Kindle** | Paperwhite, Oasis | 폰트 크기 변경, 하이라이트, 사전, 페이지 넘김 속도 |
| **Apple Books** | iPad, iPhone | 팝업 각주, 다크 모드, 세로/가로 전환, 검색 |
| **Kobo** | Libra 2, Clara | 이미지 크기, 페이지 넘김, 목차 탐색, 폰트 변경 |
| **Google Play** | Android 폰/태블릿 | 검색, 책갈피, 공유, 오프라인 읽기 |

**테스트 체크리스트**:
- [ ] 모든 이미지가 올바르게 표시됨
- [ ] 이미지가 페이지를 넘어가지 않음
- [ ] 코드 블록이 가로 스크롤 가능
- [ ] 표가 올바르게 렌더링됨
- [ ] 팝업 각주 작동 (Apple Books, Kobo iOS)
- [ ] 목차 탐색 정상 작동
- [ ] 검색 기능 정상 작동
- [ ] 폰트 크기 변경 시 레이아웃 유지
- [ ] 다크 모드에서 가독성 확보

### 4단계: 플랫폼 업로드 전 체크리스트

#### Amazon KDP (Kindle Direct Publishing)

- [ ] EPUBCheck 통과 (오류 0개)
- [ ] Enhanced Typesetting 호환 (CSS 강제 금지)
- [ ] ISBN 또는 ASIN 준비
- [ ] Look Inside 콘텐츠 10% 확인
- [ ] DRM 설정 결정
- [ ] 카테고리 선택 (최대 10개)
- [ ] 키워드 설정 (최대 7개)
- [ ] 표지 이미지 2560x1600px 이상
- [ ] 가격 책정 (70% 로열티는 $2.99-$9.99)

#### Apple Books (iTunes Producer)

- [ ] WCAG 2.1 AA 준수
- [ ] ACE 검증 통과
- [ ] 팝업 각주 테스트 완료
- [ ] iBooks Author 충돌 확인
- [ ] 표지 이미지 1400x2100px 이상
- [ ] ISBN 필수
- [ ] 메타데이터 완전성 확인
- [ ] 샘플 콘텐츠 10% 확인

#### Kobo Writing Life

- [ ] 표지 이미지 1400x2100px 이상
- [ ] 파일 크기 50MB 이하
- [ ] 챕터 분할 확인 (H2 레벨)
- [ ] 가격 책정 준비
- [ ] 카테고리 선택
- [ ] ISBN (선택사항)
- [ ] Kobo 리더로 테스트 완료

### 5단계: 자동화된 QA 스크립트

**Python 검증 스크립트 예시**:

```python
#!/usr/bin/env python3
import zipfile
from lxml import etree
import sys

def validate_epub(epub_path):
    """EPUB 기본 구조 검증"""
    checks = {
        'mimetype': False,
        'container_xml': False,
        'opf_exists': False,
        'toc_exists': False,
        'images_ok': True
    }

    try:
        with zipfile.ZipFile(epub_path) as zf:
            # 1. mimetype 확인
            if 'mimetype' in zf.namelist():
                mimetype = zf.read('mimetype').decode('utf-8').strip()
                checks['mimetype'] = (mimetype == 'application/epub+zip')

            # 2. container.xml 확인
            if 'META-INF/container.xml' in zf.namelist():
                checks['container_xml'] = True

                # OPF 경로 추출
                container = etree.fromstring(zf.read('META-INF/container.xml'))
                opf_path = container.find('.//{*}rootfile').get('full-path')

                # 3. OPF 존재 확인
                if opf_path in zf.namelist():
                    checks['opf_exists'] = True

                    # manifest에서 이미지 참조 확인
                    opf = etree.fromstring(zf.read(opf_path))
                    for item in opf.findall('.//{*}item'):
                        href = item.get('href')
                        media_type = item.get('media-type', '')

                        if media_type.startswith('image/'):
                            # 이미지 파일 존재 확인
                            img_path = opf_path.rsplit('/', 1)[0] + '/' + href
                            if img_path not in zf.namelist():
                                print(f"❌ 이미지 없음: {href}")
                                checks['images_ok'] = False

            # 4. TOC 확인 (nav.xhtml 또는 toc.ncx)
            for filename in zf.namelist():
                if 'nav.xhtml' in filename or 'toc.ncx' in filename:
                    checks['toc_exists'] = True
                    break

        # 결과 출력
        print("\n📋 EPUB 검증 결과\n" + "="*50)
        for check, passed in checks.items():
            status = "✅" if passed else "❌"
            print(f"{status} {check}")

        # 전체 통과 여부
        all_passed = all(checks.values())
        print("="*50)
        print(f"\n{'✅ 모든 검사 통과!' if all_passed else '❌ 일부 검사 실패'}\n")

        return all_passed

    except Exception as e:
        print(f"❌ 오류: {e}")
        return False

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("사용법: python validate_epub.py book.epub")
        sys.exit(1)

    epub_path = sys.argv[1]
    result = validate_epub(epub_path)
    sys.exit(0 if result else 1)
```

**사용 방법**:
```bash
python validate_epub.py book.epub
```

### 6단계: 배포 전 최종 점검

- [ ] **법적 검토**: 저작권, 인용, 라이선스 확인
- [ ] **메타데이터 완전성**: 모든 필드 채움 (title, author, identifier, language 등)
- [ ] **가격 정보**: 시장 조사 완료
- [ ] **마케팅 자료**: 설명문, 키워드, 카테고리 준비
- [ ] **백업**: 원본 마크다운 및 EPUB 파일 안전하게 보관
- [ ] **버전 관리**: EPUB 파일명에 버전 및 날짜 포함 (예: `book_v1.0_2025-12-29.epub`)
- [ ] **샘플 다운로드**: 업로드 전 최종 파일 직접 테스트

---

## 국제화 (i18n) & 다국어 지원

### RTL (Right-to-Left) 언어

**아랍어/히브리어 설정**:

```yaml
---
language: "ar"  # 아랍어
page-progression-direction: "rtl"
---
```

**CSS**:
```css
html[dir="rtl"] {
  direction: rtl;
  text-align: right;
}

html[dir="rtl"] .chapter-number {
  float: left;  /* RTL에서는 왼쪽에 배치 */
}

html[dir="rtl"] blockquote {
  border-right: 4px solid #ccc;
  border-left: none;
  padding-right: 1em;
  padding-left: 0;
}
```

### 세로쓰기 (일본어/중국어)

```css
.vertical-text {
  writing-mode: vertical-rl;
  -webkit-writing-mode: vertical-rl;
  -ms-writing-mode: tb-rl;
}

/* 일본어 책 전체를 세로쓰기로 */
html[lang="ja"] body {
  writing-mode: vertical-rl;
}
```

### 폰트 임베딩

**다국어 폰트 서브셋**:

```yaml
---
fonts:
  - family: "Noto Sans"
    variants:
      - normal
      - bold
    subsets:
      - korean
      - latin
---
```

**CSS**:
```css
@font-face {
  font-family: 'Noto Sans KR';
  src: url('fonts/NotoSansKR-subset.woff2') format('woff2');
  unicode-range: U+AC00-D7A3;  /* 한글 유니코드 범위 */
}

@font-face {
  font-family: 'Noto Sans JP';
  src: url('fonts/NotoSansJP-subset.woff2') format('woff2');
  unicode-range: U+3040-309F, U+30A0-30FF, U+4E00-9FAF;  /* 히라가나, 가타카나, 한자 */
}

body {
  font-family: 'Noto Sans KR', 'Noto Sans JP', sans-serif;
}
```

**유니코드 범위**:
- **한글**: `U+AC00-D7A3` (완성형 한글 11,172자)
- **영문**: `U+0041-005A, U+0061-007A` (A-Z, a-z)
- **일본어 히라가나**: `U+3040-309F`
- **일본어 가타카나**: `U+30A0-30FF`
- **CJK 한자**: `U+4E00-9FAF`
- **아랍어**: `U+0600-06FF`
- **히브리어**: `U+0590-05FF`

### 다국어 혼용 문서

```markdown
<p>
한국어 텍스트 <span lang="en">English text</span> <span lang="ja">日本語</span>
</p>
```

**CSS 언어별 스타일**:
```css
:lang(ko) {
  font-family: "Noto Sans KR", sans-serif;
  word-break: keep-all;
}

:lang(en) {
  font-family: "Georgia", serif;
  hyphens: auto;
}

:lang(ja) {
  font-family: "Noto Sans JP", sans-serif;
  line-break: strict;
}

:lang(zh) {
  font-family: "Noto Sans SC", sans-serif;
}

:lang(ar) {
  font-family: "Noto Naskh Arabic", serif;
  direction: rtl;
}
```

### 숫자 표기법

```css
/* 로케일별 숫자 서식 */
.price {
  font-feature-settings: "tnum";  /* 표 숫자 (같은 너비) */
}

.ordinal::after {
  content: "번째";  /* 한국어 */
  /* content: "th"; */  /* 영어 */
}
```

### 날짜/시간 형식

```markdown
**한국**: 2025년 12월 29일
**미국**: December 29, 2025
**영국**: 29 December 2025
**일본**: 2025年12月29日
**ISO 8601**: 2025-12-29
```

---

## 문제 해결

### 이미지가 EPUB에서 표시되지 않음

**원인**: 절대 경로 이미지가 임베딩되지 않음

**해결책**:
1. 상대 경로 사용:
   ```markdown
   ![설명](images/photo.jpg)  # ✅
   ![설명](/Users/username/photo.jpg)  # ❌
   ```

2. markdown-to-document 스킬 v1.0+는 자동 해결:
   - 절대 경로 이미지 자동 감지
   - EPUB에 이미지 파일 복사
   - 상대 경로로 자동 변환
   - manifest 자동 업데이트

### 이미지가 PDF에서 잘림

**원인**: 이미지가 페이지 높이를 초과

**해결책**:
1. `image_layout="wide"` 옵션 사용
2. 원본 이미지 크기 조정:
   ```bash
   convert input.jpg -resize 800x> output.jpg
   ```
3. CSS로 최대 높이 제한:
   ```css
   img {
     max-width: 100%;
     max-height: 22cm;  /* A4 높이 - 여백 */
     height: auto;
   }
   ```

### 한글 폰트 깨짐

**원인**: 시스템 한글 폰트 미설치

**해결책**:
- **macOS**: Apple SD Gothic Neo 기본 포함
- **Linux**: `sudo apt-get install fonts-nanum`
- **Windows**: Malgun Gothic 기본 포함

**폰트 임베딩**:
```bash
# Noto Sans KR 서브셋 생성
pyftsubset NotoSansKR-Regular.otf \
  --output-file=NotoSansKR-subset.woff2 \
  --flavor=woff2 \
  --unicodes=U+AC00-D7A3
```

### 코드 블록이 가로로 넘침

**원인**: 긴 코드 라인이 화면을 벗어남

**해결책**:
1. CSS 적용:
   ```css
   pre {
     overflow-x: auto;
     white-space: pre;
   }
   ```

2. 코드를 80자 이내로 줄바꿈:
   ```python
   # ✅ 줄바꿈
   result = function(
       param1,
       param2
   )

   # ❌ 한 줄
   result = function(param1, param2, param3, param4)
   ```

### 표가 모바일에서 깨짐

**원인**: 너무 많은 열 또는 긴 셀 내용

**해결책**:
1. 열 수를 5개 이하로 제한
2. 셀 내용을 20자 이내로 축약
3. 복잡한 표는 여러 개로 분리
4. CSS로 폰트 크기 조정:
   ```css
   table {
     font-size: 0.9em;
   }
   ```

### EPUBCheck 오류: `RSC-005`

**오류 메시지**:
```
ERROR(RSC-005): referenced resource "images/diagram.png" could not be found
```

**해결책**:
1. 파일 존재 확인
2. 파일 경로 대소문자 확인 (Linux는 대소문자 구분)
3. manifest에 등록 확인

### ACE 경고: "Images must have alternate text"

**해결책**:
모든 이미지에 alt 텍스트 추가:
```markdown
![파이썬 데이터 구조 다이어그램](data-structures.png)
```

### Kindle에서 폰트 크기 변경 안됨

**원인**: CSS에서 `!important` 사용

**해결책**:
```css
/* ❌ 피해야 할 스타일 */
body {
  font-size: 14px !important;
}

/* ✅ 권장 스타일 */
body {
  font-size: 1em;
}
```

---

## 빠른 참조

### EPUB 3.3 vs EPUB 2 비교

| 기능 | EPUB 2 | EPUB 3.3 | 설명 |
|------|--------|----------|------|
| **HTML** | XHTML 1.1 | HTML5 | 더 풍부한 시맨틱 요소 |
| **CSS** | CSS 2.1 | CSS3 | 고급 레이아웃, 애니메이션 |
| **오디오/비디오** | ❌ | ✅ | MP3, MP4 지원 |
| **MathML** | ❌ | ✅ | 수학 공식 표현 |
| **SVG** | 제한적 | ✅ | 벡터 그래픽 |
| **JavaScript** | ❌ | ✅ | 인터랙티브 콘텐츠 |
| **접근성** | 제한적 | ✅ | ARIA, WCAG 2.1 지원 |
| **목차** | NCX | nav.xhtml | HTML5 기반 |
| **메타데이터** | Dublin Core | DC + Schema.org | 더 풍부한 메타데이터 |
| **미디어 오버레이** | ❌ | ✅ | 오디오북 동기화 |

### 파일 형식 호환성 매트릭스

| 형식 | Kindle | Apple Books | Kobo | Google Play | 용도 |
|------|--------|-------------|------|-------------|------|
| **JPG** | ✅ | ✅ | ✅ | ✅ | 사진 |
| **PNG** | ✅ | ✅ | ✅ | ✅ | 다이어그램 |
| **SVG** | 제한적 | ✅ | ✅ | ✅ | 벡터 그래픽 |
| **WebP** | ❌ | ✅ | ❌ | ✅ | 모던 이미지 |
| **MP3** | ❌ | ✅ | ❌ | ✅ | 오디오 |
| **MP4 (video)** | ❌ | ✅ | ❌ | ✅ | 비디오 |
| **MathML** | ❌ | ✅ | ✅ | ✅ | 수학 공식 |
| **WOFF2** | ❌ | ✅ | ✅ | ✅ | 폰트 |

### 접근성 메타데이터 필드 레퍼런스

| 필드 | 설명 | 예시 값 |
|------|------|---------|
| `conformsTo` | 준수 표준 | `WCAG 2.1 AA`, `EPUB Accessibility 1.1` |
| `accessMode` | 접근 방식 | `textual`, `visual`, `auditory`, `tactile` |
| `accessModeSufficient` | 충분한 접근 방식 | `textual`, `textual,visual` |
| `accessibilityFeature` | 제공 기능 | `alternativeText`, `readingOrder`, `tableOfContents` |
| `accessibilityHazard` | 위험 요소 | `none`, `flashing`, `motionSimulation`, `sound` |
| `accessibilitySummary` | 요약 설명 | "모든 이미지에 대체 텍스트 제공" |

### 플랫폼별 CSS 속성 지원

| CSS 속성 | Kindle | Apple Books | Kobo | Google Play |
|----------|--------|-------------|------|-------------|
| `@font-face` | 제한적 | ✅ | ✅ | ✅ |
| `@media` | 제한적 | ✅ | ✅ | ✅ |
| `flexbox` | ❌ | ✅ | 제한적 | ✅ |
| `grid` | ❌ | ✅ | ❌ | ✅ |
| `hyphens` | ✅ | ✅ | ✅ | ✅ |
| `page-break-*` | ✅ | ✅ | ✅ | ✅ |
| `orphans/widows` | ✅ | ✅ | ✅ | ✅ |
| `writing-mode` | ❌ | ✅ | ✅ | ✅ |

### 주요 도구 명령어 치트시트

#### EPUBCheck
```bash
# 기본 검증
epubcheck book.epub

# 상세 모드
epubcheck -v book.epub

# JSON 보고서
epubcheck -j book.epub -o report.json
```

#### ACE
```bash
# 접근성 검증
ace book.epub

# 보고서 저장
ace -o ace-report book.epub
```

#### ImageMagick
```bash
# JPG 최적화
convert input.jpg -quality 80 -strip output.jpg

# 리사이즈
convert input.jpg -resize 800x> output.jpg

# 일괄 처리
find . -name "*.jpg" -exec convert {} -quality 80 {} \;
```

#### Pandoc
```bash
# EPUB 생성
pandoc input.md -o output.epub --to epub3 --toc

# PDF 생성
pandoc input.md -o output.pdf --pdf-engine=xelatex

# 메타데이터 포함
pandoc input.md -o output.epub --epub-metadata=meta.xml
```

---

## 수평선

챕터나 섹션을 구분할 때 사용:

```markdown
---
```

또는

```markdown
***
```

---

## 피해야 할 요소

### 지원되지 않는 요소

| 요소 | 설명 | 대안 |
|------|------|------|
| `<audio>` | 오디오 파일 (Kindle 미지원) | 링크로 대체 또는 Apple Books 전용 |
| `<video>` | 비디오 파일 (Kindle 미지원) | 스크린샷 + 링크 |
| `<iframe>` | 임베드 콘텐츠 | 스크린샷 + 외부 링크 |
| 복잡한 HTML | `<div>` 남용 | 시맨틱 HTML5 태그 사용 |
| JavaScript | Kindle/Kobo E-Ink 미지원 | 플랫폼 확인 후 사용 |

### ASCII 다이어그램

ASCII 아트나 다이어그램은 자동 감지되어 경고가 표시됩니다:

```
피해야 할 예:
+-------+     +-------+
| Box 1 | --> | Box 2 |
+-------+     +-------+

권장:
이미지로 변환하여 삽입
```

---

## 문서 템플릿

### 기술 문서 템플릿

```markdown
---
title: "기술 문서 제목"
subtitle: "v1.0"
author: "작성자"
language: "ko"
---

# 기술 문서 제목

## 개요

이 문서의 목적과 범위를 설명합니다.

## 사전 요구사항

- 요구사항 1
- 요구사항 2

## 설치

### 1단계: 환경 설정

설치 방법을 설명합니다.

```bash
npm install package-name
```

### 2단계: 설정

설정 방법을 설명합니다.

## 사용법

### 기본 사용

기본 사용법을 설명합니다.

### 고급 기능

고급 기능을 설명합니다.

## 문제 해결

자주 발생하는 문제와 해결 방법입니다.

## 참고 자료

- [공식 문서](https://example.com)
```

### 보고서 템플릿

```markdown
---
title: "보고서 제목"
subtitle: "2025년 1월"
author: "홍길동"
language: "ko"
---

# 보고서 제목

## 요약

핵심 내용을 3-5문장으로 요약합니다.

## 배경

보고서 작성 배경을 설명합니다.

## 현황 분석

### 데이터 분석

![분석 차트](chart.png)

| 항목 | 수치 | 변화 |
|------|------|------|
| A    | 100  | +10% |
| B    | 200  | -5%  |

### 주요 발견

1. 첫 번째 발견
2. 두 번째 발견
3. 세 번째 발견

## 제안

### 단기 제안

즉시 실행 가능한 제안입니다.

### 장기 제안

장기적으로 검토할 제안입니다.

## 결론

결론 및 다음 단계를 설명합니다.

## 부록

추가 자료나 상세 데이터입니다.
```

---

## 체크리스트

### 변환 전 확인사항

**필수 항목**:
- [ ] YAML 프론트매터 작성 (title, author, language)
- [ ] H1 제목이 하나만 있는지 확인
- [ ] 제목 계층 구조 올바름 (H1→H2→H3, 건너뛰지 않음)
- [ ] 모든 이미지에 의미 있는 alt 텍스트 제공 (125자 이내)
- [ ] 이미지 파일이 존재하는지 확인
- [ ] 이미지 경로가 상대 경로인지 확인
- [ ] 표에 헤더 행 있음
- [ ] 표 셀 내용이 너무 길지 않은지 확인 (20자 이내)
- [ ] 표 열 수가 5개 이내인지 확인
- [ ] 코드 블록에 언어 태그 명시
- [ ] 코드가 80자 이내인지 확인
- [ ] 지원되지 않는 요소 제거 (audio, video, iframe 등)
- [ ] ASCII 다이어그램을 이미지로 변환
- [ ] 링크 텍스트가 의미 있는지 확인 ("여기 클릭" 금지)

**접근성 항목**:
- [ ] 접근성 메타데이터 작성 (EAA 2025 대응)
- [ ] 수학 공식에 대체 텍스트 제공
- [ ] 색상만으로 정보 전달하지 않음
- [ ] 색상 대비 4.5:1 이상 확인

### 변환 후 확인사항

**기본 검증**:
- [ ] EPUBCheck 통과 (오류 0개)
- [ ] ACE 접근성 검증 통과
- [ ] 표지가 올바르게 생성되었는지 확인
- [ ] 모든 이미지가 표시되는지 확인
- [ ] 이미지가 페이지를 넘어가지 않는지 확인
- [ ] 표가 올바르게 렌더링되는지 확인
- [ ] 코드 블록이 잘리지 않는지 확인
- [ ] 코드 블록 가로 스크롤 작동 확인
- [ ] 목차 구조가 올바른지 확인

**플랫폼별 테스트**:
- [ ] Kindle Previewer로 테스트
- [ ] Apple Books (iPad/iPhone)로 테스트
- [ ] Kobo 리더로 테스트
- [ ] Google Play Books로 테스트
- [ ] 다크 모드에서 가독성 확인
- [ ] 폰트 크기 변경 테스트
- [ ] 팝업 각주 작동 확인 (Apple Books, Kobo)

**최종 점검**:
- [ ] 파일 크기 50MB 이하 확인
- [ ] 메타데이터 완전성 확인
- [ ] 샘플 다운로드하여 직접 읽어보기
- [ ] 백업 파일 생성

---

## 참고

### 공식 문서
- **EPUB 3.3 명세**: https://www.w3.org/TR/epub-33/
- **WCAG 2.1 가이드라인**: https://www.w3.org/WAI/WCAG21/quickref/
- **Pandoc 사용자 가이드**: https://pandoc.org/MANUAL.html

### 검증 도구
- **EPUBCheck**: https://github.com/w3c/epubcheck
- **ACE by DAISY**: https://daisy.github.io/ace/
- **Kindle Previewer**: https://kdp.amazon.com/en_US/help/topic/G202131170

### 유용한 리소스
- **WebAIM Contrast Checker**: https://webaim.org/resources/contrastchecker/
- **Can I Use (CSS 지원)**: https://caniuse.com/
- **ImageMagick 문서**: https://imagemagick.org/

### 스킬 위치
- **markdown-to-document**: `~/.claude/skills/markdown-to-document/`
- **관련 문서**: `UserGuide.md`, `Project.md`, `skill.md`

### 버전 정보
- **버전**: 2.0.0
- **최종 수정**: 2025-12-29
- **작성자**: Claude Code
- **라이선스**: Claude Code 프로젝트와 동일

---

**Good Writing!**

이 가이드를 따르면 최고 품질의 EPUB 3.3 전자책을 제작할 수 있습니다. 접근성, 플랫폼 호환성, 사용자 경험을 모두 고려한 전문가급 출판물을 만들어보세요! 📚✨
