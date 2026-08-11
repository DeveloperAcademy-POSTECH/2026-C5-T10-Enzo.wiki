<h2>1. 패턴(Pattern)이란</h2>
<p>소프트웨어에서 "패턴"은 특정 규칙이나 강제 사항이 아니라, 반복적으로 등장하는 문제를 해결하기 위해 널리 검증된 <strong>설계 템플릿</strong>을 말한다. "이 코드를 꼭 이렇게 짜야 한다"가 아니라 "이런 구조로 나누면 유지보수와 테스트가 쉬워지더라"는 경험의 축적이다.</p>
<p>UI 아키텍처 패턴은 그중에서도 화면(View), 데이터(Model), 그리고 그 둘을 잇는 로직을 어떻게 분리할지에 대한 패턴이다. 공통 목표는 다음과 같다.</p>
<ul>
<li>화면(View)과 데이터(Model)를 직접 얽히지 않게 분리한다.</li>
<li>비즈니스 로직을 UI 프레임워크에 종속되지 않게 만들어 테스트 가능하게 한다.</li>
<li>코드가 커져도 한 파일/클래스가 비대해지지 않도록 책임을 나눈다.</li>
</ul>
<p>MVC, MVP, MVVM은 모두 "Model + View + 중간 계층"이라는 같은 뼈대를 공유하되, 그 중간 계층이 View와 어떻게 관계를 맺는지가 다르다.</p>
<h2>2. MVC (Model-View-Controller)</h2>
<p>가장 오래되고 가장 널리 알려진 패턴. 1970년대 Smalltalk에서 시작되었다.</p>
<ul>
<li><strong>Model</strong>: 데이터와 비즈니스 로직을 담당. UI를 전혀 모른다.</li>
<li><strong>View</strong>: 화면에 무언가를 보여주는 역할. 수동적이다.</li>
<li><strong>Controller</strong>: 사용자 입력을 받아 Model을 조작하고, 그 결과를 View에 반영하도록 지시한다.</li>
</ul>
<h3>특징</h3>
<p>Controller가 View와 Model 양쪽을 다 알고 직접 제어한다. View는 Model의 변경 사항을 알림(notification) 형태로 받아 스스로 갱신하기도 한다(옵저버 패턴 결합).</p>
<h3>한계</h3>
<p>앱이 커질수록 Controller가 화면 전환, 입력 처리, 상태 관리를 모두 떠안게 되어 비대해지는 문제가 흔하다. 이를 "Massive View Controller"라고 부른다(iOS에서 특히 자주 언급됨).</p>
<h2>3. MVP (Model-View-Presenter)</h2>
<p>MVC의 한계를 보완하기 위해 등장한 변형.</p>
<ul>
<li><strong>Model</strong>: MVC와 동일, 데이터·비즈니스 로직.</li>
<li><strong>View</strong>: 상태를 스스로 들고 있지 않는 완전히 수동적인 존재. 인터페이스(프로토콜)로 정의된다.</li>
<li><strong>Presenter</strong>: Controller와 비슷하지만, View를 직접 참조하지 않고 View 인터페이스를 통해서만 지시한다.</li>
</ul>
<h3>특징</h3>
<p>View와 Presenter 사이가 인터페이스로 분리되어 있어, Presenter를 UI 없이도 단위 테스트하기 쉽다. View는 "이 텍스트를 보여줘", "이 버튼을 비활성화해" 같은 명령을 받기만 한다.</p>
<h3>한계</h3>
<p>View 인터페이스가 화면 요소 하나하나에 대응해야 해서, 화면이 복잡해지면 인터페이스도 같이 비대해진다.</p>
<h2>4. MVVM (Model-View-ViewModel)</h2>
<p>현재 SwiftUI, Jetpack Compose, WPF 등 선언형 UI 프레임워크에서 사실상 표준으로 쓰이는 패턴.</p>
<ul>
<li><strong>Model</strong>: 데이터·비즈니스 로직.</li>
<li><strong>View</strong>: 선언형으로 UI를 그리며, ViewModel의 상태를 관찰(observe)한다. 자기 상태를 직접 조작하지 않는다.</li>
<li><strong>ViewModel</strong>: View가 필요로 하는 상태(예: <code>@Published</code> 프로퍼티)와 액션(사용자 입력 처리 로직)을 제공한다. View를 직접 참조하지 않는다.</li>
</ul>
<h3>특징</h3>
<p>MVP와 다른 점은 "인터페이스로 View에 명령"하는 대신 <strong>데이터 바인딩</strong>으로 연결된다는 것이다. ViewModel의 상태가 바뀌면 바인딩된 View가 자동으로 갱신된다. 이 덕분에 View → ViewModel 참조는 있어도 ViewModel → View 참조는 없는, 단방향에 가까운 의존 구조가 만들어진다.</p>
<h3>장점</h3>
<ul>
<li>ViewModel은 UI 프레임워크와 무관하게 단위 테스트 가능.</li>
<li>View는 최대한 얇게 유지되고, 로직은 ViewModel에 집중된다.</li>
<li>선언형 UI(SwiftUI 등)와 자연스럽게 맞아떨어진다(상태가 바뀌면 화면이 알아서 다시 그려짐).</li>
</ul>
<h3>한계</h3>
<p>ViewModel이 여러 화면의 상태를 떠안으면 결국 "Massive ViewModel" 문제가 재현될 수 있다. 이 때문에 실무에서는 Service/Repository 계층을 추가로 분리하는 경우가 많다.</p>
<h2>5. 세 패턴 비교</h2>

구분 | MVC | MVP | MVVM
-- | -- | -- | --
중간 계층 | Controller | Presenter | ViewModel
View와의 관계 | Controller가 View를 직접 조작 | 인터페이스를 통해 명령 | 데이터 바인딩으로 관찰
View의 역할 | 어느 정도 능동적(스스로 갱신) | 완전히 수동적 | 상태를 구독하고 표시만
테스트 용이성 | 낮음(Controller가 View에 강결합) | 높음(인터페이스 목킹) | 높음(ViewModel 단독 테스트)
대표 사용처 | 전통적 웹 프레임워크(Rails, ASP.NET MVC) | 안드로이드(과거), 일부 iOS | SwiftUI, Jetpack Compose, WPF


<h2>6. RhythmTrainer 프로젝트 적용 예시</h2>
<p>현재 코드 구조는 MVVM에 Service 계층을 더한 형태다.</p>
<ul>
<li><strong>Model</strong>: <code>Song</code>, <code>PracticeSession</code>, <code>SessionResult</code>, <code>BeatGrid</code></li>
<li><strong>View</strong>: <code>PracticeView</code>, <code>SongLibraryView</code>, <code>HistoryView</code> 등 SwiftUI 화면</li>
<li><strong>ViewModel</strong>: <code>PracticeSessionViewModel</code>, <code>SongLibraryViewModel</code>, <code>HistoryViewModel</code> 등 — <code>@Published</code> 상태와 액션 로직 보유</li>
<li><strong>Service (MVVM 표준에는 없는 부가 계층)</strong>: <code>BeatAnalysisService</code>, <code>SongUploadService</code> — ViewModel이 직접 처리하기엔 무거운 작업(오디오 분석, 업로드)을 위임받는 역할</li>
<li><strong>WatchConnectivity</strong>: 폰-워치 간 통신을 담당하는 별도 계층. 어느 패턴에도 속하지 않는, 플랫폼 특화 인프라 코드</li>
</ul>
<p>즉 순수 MVVM 3계층이 아니라, 실제로는 <strong>View – ViewModel – Service – Model</strong>의 4계층 구조에 가깝다.</p></body></html>