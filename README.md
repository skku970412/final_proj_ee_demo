# EV 충전 예약 데모 · 사용자 시나리오

30분 단위로 충전 시간을 예약하고, 변경된 상태를 사용자와 운영자 화면에서 함께 확인하는 데모입니다. 처음에는 카메라 연결 없이 예약 흐름부터 확인합니다.

## 1. 데모 실행

카메라와 OCR 없이 사용자·관리자 두 화면의 예약 동기화부터 확인합니다.

Python, Node.js, npm을 준비하고 저장소 루트에서 실행합니다. [설치 스크립트](setup.sh)가 Python 가상환경과 웹 의존성을 준비합니다. 데모 데이터는 별도 SQLite 파일에 저장합니다.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 접속 주소는 각 Vite 서버가 출력한 값을 사용하세요. 관리자 설정과 허용 주소는 [환경 설정](backend/app/config.py)에서 확인합니다.

| 구성 요소 | 확인 방법 |
| --- | --- |
| [FastAPI 서버](backend/app/main.py) | `http://localhost:8000/health`가 `ok`를 반환하는지 확인합니다. |
| [사용자 화면](user-front/) | 테스트 차량으로 빈 시간대를 예약합니다. |
| [관리자 화면](admin-front/) | 같은 세션, 차량, 시간대의 예약이 나타나는지 확인합니다. |

웹에서만 요청이 실패하면 `VITE_API_BASE`가 서버 주소를 가리키는지, 실제 Vite 포트가 `CORS_ORIGINS`에 들어 있는지 확인하세요.

## 2. 한 건의 예약을 두 창에서 따라가기

같은 날짜의 빈 세션을 선택합니다. 사용자와 관리자는 별도 브라우저 프로필이나 일반 창과 시크릿 창을 사용하면 로그인 상태를 구분할 수 있습니다.

| 사용자 창에서 하는 일 | 관리자 창에서 확인할 결과 |
| --- | --- |
| 테스트 차량으로 14:00~14:30 예약 | 같은 날짜와 세션에 예약 한 건이 표시됩니다. |
| 같은 세션과 시간대를 다시 선택 | 기존 예약과 겹치는 두 번째 예약이 생성되지 않습니다. |
| 기존 예약 취소 | 해당 시간대가 다시 예약 가능한 상태로 돌아옵니다. |

시간이 다르게 보이면 [시간 변환 코드](backend/app/time_utils.py)와 `BUSINESS_TIMEZONE`을 확인합니다. 서버는 UTC를 사용하며 화면의 기본 시간대는 `Asia/Seoul`입니다.

## 3. 예약 후 차량이 들어왔을 때

[예약 조회 코드](backend/app/crud.py)는 차량 번호가 같고 `시작 시각 ≤ 촬영 시각 < 종료 시각`인 예약을 찾습니다. 예를 들어 같은 날 14:00부터 14:30까지 테스트 차량 한 대만 예약했다면 다음과 같이 판정합니다.

| 요청 | 예상 응답 | 이유 |
| --- | --- | --- |
| 같은 차량, 14:00 | `match=true` | 시작 시각을 포함합니다. |
| 같은 차량, 14:30 | `match=false` | 예약이 끝나는 시각입니다. |
| 다른 차량, 14:15 | `match=false` | 시간은 맞지만 차량 번호가 다릅니다. |

HTTP 200은 요청이 처리됐다는 뜻입니다. 차량 승인 여부는 응답의 `match`에서 확인합니다. [매칭 검증 기록](docs/plate-match-verification.md)에는 일치, 시간 불일치, 번호 불일치 사례가 있습니다.

입차 이미지까지 시험할 때는 `PLATE_SERVICE_URL`에 [인식 서비스](docs/plate-service.md)의 주소를 지정합니다. 기본값은 `http://localhost:8001/v1/recognize`입니다.

```sh
curl -F "image=@example.jpg" http://localhost:8000/api/license-plates
```

[데이터 모델](backend/app/models.py) · [예약 API](backend/app/routers/reservations.py) · [인식 라우터](backend/app/routers/plates.py) · [카메라 연결](camera-capture/README.md)

<details>
<summary>English quick start</summary>

Run `bash setup.sh` followed by `bash run.sh` from the repository root. Open the two Vite URLs printed in the terminal. Create a reservation in the user interface, check the same slot in the admin view, then cancel it. The optional image recognition service runs separately from the reservation API.

</details>
