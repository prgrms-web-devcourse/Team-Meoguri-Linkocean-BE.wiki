<h2>도메인</h2>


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

<h2>비즈니스 용어</h2>
<ul>
<li>컨트롤러, 서비스 계층 에서 활용</li>
</ul>


영어 | 한글 | 컨트롤러 메서드 사용 예
-- | -- | --
register | 등록 | registerBookmark, registerProfile
getXXXs | 목록 조회 | getMyBookmarks, getAllCetegories, getProfiles
getDetailed | 상세 조회 | getDetailedBookmark, getDetailedProfile
update | 수정 | updateBookmark, updateProfile
remove | 삭제 | removeBookmark
follow/unfollow | 팔로우/언팔로우 | follow/unfollow
favorite/unfavorite | 즐겨찾기/ 즐겨찾기 취소 | favorite/unfavorite
login/loginSuccess | 로그인/로그인 성공 | login/loginSuccess
share | 공유 | shareNotification
obtain | 얻기 | getOrSaveLinkmetadataTitle


<h3>영송성 계층의 용어</h3>


영어 | 한글 | 리포지토리 메서드 사용 예
-- | -- | --
find | 조회 | findByProfile_idAndBookmark
save | 저장 | save
update | 수정 | update
delete | 삭제 | deleteByProfileAndBookmarkAndType
exists | 존재 확인 | existsByOwner_idAndBookmark
count | 카운트 조회 | countReactionGroup





<h2>@Query</h2>
<ul>
<li>영속성 계층에서 리포지토리를 사용하여 단순한 조회로직을 담당하는 컴포넌트를 'Query' 라고 지정한다.</li>
<li>리포지토리를 사용한 조회가 상대적으로 단순하지만 재활용이 많이 되는 경우 Query 를 활용한다
<ul>
<li>Find,Check + [도메인] + [Query]</li>
<li>e.g. <code>FindBookmarkByIdQuery</code>, <code>CheckIsFollowQuery</code></li>
</ul>
</li>
<li>리포지토리를 사용한 조회가 복잡하여 로직을 분리 시키는 것이 적절하다고 생각될때 Query 를 활용한다.
<ul>
<li>[도메인] + [Query]</li>
<li>e.g.) , <code>ReactionQuery</code></li>
</ul>
</li>
</ul>
<h1>DTO</h1>
<h2>컨트롤러 계층</h2>
<h3>요청(Request)</h3>
<p><code>[비즈니스 용어] + [도메인] + [Request]</code></p>
<ul>
<li>비즈니스 용어, 도메인 만으로 구분되지 않는 경우 <code>컨트롤러 메서드 이름 + [Request]</code></li>
</ul>
<h3>응답(Response)</h3>
<p><code>[도메인] + [Response]</code></p>
<ul>
<li>도메인 만으로 응답이 구분되지 않는경우 <code>컨트롤러 메서드 이름 + [Response]</code></li>
</ul>
<h2>서비스 계층</h2>
<h3>명령 (Command)</h3>
<ul>
<li><code>[비즈니스 용어] + [도메인] + [Command]</code></li>
<li>데이터의 변경을 요구하는 경우 사용</li>
</ul>
<h3>결과 (Result)</h3>
<ul>
<li><code>[비즈니스 용어] + [도메인] + [Result]</code></li>
<li>조회성 요청에 대한 응답으로 사용한다</li>
</ul>
<h2>영속성 계층</h2>
<h3>조건 (Cond - Condition)</h3>
<ul>
<li>조회의 필터링 조건</li>
<li>서비스 계층에서도 활용가능 하다</li>
<li>e.g.) <code>BookmarkFindCond</code>, <code>ProfileFindCond</code></li>
</ul>
<h3>페이저블 (pageable)</h3>
<ul>
<li>Spring 의 <code>PageRequest</code> 사용</li>
<li>컨트롤러 계층에서도 활용 가능 하다</li>
</ul>
<h3>페이지 (Page)</h3>
<ul>
<li>Spring 의 PageImpl 사용</li>
<li>서비스 계층에서도 활용 가능 하다</li>
</ul>


- 메서드 명
   - `checkXXX` : void를 반환하며 내부적으로 예외를 터티를 가능성이 있는 인자에 대한 검증으로 사용
       - e.g.) `Preconditions._checkNotNull()_`, `Preconditions._checkArgument()_`
- 값 객체의 필드명
   - 단일 필드인 경우 `value`,
   - 컬렉션 필드인 경우 `values` 사용
