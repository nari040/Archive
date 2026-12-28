# Reference Archive

런웨이·매거진·그래픽·인테리어·빈티지·이론·웹·영상·역사·앱·도서·다큐·여행까지, 공나경님이 모은 패션·디자인 레퍼런스 **164개**와 인스타그램 계정 **25개**(총 189개)를 한 화면에서 바로 열어 보는 아카이브입니다.

- 라이브 주소: https://nari040.github.io/Archive/

## 쓰는 법

- **로그인**: 사이트를 열면 먼저 개인 로그인 화면이 나옵니다. 이메일 + 비밀번호로 로그인하고, 처음 한 번만 `계정 만들기` 탭에서 가입합니다(가입 확인 메일의 링크를 누르면 로그인됩니다).
- **상단 화면 전환**: `레퍼런스` / `인스타` / `내 아카이빙` 세 페이지를 세그먼트 버튼으로 오갑니다.
- **미감·취향 노트**: `레퍼런스` 맨 위에서 `@tpp.mag`의 ‘취향을 기르는 4가지 방법’ 명언이 돌아가며 보이고, `미감 노트 펼쳐 보기`를 누르면 `@tpp.mag` 4가지와 `@tae_yunn6`의 ‘미감 기르는 법’ TIP을 펼쳐 볼 수 있어요.
- **검색**: 이름·키워드(예: 데님, 런웨이, 일본, 무료)로 실시간 필터링
- **분야 탭**: 런웨이 / 매거진 / 그래픽·무드 / 인테리어·공간 / 가구·소재 / 빈티지·마켓 / 툴·글쓰기 / 이론·논문 / 웹·UI / 영상·포스터 / 역사·아카이브 / 앱 / 도서 / 다큐 / 여행·로컬
- **카드**: 각 레퍼런스 카드 위에 16:10 비율의 썸네일 프레임이 있어요. 사이트의 대표 이미지(`og:image`)를 640×400 JPEG로 가볍게 압축해 `thumbs/`에 두고, 이미지가 없거나 불러오지 못한 곳은 분야·이름·도메인 기반의 타이포그래피 커버 카드로 대신 보여 줍니다(`loading="lazy"`, `onerror` 자동 폴백). 그 아래 한 줄 소개 + `사용법`/`활용` 두 줄 가이드가 있고, 링크는 새 탭에서 열립니다.
- **인스타**: 인스타그램 계정 25곳만 따로 모은 카드 그리드입니다. 프로필 핸들(`@...`), 분야 태그, 소개, `사용법`/`활용`, `인스타 열기 ↗` 버튼이 있고, 자체 검색·`찜한 것`/`숨긴 항목` 탭이 있어요.
- **별(찜)**: 항목 오른쪽 별을 눌러 저장하고 각 화면의 `찜한 것` 탭에서 모아 보기 (헤더 `찜` 배지에는 두 화면 전체 찜 개수가 표시됩니다)
- **숨기기·복원**: 휴지통을 누르면 해당 화면의 `숨긴 항목` 탭으로 이동하며, 6초 안에 `되돌리기`를 누르거나 `숨긴 항목` 탭에서 `복원`을 누르면 돌아옴
- **내 아카이빙**: 직접 찾은 레퍼런스를 제목·URL·카테고리·한 줄 메모·태그로 담고, 수정·삭제·검색·카테고리 필터링하는 개인 스크랩북. 상단 배지가 `로컬 저장됨` / `클라우드 동기화됨`을 표시해요.

## 개인 로그인 + 동기화 (Supabase)

- 계정과 찜·숨김 기록은 Supabase(`nari040's Project`, `archive_prefs` 테이블)에 저장됩니다. 같은 이메일로 로그인하면 폰과 컴퓨터가 같은 기록을 씁니다.
- 별 토글·숨기기·되돌리기·복원은 누르는 즉시 클라우드에 반영(`upsert`)됩니다.
- 창으로 돌아오거나 다시 탭으로 들어오면(`focus` / `visibilitychange`) 서버에서 다시 불러오고, Supabase Realtime(`archive_prefs_sync` 채널)이 연결돼 있으면 다른 기기의 변경도 바로 따라옵니다. 연결이 끊기면 헤더에 `오프라인`으로 표시되고, 브라우저 `localStorage` 캐시에 남아 있다가 다시 연결될 때 올라갑니다.
- 헤더에 로그인한 이메일, 동기화 상태 점(`동기화됨` / `동기화 중…` / `오프라인`), `로그아웃` 버튼이 있습니다.
- **무료 플랜만 사용**합니다. 페이지에는 공개용 `publishable` 키만 들어 있고 비밀 키(`secret` / `service_role`)는 넣지 않았습니다.
- **개인정보 보호**: `archive_prefs`는 RLS(Row Level Security)가 켜져 있어 `auth.uid() = user_id`인 본인 행만 읽고 쓸 수 있습니다. 공개 GitHub 저장소라 `index.html` 소스 자체는 누구나 볼 수 있지만, 사이트 화면은 로그인 전에는 보이지 않고 개인 기록은 로그인한 본인 계정만 접근할 수 있습니다.
- 인스타 탭으로 옮긴 계정들도 기존 `data-id`(`ig-*`, `apse`, `synapse`, `behind-the-lens`)를 그대로 쓰므로 기존 찜·숨김 기록이 유지됩니다.

### 내 아카이빙 저장 구조

- 우선 `localStorage` 키 `my_archive_notes_v1`에 즉시 저장됩니다(오프라인에서도 동작).
- 로그인 상태에서는 Supabase `archive_notes` 테이블과 동기화됩니다. 테이블이 아직 없으면 오류 없이 `로컬 저장됨`으로 조용히 폴백하고, 테이블을 만들면 자동으로 `클라우드 동기화됨`으로 바뀝니다.
- 테이블 스키마:

```sql
create table if not exists public.archive_notes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  url text default '',
  category text default '',
  memo text default '',
  tags text default '',
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
alter table public.archive_notes enable row level security;
create policy "own notes" on public.archive_notes
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
alter publication supabase_realtime add table public.archive_notes;
```

## 파일

- `index.html` — 사이트 전체 (단독 실행 가능한 정적 페이지 + Supabase Auth/동기화)
- `thumbs/{data-id}.jpg` — 레퍼런스 카드용 대표 이미지 썸네일 91장 (640×400 JPEG, quality 76, 총 약 2.1MB). `og:image`가 없거나 접근이 막힌 73곳은 이미지 파일 없이 CSS 타이포그래피 커버로 표시됩니다.
