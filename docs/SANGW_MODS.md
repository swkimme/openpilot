# sangw 수정 사항 (아이오닉5용, openpilot 1.0)

> 기준: 공식 `release-tizi` (sunnypilot v2026.003.000 = openpilot 1.0, 커밋 `8d2472d`) 위의 `ioniq5-mod-1.0`.
> 코드의 `[sangw 수정]` 주석이 이 문서 항목이다. 2026-12-28 이식 — **문법 검사만 했고 테스트·기기 확인은 아직.**
> 옛 버전(v2026.002.002) 기록: `git show ioniq5-mod:docs/SANGW_MODS.md`

## 2. 운전자 감시 (`openpilot/selfdrive/monitoring/policy.py`)
| 항목 | 1.0 순정 | 지금 |
|---|---|---|
| 앞 보라는 경고 1·2·3단계 | 5 · 8 · 13초 | 10 · 20 · 30초 |
| 폰 감지 (`_PHONE_THRESH`) | 0.5 | 1.1 = 끔 |
| 고개 각도 pitch / yaw (slack) | 0.3133 / 0.4020 (0.3237 / 0.5042) | 0.36 / 0.462 (0.372 / 0.58) |
| 앞을 1.5초 계속 보면 게이지 꽉 채움 | 없음 | 있음 |

- 1.0의 졸음 감지는 켠 채로 써 봄. 눈 감은 게 10초쯤 이어질 때의 경고는 위 값과 무관. 게이지로 잡는 졸음은 첫 경고가 10초.

## 3. 경고음 (`openpilot/selfdrive/ui/soundd.py`)
- 1·2단계 0.5배, 3단계 0.7배(점점 커지는 최대치에 곱함), 졸음 경고 0.5배. 충돌 경고 등은 그대로.
- 조용 모드에선 1단계 알림음이 안 남. 졸음 경고는 조용 모드에서도 남.

## 5. 차간 시간 (`openpilot/selfdrive/controls/lib/longitudinal_mpc_lib/long_mpc.py`)
| 모드 | 30km/h 이하 | 50km/h 이상 | 순정 |
|---|---|---|---|
| Relax | 1.6초 | 2.0초 | 1.45초 |
| Standard | 1.45초 | 1.6초 | 1.45초 |
| Aggressive | 1.0초 (정지 5m) | 1.45초 | 1.25초 (정지 6m) |

## 6. 온보딩·업데이트
- 약관 자동 동의, sunnylink 거절 고정·메뉴 숨김, 단위 km/h. **튜토리얼은 순정대로 보여 줌.**
- 인터넷 업데이트 확인을 못 해도 시작 (`hardwared.py`·`updated.py`). 가끔 와이파이로 업데이트.

## 7. 기본값 (`openpilot/system/manager/manager.py` `SANGW_DEFAULTS`)
- 버전 `8`. 차를 한 번 인식한 뒤 부팅 때 한 번 덮어씀. 그 뒤 화면에서 바꾼 값은 유지. 값을 고치면 버전을 올린다.
- openpilot 가감속 켬(**순정 긴급제동 AEB 꺼짐**), Relaxed, 속도 버튼 짧게 5·길게 1, 차선 변경 0.5초 + 사각지대 대기, SCC-V·LaneTurnDesire·조용 모드 켬, 자동 종료 3시간, NNLC 끔, 현대 튜닝 Dynamic(1.0에서 더 단순한 튜닝으로 바뀜).
- 실험 모드·DEC 항목은 1.0에서 설정이 없어져 뺌.
- 메뉴에서 숨김: 상시 감시·가속 페달 해제·영상/음성 녹화·km 단위 (`toggles.py`), 화면 장식 4개 (`visuals.py`).
- Custom ACC 토글은 주행 중에도 바꿀 수 있음 (`cruise.py`).

## 옮기지 않은 것 (타 보고 결정)
| 옛 수정 | 볼 것 |
|---|---|
| 끼어들기 인식 기준 0.4 / 0.3 (`radard.py`) | 끼어드는 차를 늦게 잡는지 |
| 느린 앞차에 일찍 감속 (`closing_boost.py`) | 고속도로에서 늦게 밟는지 |
| 정지선 2m 앞에 서기 (`stop_line_offset.py`) | 빨간불에 정지선을 몇 m 넘는지 |
| 속도 버튼 짧게/길게 교체 옵션 | 버림 — Custom ACC로 대체 |

## 9. 저장소·설치
- 작업 브랜치 `ioniq5-mod-1.0` (원격 `fork` = `swkimme/sunnypilot` + `swkimme/openpilot` 두 곳 push). `origin`은 공식 저장소.
- 기기는 `swkimme/openpilot`만 봄. 2026-12-28 푸시 완료, **기기 설치는 아직**.
- 설치: 설정 → 소프트웨어 → 제거(Uninstall) → 재부팅 후 "Custom Software"에 `installer.comma.ai/swkimme/ioniq5-mod-1.0`.
- 설치 직후 첫 부팅은 설정이 순정이어도 정상 — 우리 기본값(§7)은 차를 인식한 다음 부팅부터, openpilot 가감속은 그다음 차 연결 때 켜짐.
- 1.0은 새 AGNOS가 같이 깔려 첫 설치가 오래 걸림 — 전원·와이파이 유지.
- 되돌리기: 설치 주소를 `installer.comma.ai/swkimme/ioniq5-mod`(옛 브랜치)로 다시 설치.
- release 브랜치라 다시 빌드하지 않음 → C++ 수정(`params_keys.h`)은 안 먹고 파이썬만 적용.

## 확인할 것 (설치 후)
- [ ] 부팅, 튜토리얼 표시, sunnylink 팝업·메뉴 없음
- [ ] 설정 값(§7)과 숨긴 메뉴
- [ ] 운전자 감시 경고 시점·소리 크기, 졸음 경고
- [ ] 차간 거리, 속도 버튼 짧게 5·길게 1, 「Initial Max Speed」 값(순정 40)
- [ ] 위 「옮기지 않은 것」의 끼어들기·느린 앞차·정지선
