# 정적 분석(AST 파싱) 기초 학습

## 1. 정적 분석이란

**정적 분석(Static Analysis)**은 코드를 실행하지 않고 소스 코드 자체를 분석해서 구조·의존성·잠재적 문제를 파악하는 기법이다. 반대 개념인 **동적 분석**은 프로그램을 실제로 실행하며 런타임 상태(변수 값, 호출 순서, 메모리 등)를 관찰한다.

프로젝트 구조 시각화 앱의 목표(파일 간 관계, 클래스/함수 구조를 자동으로 추출)에는 정적 분석이 맞는 접근이다 — 코드를 돌리지 않고도 "이 파일이 무엇을 import하는지", "이 클래스가 어떤 프로퍼티·메서드를 가지는지"를 알아낼 수 있기 때문이다.

## 2. AST(추상 구문 트리)란 무엇인가

**AST(Abstract Syntax Tree)**는 소스 코드의 문법 구조를 트리 형태로 표현한 자료구조다. 코드를 문자열 그대로 다루는 대신, "이건 함수 정의고 그 안에 이런 문장들이 있다"는 구조화된 형태로 다룰 수 있게 해준다.

예를 들어 다음 파이썬 코드는

```python
def add(a, b):
    return a + b
```

대략 이런 트리로 표현된다.

```
FunctionDef(name='add', args=[a, b])
└── Return
    └── BinOp(op=Add)
        ├── Name('a')
        └── Name('b')
```

"Abstract(추상)"인 이유는 괄호, 세미콜론, 들여쓰기 같은 문법적 디테일은 버리고 **의미 단위**(이것은 함수다, 이것은 덧셈이다)만 남기기 때문이다.

## 3. 파싱 파이프라인 — 코드가 AST가 되기까지

일반적으로 3단계를 거친다.

1. **Lexing(어휘 분석)**: 소스 코드 문자열을 토큰(token) 단위로 쪼갠다. `def add(a, b):` → `[DEF, NAME(add), LPAREN, NAME(a), COMMA, NAME(b), RPAREN, COLON]`
2. **Parsing(구문 분석)**: 토큰 나열을 문법 규칙에 따라 트리 구조(AST)로 조립한다.
3. **(선택) 의미 분석**: 타입 체크, 변수 스코프 확인 등 트리에 의미를 더한다. 컴파일러는 이 단계를 거치지만, 우리가 하려는 구조 시각화 목적에서는 대부분 생략 가능하다.

우리가 만들 도구는 1~2단계까지만 활용하면 된다 — 코드를 실행 가능한 형태로 만들 필요는 없고, "구조를 읽어서 그리기"만 하면 되기 때문이다.

## 4. 언어별 AST 접근 방법

| 언어 | 파싱 도구 | 비고 |
|---|---|---|
| Python | 표준 라이브러리 `ast` 모듈 | 별도 설치 없이 바로 사용 가능. `ast.parse(source)`로 트리 획득 |
| Swift | `SwiftSyntax`(Apple 공식) 또는 `SourceKitten` | RhythmTrainer(iOS 프로젝트)를 분석하려면 이쪽이 필요 |
| JavaScript/TypeScript | `@babel/parser`, `typescript` 컴파일러 API | HTML/D3.js 뷰어를 직접 만들 때 참고 가능 |
| 범용 | `tree-sitter` | 다언어 지원 파서 생성기. 여러 언어를 하나의 도구로 다루고 싶을 때 유력한 선택지 |

프로젝트 계획서에는 "Python(AST 파싱) + Graphviz"로 되어 있는데, 유의할 점이 있다: **Python의 `ast` 모듈은 Python 코드만 파싱할 수 있다.** RhythmTrainer는 Swift 프로젝트이므로, 실제로 이 코드베이스를 분석하려면 아래 둘 중 하나가 필요하다.

- Python 스크립트가 **SourceKitten** 같은 외부 도구를 서브프로세스로 호출해서 Swift AST(JSON 형태)를 받아온 뒤, 그 결과를 Python으로 후처리
- 아예 Swift로 분석 스크립트를 작성해 `SwiftSyntax`를 직접 사용

작은 학습용 예제(파이썬 스크립트 자체의 구조 분석)는 표준 `ast` 모듈로 바로 연습하고, RhythmTrainer 같은 실제 Swift 코드에 적용하는 단계에서 SourceKitten/SwiftSyntax 연동을 검토하는 2단계 학습 순서가 합리적이다.

## 5. Python `ast` 모듈 실습 예시

```python
import ast

source = '''
class BeatAnalysisService:
    def analyze(self, audio):
        return self._detect_peaks(audio)

    def _detect_peaks(self, audio):
        pass
'''

tree = ast.parse(source)

for node in ast.walk(tree):
    if isinstance(node, ast.ClassDef):
        print(f"class: {node.name}")
    elif isinstance(node, ast.FunctionDef):
        print(f"  method: {node.name}")
```

출력:
```
class: BeatAnalysisService
  method: analyze
  method: _detect_peaks
```

`ast.walk()`로 트리 전체를 순회하며 원하는 노드 타입(클래스, 함수, import 문 등)만 골라내는 것이 핵심 패턴이다. 의존성 그래프를 뽑으려면 `ast.Import`/`ast.ImportFrom` 노드를, 클래스 관계를 뽑으려면 `ast.ClassDef`의 `bases`(상속) 속성을 함께 본다.

## 6. 프로젝트에 적용할 계획

1. **연습 단계**: 파이썬으로 짠 소규모 스크립트(혹은 이 저장소의 도구 스크립트 자체)를 `ast` 모듈로 파싱해 클래스/함수/import 관계를 추출하는 미니 스크립트 작성
2. **Swift 적용 단계**: RhythmTrainer의 Views/ViewModels/Services 파일들을 SourceKitten으로 파싱 → JSON 결과를 Python으로 읽어 "어떤 파일이 어떤 타입을 정의하고, 어떤 타입을 참조하는지" 그래프 추출
3. **시각화 연결**: 추출한 그래프를 Graphviz(정적 구조)와 Mermaid(수동 검증용)로 그려서 비교 → C4 모델의 Component 레벨과 매핑
4. **범용화**: 이후 다른 언어 프로젝트로 확장할 때는 `tree-sitter` 도입을 검토해 언어별 파서를 개별 관리하지 않도록 함

## 7. 정적 분석의 한계 — 함께 알아둘 것

- **동적 바인딩을 못 잡는다**: `getattr()`처럼 런타임에 결정되는 호출은 AST만 봐서는 알 수 없다. Swift의 프로토콜 기반 의존성 주입도 마찬가지로, 정적 분석만으로는 "실제로 어떤 구현체가 주입되는지" 100% 확정하기 어렵다.
- **완벽한 그래프보다 "충분히 유용한" 그래프가 목표**: 완전 자동화보다 자동 추출 + 사람이 보정하는 하이브리드가 현실적이라는 점은 앞서 정리한 C4 모델 문서의 결론과도 일치한다.

## 참고

- Python 공식 문서 — `ast` 모듈: https://docs.python.org/3/library/ast.html
- SwiftSyntax (Apple): https://github.com/swiftlang/swift-syntax
- SourceKitten: https://github.com/jpsim/SourceKitten
- tree-sitter: https://tree-sitter.github.io/tree-sitter/
