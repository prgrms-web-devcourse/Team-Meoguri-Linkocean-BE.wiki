<h1>Coding Conventions</h1>
<h2>주석</h2>
<h3>클래스 위 - Documentation Comments</h3>
<pre><code class="language-java">/**
 * 영속성 계층에서 리포지토리를 사용하여 단순한 조회로직을 담당하는 컴포넌트를 'Query' 라고 지정한다.
 * - Query 는 클래스에 적용한다.
 */
public @interface Query {
}
</code></pre>
<ul>
<li><code>&lt;br&gt;, &lt;pre&gt;, &lt;li&gt;</code> 등의 html 태그는 사용하지 않음</li>
</ul>
<h3>메서드 위 - <strong><strong>Block Comments, Single-Line Comments</strong></strong></h3>
<pre><code class="language-java">/* 좋아요 숫자 업데이트 */
void updateLikeCount(long bookmarkId, ReactionType existedType, ReactionType requestType);

/* 태그 목록 조회 */
List&lt;GetUsedTagWithCountResult&gt; getUsedTagsWithCount(long profileId);
</code></pre>
<pre><code class="language-java">/**
 * 리액션 요청
 * - 사용자는 북마크에 대해 하나의 reaction 만을 가질 수 있다.
 * - 사용자는 reaction 을 등록, 취소, 변경 할 수 있다.
 * 		like,   hate   요청 reactionType   -&gt;  like,    hate
 * 등록	 0       0           like 		 	    1 		0
 * 취소	 1       0           like 		 	    0 		0
 * 변경	 0       1           like 		 	    1 		0
 */
