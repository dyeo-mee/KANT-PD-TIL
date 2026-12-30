# 디자인 토큰과 Local Variables
> 디자인 토큰이 왜 Atomic, Semantic으로 나뉘는지 설명 가능하다.  
Local Variables로 Color, Typography, Spacing 토큰을 만든다.  
토큰만으로 라이트/다크 모드 전환하기.


## 1. 디자인 토큰
- 토큰: 디자인 값에 붙인 이름. 값을 직접 쓰지않고 이름을 지정하면 한번에 변경할 수 있음.

- Atomic: 원시 값(아토믹 → 원자 단위) ex.”#0057FF” (# = HEX)
- Semantic: 의미가 담긴 값(사용이 지정된 값)

- Atomic 과 Semantic을 구분하는 이유  
: 디자인의 원시 값과 사용 목적(의미)을 분리해 유지보수와 확장성을 높이기 위함.

    | 구분 | 설명 | 예시 |
    |---|---|---|
    | Atomic | 원시 디자인 값 | Blue 500 |
    | Semantic | 사용 목적과 역할 | text/Primary |

- 토큰의 종류

    | 토큰 | 관리하는 값 | 예시 |
    |---|---|---|
    | Color | 색상 | Brand, Surface, Text |
    | Typography | 글자 스타일 | Font size, Weight |
    | Spacing | 요소 간 간격 | 4, 8, 16 |
    | Radius | 모서리 둥글기 | 4, 8, 12 |
    | Shadow | 그림자 | Elevation 1, 2 |
    | Border | 테두리 | Width, Color |
    | Opacity | 투명도 | 50%, 80% |

## 2. Local Variables
- 피그마 파일 안에서 사용하는 변수 목록을 관리.
    - 아토믹 - 원시 컬러 값을 사용
    - 시맨틱 - 아토믹 컬러를 사용
    - 스페이싱 - 8배수 체계로 일관성 유지하기.
    - 타이포그래피 - Font-family(폰트 종류), Size(폰트 사이즈), Weight(폰트 굵기), Line-height(행간), Letter-spacing(자간)으로 구성되며, 자주 사용하는 조합을 Text Style로 만들어 활용한다.

- 아토믹 컬러 단위(50? 100?) - 어떤 디자인 시스템 체계를 따르는지에 따라서 달라짐.

- Color Variables 만드는 순서
    1. 아토믹 컬렉션 등록
    2. 시맨틱 컬렉션 등록(용도와 목적 설계)
    3. 아토믹을 시맨틱에 연결
    4. 화면에 시맨틱 컬러 사용(라이브러리)

---
- [실시간 연습](https://www.figma.com/design/VCZC0fKzkVApuXumxpPOWT/7%EC%A1%B0---%EA%B9%80%ED%98%84%EA%B2%BD---AIPD-Lv2--4---%ED%86%A0%ED%81%B0-%EB%A7%8C%EB%93%A4%EA%B8%B0--%EC%86%90%EC%9C%BC%EB%A1%9C--%ED%81%B4%EB%A1%9C%EB%93%9C-%EC%BD%94%EB%93%9C%EB%A1%9C-?node-id=1-2&t=xKwCr57OE7UBrN2h-1)  
하면서 배운 점  
→ 클로드가 참고할 레퍼런스 화면과 가져오고 싶은 요소를 미리 작성해두고 내가 만들 와이어 프레임에 반영하기.  
→ 스크롤 하며 보는 화면(프로토타입)과 늘어져있는 화면(디자인 파일)은 다르다. 프로토타입으로도 만들어서 확인해보는게 중요함.