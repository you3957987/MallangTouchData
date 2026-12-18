# MallangTouchData

멜랑토피아 외부 운영 데이터입니다.

`mailbox/mailbox.json`은 우편함용 배포 데이터입니다. 우편과 공지가 없을 때는 `version`을 1로 유지하고 `entries`에 빈 배열을 넣습니다. 이전 샘플의 ID는 게임의 `MailboxManager.RETIRED_SAMPLE_IDS`에서 제외하므로 재사용하지 않습니다.

- 한국어 제목·요약·본문은 구버전용으로 보존합니다. `translations`의 언어 코드 아래에 `title`, `summary`, `content`를 넣으면 새 앱에서 해당 언어로 표시합니다. 각 항목에 한국어 원문과 17개 번역을 함께 작성합니다.
- `id`는 고유하고 재지급하지 않을 항목은 변경하지 않습니다.
- `type`은 `mail` 또는 `notice`입니다.
- `date`는 `YYYY-MM-DD`입니다.
- 예약 시작은 `start_at`, 수령 종료는 `end_at`에 한국 시간으로 적습니다(예: `2026-12-31T23:59:59+09:00`). 시작과 종료 초를 포함합니다. 시작 생략 시 즉시 표시하며 종료 생략 시 무제한입니다. 기한이 미정이면 작성 전에 사용자에게 확인합니다. 기간 기능을 지원하지 않는 구버전 앱에서는 두 필드가 무시됩니다.
- 조각만 지급할 때는 기존 `reward_type`에 `mallang_shards`, `reward_amount`에 양의 정수를 넣습니다. 복수 보상은 두 필드 대신 `"rewards": [{"type":"mallang_shards","amount":20},{"type":"prop","content_id":"object.rock","duplicate_shards":10}]`처럼 작성합니다. 지원 종류는 `mallang_shards`, `mallang`, `color`, `prop`, `background`, `frame`, `frame_color`, `sticker`입니다. 상품별 `duplicate_shards`는 보유 중이거나 앞서 지급한 상품을 대신할 멜랑 조각 수(정수 0~99,999)입니다. 예시의 10개는 기본값이 아니며 미지정 시 작성 전에 사용자에게 확인합니다. 0 또는 기존 데이터의 누락값은 중복 상품만 제외합니다. 해당 형식이나 상품을 지원하지 않는 앱은 목록 전체를 거부하므로 배포 전에 게임의 `docs/MailboxSystem.md`에서 지원 범위를 확인합니다.
- 공지는 `reward_type`이 빈 문자열이고 `reward_amount`가 0입니다.
- `claimed`·`read`·`visible`은 클라이언트의 기존 저장 파일에 ID별로 기록하며 운영 JSON에서 수령 여부를 제어하지 않습니다.

게임의 원격 연동 구현은 앱 실행 시 아래 고정 주소에서 JSON을 다운로드합니다. 이 코드를 포함한 앱을 최초 배포한 뒤에는 `mailbox/mailbox.json`을 수정하고 main 브랜치에 커밋·푸시하면 다음 앱 실행 때 반영됩니다. GitHub CDN 캐시로 반영이 지연될 수 있습니다.

<https://raw.githubusercontent.com/you3957987/MallangTouchData/main/mailbox/mailbox.json>

정상 데이터만 `user://mailbox_cache.json`에 저장하며 다운로드·검증·캐시 저장 실패 시 기존 정상 목록을 유지합니다. 정상 캐시가 없거나 손상되었으면 앱 내부 번들 JSON을 사용합니다. `version`은 1, 최대 크기는 1MiB, 항목은 최대 1,000개이며 잘못된 항목이 하나라도 있으면 전체 갱신을 거부합니다. 표시 날짜는 실제 달력 날짜를 사용합니다. 목록과 모두 받기는 최신 날짜부터 처리하며 같은 날짜는 파일의 `entries` 순서를 따릅니다. 먼저 지급한 상품에 따라 이후 중복 치환량이 달라질 수 있습니다. 기존 ID의 보상 수정이나 제거·재등록으로 수령 기록을 초기화할 수 없으며, 새 지급에는 새 ID를 사용합니다.

공개 저장소의 열람과 원본 브랜치 수정 권한은 다릅니다. 개인 포크의 수정은 앱에 반영되지 않습니다. 다만 기기의 저장·캐시 변조, 데이터 삭제·재설치, 다른 기기에서의 재수령을 강제로 막는 서버 인증은 없습니다. 운영자 계정 탈취나 새 ID 반복 발행도 JSON 형식 검증만으로 막을 수 없습니다. 토큰·개인정보는 포함하지 마세요. 자세한 검증·저장 정책과 악용 검토는 MallangTouch의 `docs/MailboxSystem.md`를 참고하세요.