void requestReaction(ReactionCommand command);
</code></pre>
<ul>
<li>인터페이스의 메서드에는 주석 필수, 적절한 한글 네이밍 제공</li>
<li><code>@Override</code> 메서드의 경우 인터페이스에 주석이 있으므로 생략 가능</li>
<li>혹은 더 구체적인 비즈니스 로직에 대한 주석을 Block-Comment 로 작성 가능</li>
</ul>
<h3>코드 내부 - <strong><strong>Single-Line Comments</strong></strong></h3>
<pre><code class="language-java">@Override
public void requestReaction(ReactionCommand command) {
...

/* 리액션 요청 */
final ReactionType existedType = profile.requestReaction(bookmark, requestType);

/* 북마크 좋아요 숫자 업데이트 */
bookmarkService.updateLikeCount(bookmarkId, existedType, requestType);
}
</code></pre>
<h3>테스트 코드</h3>
<ul>
<li><code>//given, //when, //then</code> 의 경우 에만 <strong><strong>End-Of-Line Comments 사용</strong></strong></li>
<li>그 외에는 <code>/* */</code> - <strong><strong>Single-Line Comments 사용</strong></strong></li>
</ul>
<h2>컨트롤러 계층</h2>
<ul>
<li>매핑 메서드 인자 작성 방식 아래와 같이 통일</li>
</ul>
<pre><code class="language-java">/* 북마크 등록 */
@PostMapping
public Map&lt;String, Object&gt; registerBookmark(
	final @AuthenticationPrincipal SecurityUser user,
	final @RequestBody RegisterBookmarkRequest request
) {
	return Map.of(&quot;id&quot;, bookmarkService.registerBookmark(request.toCommand(user.getProfileId())));
}
</code></pre>
<ul>
<li>하나의 컨트롤러에서 하나의 서비스에만 의존
<ul>
<li>예외) 프로필 사진 등록을 위한 ProfileService의 S3Uploader 의존</li>
<li>예외) 프로필 사진에서 태그 서비스, 북마크 서비스 등 의존 - 리팩토링중</li>
</ul>
</li>
<li>조회 요청의 경우 서비스에서 조회해온 Result 데이터를 Response 데이터로 변환 하는 중간에 new-line 하나 두기</li>
</ul>
<h2>서비스 계층</h2>
<ul>
<li><code>@Service</code> 는 항상 <code>@Transactional(readonly=true)</code> 와 함께 클래스를 선언한다
<ul>
<li>CUD 메서드의 경우 메서드에 <code>@Transactional</code> 추가</li>
</ul>
</li>
</ul>
<h2>영속성 계층</h2>
<ul>
<li>애그리거트 하나당 하나의 리포지토리를 제공한다.</li>
</ul>
<h2>Domain.entity</h2>
<ul>
<li>model 로 이름 바꾸고 싶음</li>
<li>vo 패키지 없애고 싶음</li>
</ul>
<h2>테스트 코드</h2>
<ul>
<li>
<p><code>//given //when //then</code> 주석 사용</p>
</li>
<li>
<p>계층별 테스트 작성시 BaseXXXTest 사용</p>
<ul>
<li>e.g.) <code>BaseControllerTest</code>, <code>BaseServiceTest</code></li>
<li>BaseXXXTest의 <code>한글 셋업 메서드</code>를 사용해 테스트 데이터 셋업하기</li>
<li>검증 대상이 되는 메서드의 호출은 셋업 메서드를 사용하지 않는다.</li>
<li><code>한글 검증 메서드</code>를 사용해 테스트 데이터를 검증 할 수 있다.</li>
</ul>
</li>
<li>
<p>검증 방식</p>
<ul>
<li>assertThat/ isEqaulTo를 기본으로 사용</li>
<li>가독성을 고려하여 다른 메서드 적절하게 사용
<ul>
<li>e.g.) <code>extracting</code> 시리즈, <code>isTrue</code></li>
</ul>
</li>
<li>검증이 덩어리로 처리 되는 경우 assertAll 사용해 한번에 검증</li>
</ul>
</li>
<li>
<p><code>@Nested</code></p>
<ul>
<li>테스트 이름의 prefix는 <code>@Nested</code> 클래스와 통일</li>
<li>depth 는 최대 하나</li>
<li>@Nested 를 사용하는 테스트의 경우 외부 클래스의 <code>@BeforeEach</code> 에서 데이터 셋업을 하지 않는다.
<ul>
<li>중복 코드가 발생하면 <code>setUpInternal</code>과 같은 방식으로 우회하고 테스트 메서드 별로 클래스 분리를 고려할것</li>
</ul>
</li>
</ul>
</li>
<li>
<p>테스트 이름 = 테스트_메서드_이름 (+ 테스트_결과) (+ 이유)</p>
<ul>
<li>테스트_메서드_이름
<ul>
<li>서비스 혹은 리포지토리의 인터페이스 간편 이름</li>
<li>간편 이름이 없거나 표현이 너무 길어저 메서드 이름이 충분히 메서드의 의도를 드러내는 경우 영문 메서드 명을 그대로 사용</li>
</ul>
</li>
<li>테스트 결과가 항상 성공이거나 굳이 필요 없는 경우 생략</li>
<li>e.g.) <code>북마크_생성_성공</code>, <code>북마크_생성_실패_이름이_너무_김</code></li>
</ul>
</li>
<li>
<p>반환값의 변수명은 메서드의 앞글자 따기</p>
<ul>
<li>e.g.) registedId = bookmakrService.registerBookmark(…)</li>
</ul>
</li>
<li>
<p>일련의 동일한 타입의 변수/필드를 선언 할때 숫자를 가장 뒤에 붙일 것</p>
<ul>
<li>e.g. ) <code>user1Id</code> X → <code>userId1</code> O</li>
</ul>
</li>
<li>
<p>테스트 순서는 성공 먼저, 실패</p>
</li>
<li>
<p>테스트의 전반적인 순서는 프로덕션 코드의 선언 순서와 통일하기</p>
</li>
<li>
<p>controller test</p>
<ul>
<li><code>mockMvc</code> 검증 시 when, then 절 <code>ResultActions</code> 를 추출하여 구분해 작성</li>
<li>doPrint 항상찍기</li>
</ul>
</li>
</ul>
<h2>Common</h2>
<ul>
<li>final 키워드 - 필요한 곳에 항상 사용</li>
<li>컬렉션(e.g. <code>TagIds</code>,<code>FavoriteCategories</code> …) 이 아닌 vo의 경우
<ul>
<li>enum (e.g. <code>ReactionType</code>, <code>OpenType</code>, <code>Category</code>, …)</li>
<li>별도의 table로 구분되지 않고 사용되는 필드 vo (e.g. <code>Email</code>, <code>Link</code>)</li>
<li>전역적으로 사용한다 (Controller Layer - Service Layer - Persistence Layer)</li>
</ul>
</li>
<li>예외 처리
<ul>
<li>버그 및 공격성 예외
<ul>
<li>→ <code>LinkoceanRuntimeException</code>  + 예외 메시지 발생</li>
<li>→ <code>CustomRestControllerAdvice.handleBadRequestException( )</code></li>
<li>→ 400 BadRequest + 메시지 무시</li>
</ul>
</li>
<li>입력 예외
<ul>
<li>→ <code>IllegalArgumentException</code> + 예외 메시지 발생</li>
<li>→ <code>CustomRestControllerAdvice.handleIllegalArgumentException( )</code></li>
<li>→ 400 BadRequest + 예외 메시지</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<h1>Namings</h1>
<h2><strong>도메인</strong></h2>


영어 | 한글
-- | --
bookmark | 북마크
user | 사용자
profile | 프로필
linkmetadata | 링크 메타데이터
notification | 알림
tag | 태그
follow | 팔로우
favorite | 즐겨찾기


<p><code>XXXInternal</code>, <code>XXX</code></p>
<ul>
<li>항상 쌍으로 제공 되어야 하며 XXXInternal은 XXX를 위한 로직을 Jpa QueryMethod 혹은 Jpql을 사용해 제공한다. XXX는 XXXInternal을 사용해 default 메서드로 간단한 변환작업만을 수행하여 제공한다.</li>
</ul>
<p><code>findXXXFetchYYYAndZZZ</code></p>
<ul>
<li>애그리거트 루트 XXX를 조회하며 연관 YYY, ZZZ를 fetch 조인 한다</li>
</ul>
<h2><strong>@Query</strong></h2>
<ul>
<li>영속성 계층에서 리포지토리를 사용하여 단순한 조회로직을 담당하는 컴포넌트를 'Query' 라고 지정한다.</li>
<li>리포지토리를 사용한 조회가 상대적으로 단순하지만 재활용이 많이 되는 경우 Query 를 활용한다
<ul>
<li>Find,Check + [도메인] + [Query]</li>
<li>e.g. <code>FindBookmarkByIdQuery</code>, <code>CheckIsFollowQuery</code></li>
</ul>
</li>
<li>리포지토리를 사용한 조회가 복잡하여 로직을 분리 시키는 것이 적절하다고 생각될때 Query 를 활용한다.
<ul>
<li>[도메인] + [Query]</li>
<li>e.g.) , <code>ReactionQuery</code></li>
</ul>
</li>
</ul>
<h2><strong>DTO</strong></h2>
<h2><strong>컨트롤러 계층</strong></h2>
<h3><strong>요청(Request)</strong></h3>
<p><code>[비즈니스 용어] + [도메인] + [Request]</code></p>
<ul>
<li>비즈니스 용어, 도메인 만으로 구분되지 않는 경우 <code>컨트롤러 메서드 이름 + [Request]</code></li>
</ul>
<h3><strong>응답(Response)</strong></h3>
<p><code>[도메인] + [Response]</code></p>
<ul>
<li>도메인 만으로 응답이 구분되지 않는경우 <code>컨트롤러 메서드 이름 + [Response]</code></li>
</ul>
<h2><strong>서비스 계층</strong></h2>
<h3><strong>명령 (Command)</strong></h3>
<ul>
<li><code>[비즈니스 용어] + [도메인] + [Command]</code></li>
<li>데이터의 변경을 요구하는 경우 사용</li>
</ul>
<h3><strong>결과 (Result)</strong></h3>
<ul>
<li><code>[비즈니스 용어] + [도메인] + [Result]</code></li>
<li>조회성 요청에 대한 응답으로 사용한다</li>
</ul>
<h2><strong>영속성 계층</strong></h2>
<h3><strong>조건 (Cond - Condition)</strong></h3>
<ul>
<li>조회의 필터링 조건</li>
<li>서비스 계층에서도 활용가능 하다</li>
<li>e.g.) <code>BookmarkFindCond</code>, <code>ProfileFindCond</code></li>
</ul>
<h3><strong>페이저블 (pageable)</strong></h3>
<ul>
<li>Spring 의 <code>PageRequest</code> 사용</li>
<li>컨트롤러 계층에서도 활용 가능 하다</li>
</ul>
<h3><strong>페이지 (Page)</strong></h3>
<ul>
<li>Spring 의 PageImpl 사용</li>
<li>서비스 계층에서도 활용 가능 하다</li>
</ul>
<h2>Common</h2>
<ul>
<li>메서드 명
<ul>
<li><code>checkXXX</code> : void를 반환하며 인자에 대한 검증으로 사용 - 예외 터트림
<ul>
<li>e.g.) <code>Preconditions.checkNotNull()</code>, <code>Preconditions.checkArgument()</code></li>
</ul>
</li>
</ul>
</li>
<li>값 객체의 필드명
<ul>
<li>단일 필드인 경우 <code>value</code>,</li>
<li>컬렉션 필드인 경우 <code>values</code> 사용</li>
</ul>
</li>
</ul>
<h1>Architecture Rules</h1>
<h3>계층형 구조</h3>
<h3>프로필/북마크 조회 시 join 처리</h3>
<h3>도메인 서비스가 필요한 기능 (여러 애그리거트에 걸친 CUD 요청)</h3>
<ul>
<li>현재 도메인 서비스로 동작 중인 기능 (계층 구분은 안 되어 있음)
<ul>
<li>프로필 등록 - 사용자 테이블에 외래키 물려주기</li>
<li>북마크 등록/수정 - 태그 테이블에 데이터 추가</li>
</ul>
</li>
<li><code>TODO</code>
<ul>
<li>
<p>북마크 상세 <code>조회</code> - 북마크 조회 기록 테이블에 데이터 추가/변경</p>
<p>→ <code>이벤트 처리</code>가 적절할 듯?</p>
</li>
<li>
<p>북마크 수정/삭제 - 즐겨찾기 테이블에 데이터 삭제</p>
</li>
</ul>
</li>
</ul>
