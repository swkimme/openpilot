# sangw 수정 사항 (아이오닉5용)

> 기준: `release-tizi` (sunnypilot v2026.002.002, 커밋 `6a17f75`) 위의 `ioniq5-mod` 브랜치.
> 코드에서 `[sangw 수정]` 주석이 달린 곳이 전부 이 문서의 항목이야. 기기에 이미 저장된 설정값이 있으면 기본값보다 그 값이 우선이야.
> 2026-10-17 기기 설치·부팅 성공(`9751725`). 주행 동작은 아직 미확인 — 타 보고 확인할 것.

## 1. 속도 버튼 짧게/길게 동작 교체 (신규 옵션)
- 짧게 누르면 5씩(5의 배수로 맞춤), 길게 누르면 1씩. 켜짐/꺼짐은 MADS 설정의 "Swap Short/Long Press Set Speed".
- 파일: `sunnypilot/selfdrive/car/cruise_ext.py` (`swap_press_increments`), `selfdrive/ui/sunnypilot/layouts/settings/steering_sub_layouts/mads_settings.py`, `common/params_keys.h` (`SwapCruiseButtonIncrements`, 기본 꺼짐), 테스트 `sunnypilot/selfdrive/car/tests/test_custom_cruise.py`.
- 적용 조건: openpilot이 설정 속도를 직접 관리할 때(종방향 제어 켬)만 작동. 순정 크루즈 모드에서는 효과 없음.
- Custom ACC 증가폭과 같이 켜면 정해 둔 짧게/길게 값이 서로 바뀜.
- **새 설정 키라 미리 빌드된 params 라이브러리(`params_pyx.so`)엔 없음.** 없는 키를 읽으면 예외 → UI가 죽어 부팅 화면에서 멈춤(2026-10-17 실제 발생). 그래서 키가 없으면 UI는 토글을 숨기고 크루즈 코드는 꺼짐으로 처리. 다시 빌드해야 토글이 보임.

## 2. 운전자 모니터링 완화 (`selfdrive/monitoring/policy.py`)
| 항목 | 원래 | 지금 |
|---|---|---|
| 앞을 보라는 경고 1/2/3단계 시간 (`_VISION_POLICY_ALERT_*_TIMEOUT`) | 3 / 5 / 11초 | 10 / 20 / 30초 |
| 폰 감지 기준 (`_PHONE_THRESH`) | 0.5 | 1.1 = 끔 (2026-12-06, 0.8로도 폰만 들면 울림. 고개·눈 감지는 그대로) |
| 고개 위아래 (`_POSE_PITCH_THRESHOLD` / `_SLACK`) | 0.3133 / 0.3237 | 0.36 / 0.372 |
| 고개 좌우 (`_POSE_YAW_THRESHOLD` / `_SLACK`) | 0.4020 / 0.5042 | 0.462 / 0.58 |

- 앞을 **1.5초 계속** 보면 게이지를 바로 꽉 채움(2026-12-06, 처음 4초 → 같은 날 1.5초, `_ATTENTIVE_FULL_RESET_TIME`). 원래는 서서히 참(20초 가까이 딴 데 본 뒤엔 약 8.5초). 중간에 한 번이라도 딴 데 보면 1.5초를 다시 셈. 3단계 뒤엔 해당 없음. 전체 회복 속도는 안 올림 — 1.5초라 폰을 보다 잠깐 앞을 봐도 풀림. 끄려면 값을 999로.
- **위험:** 3단계(해제)가 30초라 고속에서 약 800m 이상 앞을 안 봐도 해제되지 않음. 폰 감지와 고개 각도를 완화한 만큼 실제 주의 분산도 늦게 잡힘. 필요하면 3단계를 11초 근처로 되돌릴 것.

## 3. 경고음 볼륨 (`selfdrive/ui/soundd.py`)
- "앞을 보세요" (`promptDistracted`): 0.5배.
- 운전자 모니터링 3단계 `DISENGAGE IMMEDIATELY` (부제가 `Driver Distracted`/`Driver Unresponsive`일 때만): 0.7배. 충돌 경고 등 다른 `warningImmediate`는 그대로.
- 영어 알림 문구 비교에 의존하므로 문구가 바뀌면 이 조건이 안 맞음.

## 4. 앞차 끼어들기 (`selfdrive/controls/radard.py`)
- 앞차 인식 확률 기준 `LEAD_PROB_MIN`: 0.5 → 0.4. 끼어드는 차를 더 일찍 앞차로 잡음. 대신 오인식 감속이 늘 수 있음.
- 2초 뒤 앞차(`leadTwo`, 모델이 2초 뒤 내 앞에 있을 거라고 보는 차 = 끼어들 것 같은 차) 기준 `LEAD_TWO_PROB_MIN`: 0.4 → 0.3 (2026-11-08). 끼어든 차가 화면에 늦게 뜸 → 표시·감속을 조금 더 일찍. 지금 앞차(`leadOne`) 기준은 0.4 그대로. 레이더 없이 카메라만이라 모델 확률이 늦게 오르면 이걸로도 못 당김. 옆 차선 차에 괜히 밟는 일이 늘면 0.4로 되돌림.

## 5. 감속 거동 (`selfdrive/controls/lib/longitudinal_mpc_lib/long_mpc.py`)
- 차간 시간(`get_T_FOLLOW`)을 속도에 따라(2026-10-18): **30km/h 이하만 가깝게, 30~50km/h에서 비례로 넘어가고 50km/h 이상은 먼 값.** 30km/h에서 딱 끊으면 목표 거리가 갑자기 몇 m 바뀌어 그 속도 근처에서 꿀렁거려서 20km/h 폭으로 넘김. 원래는 고정(Relax 1.75 · Standard 1.45 · Aggressive 1.25초). 정지 거리 6m(`STOP_DISTANCE`)는 미리 빌드된 솔버에 들어 있어 못 바꿈.

  | 모드 | 30km/h 이하 | 50km/h 이상 | 거리 30 / 50 / 100km/h |
  |---|---|---|---|
  | Relax | 1.6초 | 2.0초 | 약 19 / 34 / 62m |
  | Standard | 1.45초 | 1.6초 | 약 18 / 28 / 50m |
  | Aggressive | 1.0초 | 1.45초 | 약 13 / 26 / 46m (정지 5m) |
- Aggressive 저속 더 붙기(2026-12-06): 30km/h 이하 1.25 → 1.0초 + 앞차 위치를 1m 밀어 정지 거리 6 → 5m(30~50km/h에서 0으로, `AGGRESSIVE_CLOSER_V`). 거리 정지 / 10 / 20 / 30km/h: 6 / 9.5 / 13 / 16m → 5 / 8 / 11 / 13m. 실험 모드 + DEC가 모델(e2e) 쪽으로 넘어가면 둘 중 더 밟는 값을 써서 이 설정보다 멀리 설 수 있음(저속 정체에서 얼마나 그런지는 미확인). 되돌리려면 `[1.25, 1.45]`·`[0.0, 0.0]`.
- 앞차에 빠르게 다가갈 때만 차간 시간을 잠깐 더함(2026-11-07, `selfdrive/controls/lib/closing_boost.py`). 고속도로에서 느린 앞차에 "갑자기 확 가까워지는" 느낌 때문. 다가가는 속도 5→30km/h에 0→0.6초, 내 속도 50km/h 이하 끔·70km/h부터 전부. 같은 속도로 따라갈 땐 0이라 평소 거리는 그대로. 감속 시작 거리(Relax): 100→80km/h 117→127m, 110→80km/h 155→173m, 100→60km/h 160→177m. 이 차는 앞차를 카메라로만 잡는 걸로 보여서(`hyundai_canfd_generated`에 레이더 정의 없음) 그 거리에서 앞차를 못 잡으면 효과가 줄어듦 — 카메라 인식 거리는 미확인. 카메라 속도 잡음 ±2m/s면 따라갈 때 최대 약 2m 늘어남. MPC 솔버는 PC에서 못 돌려 실제 감속은 타 봐야 앎. 끄려면 `BOOST_V`를 `[0.0, 0.0]`으로.
- `COMFORT_BRAKE`: 2.2로 바꿨다가 **2.5로 되돌림**(2026-10-18). 이 값은 MPC 솔버(`c_generated_code`, 미리 빌드된 C)에도 들어가는데 기기는 다시 빌드하지 않음 → 파이썬 쪽(앞차 정지거리)만 2.2가 돼서 목표 거리가 v²×(1/4.4−1/5)만큼 줄었음. 100km/h에서 약 21m(0.75초) 더 붙음 → Relax인데 1.2초까지 접근한 원인. 바꾸려면 솔버를 다시 생성·빌드해야 함.

## 6. 온보딩 건너뛰기
- 튜토리얼(트레이닝 가이드): 완료로 처리.
- 약관 동의 (`HasAcceptedTerms`, `HasAcceptedTermsSP`): 자동 저장.
- sunnylink: 사용 안 함으로 고정 (`SunnylinkEnabled=False`, 거절 기록). 설정 메뉴에서도 숨김(`selfdrive/ui/sunnypilot/layouts/settings/settings.py`).
- 첫 시작 sunnylink 동의 팝업: 거절 기록을 비동기로 써서 바로 다음 줄이 못 읽고 팝업이 떴던 것 → `block=True`로 씀(2026-10-18).
- 단위 km/h(`IsMetric`): 아직 정한 적 없을 때만 켬. 설정에서 바꾼 값은 유지. 미리 빌드된 라이브러리에선 `params_keys.h` 기본값이 안 먹어서 온보딩 코드(파이썬)에서 씀.
- 인터넷 업데이트 확인 차단 끔(2026-11-03): 원래 업데이트 확인 실패가 이어진 채 주행 시간·횟수가 쌓이면 "Connect to internet to check for update"가 뜨고 시작을 막음 → `system/hardware/hardwared.py` 시작 조건 `up_to_date`를 항상 True, `system/updated/updated.py`에서 그 경고(`Offroad_ConnectivityNeeded`·`…Prompt`)를 안 띄움. 업데이트 확인 자체는 그대로(인터넷 되면 받음). 안전 수정을 놓칠 수 있으니 가끔 와이파이로 업데이트.
- 파일: `selfdrive/ui/layouts/onboarding.py`(comma 3X), `selfdrive/ui/mici/layouts/onboarding.py`(mici).

## 7. 기본값 변경 (`system/manager/manager.py` `SANGW_DEFAULTS`, `common/params_keys.h`)
- 실제로 적용하는 곳은 `manager.py`의 `SANGW_DEFAULTS`. 미리 빌드된 라이브러리에선 `params_keys.h` 기본값이 안 먹고(2026-10-17 QuietMode·실험 모드가 꺼진 채 설치됨), 부팅 때 옛 기본값이 먼저 써지기 때문.
- 부팅 때 `SANGW_DEFAULTS_VERSION`이 `/data/sangw_defaults_version`과 다르면 표 값을 한 번 덮어씀 → 그 뒤 설정 화면에서 바꾼 값은 유지. 값을 고치면 두 파일을 같이 고치고 VERSION을 올릴 것.
- **차를 한 번 인식한 뒤에만 씀.** 차 정보(`CarParamsPersistent`)가 없으면 UI가 차 따라 다른 설정(종방향·실험 모드·DEC·NNLC·SCC-V·Custom ACC)을 지움. 그래서 새로 설치하면 첫 시동 → 재부팅(다음 시동)부터 적용, 종방향은 그다음 차 연결 때 켜짐.
| 설정 | 원래 | 지금 |
|---|---|---|
| `ExperimentalMode` / `ExperimentalModeConfirmed` | 꺼짐 | 켜짐 (확인 팝업 생략) |
| `AlphaLongitudinalEnabled` (openpilot 종방향 제어) | 꺼짐 | 켜짐 |
| `AutoLaneChangeTimer` | 0 (Nudge) | 2 (0.5초 타이머, 2026-10-18에 1초 → 0.5초) |
| `AutoLaneChangeBsmDelay` | 꺼짐 | 켜짐 |
| `NeuralNetworkLateralControl` (NNLC) | 꺼짐 | **꺼짐** — 켜 봤더니 저속에서 핸들을 좌우로 흔들어 끔(2026-10-18). Steering 화면 NNLC 아래 노란 경고 문구 |
| `QuietMode` | 꺼짐 | 켜짐 |
| `MaxTimeOffroad` | 1800분 (30h) | 180분 (3h) |
| `SmartCruiseControlVision` | 꺼짐 | 켜짐 (`SmartCruiseControlMap`은 꺼짐 그대로) |
| `HyundaiLongitudinalTuning` | 0 (Off) | 1 (Dynamic) |
| `DynamicExperimentalControl` (DEC) | 꺼짐 | 켜짐 |
| `LaneTurnDesire` | 꺼짐 | 켜짐 (속도 기준 `LaneTurnValue` 19 mph 그대로) |
| `CustomAccIncrementsEnabled` / 짧게 / 길게 | 꺼짐 / 1 / 5 | 켜짐 / 5 / 1 (속도 버튼 짧게 5씩, 길게 1씩 — §1 대신 기존 설정 사용) |
| `LongitudinalPersonality` | Standard | Relaxed (핸들 거리 버튼으로 바꾸면 그 값 유지) |
| `AlwaysOnDM` / `DisengageOnAccelerator` / `RecordFront` / `RecordAudio` | 꺼짐 | 꺼짐 고정 + 토글 화면에서 숨김(`selfdrive/ui/layouts/settings/toggles.py`, comma 3X 화면만) |
| `IsMetric` | 없음 | km/h 고정 + Toggles에서 숨김 |
| `RainbowMode` / `ShowTurnSignals` / `RocketFuel`(가속 막대) / `HideVEgoUI`(속도계 숨김) | 꺼짐 | 꺼짐 고정(속도계는 보임) + Visuals에서 숨김(`selfdrive/ui/sunnypilot/layouts/settings/visuals.py`) |

메모:
- **종방향 제어를 켜면 차의 전방 충돌 방지(FCA/AEB)가 꺼짐.** openpilot이 차 ADAS ECU(0x7d0)를 진단 명령으로 끄고 계기판에 AEB 꺼짐 아이콘을 띄움(opendbc `hyundai/interface.py`·`hyundaicanfd.py`). 대신 openpilot 감속은 최대 −3.5m/s²(차 AEB는 약 −9~10), 못 멈출 것 같으면 "BRAKE!" 경고만(더 세게 밟지 않음). openpilot을 안 켜고 직접 운전할 땐 자동 감속 없음. 알고 켜 둠(2026-10-18). 끄려면 Developer에서 longitudinal alpha 끄고 ICBM 켜기.
- Custom ACC 토글은 주행 중에도 바꿀 수 있게 풂(`selfdrive/ui/sunnypilot/layouts/settings/cruise.py`, 원래 시동 꺼짐에서만). 크루즈 쪽이 0.1초마다 다시 읽어 바로 반영 — 운전 중에 바꾸면 버튼 한 번에 오르는 폭이 즉시 달라짐.
- 종방향 제어(`AlphaLongitudinalEnabled`)는 설정 → Developer → "sunnypilot Longitudinal Control (Alpha)". 이게 꺼져 있으면 실험 모드(`ExperimentalMode`)가 켜지지 않고 부팅 때 지워짐.
- NNLC는 차를 한 번 인식해야 화면 토글이 눌림. 코드는 차량 시작 시 기본값을 읽음.
- 사각지대 지연은 차에 사각지대 경고 장치(BCW)가 있을 때만 효과.
- DEC가 켜져 있으면 실험 모드 초기 크루즈 속도가 105가 아니라 일반 모드 값(40)으로 시작.
- ICBM은 종방향 제어가 켜져 있으면 코드가 설정을 지워서 쓸 수 없음.

## 8. 되돌리는 법
- 항목별: 위 표의 "원래" 값으로 `params_keys.h`를 되돌리거나, 해당 `[sangw 수정]` 주석 구간만 지움.
- 전부: `git diff 6a17f75` 로 변경을 확인하고 `git checkout release-tizi`.

## 9. 저장소
- 작업 브랜치: `ioniq5-mod` (포크 `swkimme/sunnypilot`, 원격 이름 `fork`). `origin`은 sunnypilot 공식 저장소라 푸시 불가.
- 설치용 사본: 같은 브랜치를 `swkimme/openpilot`에도 둠. `installer.comma.ai/<사용자>/<브랜치>`는 `<사용자>/openpilot` 저장소만 찾기 때문.
- 고친 뒤엔 두 곳 다 푸시. **기기는 `swkimme/openpilot`만 봄** — 여기 빠뜨리면 기기에서 업데이트 확인해도 "up to date"(2026-11-03에 겪음):
  ```
  git push fork ioniq5-mod
  git push https://github.com/swkimme/openpilot.git ioniq5-mod
  ```
  이 PC는 `remote.fork.pushurl`에 두 주소를 다 넣어 둬서 `git push fork ioniq5-mod` 한 번이면 둘 다 감.

## 10. 기기에 설치
1. 기기 설정 → 소프트웨어 → 제거(Uninstall).
2. 재부팅 후 "Custom Software" → `installer.comma.ai/swkimme/ioniq5-mod` 입력 → 설치 끝날 때까지 대기.
3. 첫 시동 후 확인: 온보딩 생략, 속도 버튼 교체, 경고 민감도, 아래 「주의」의 기본값.

SSH로 바꾸는 법(설치 화면 없이): 설정 → 개발자 → SSH 켜고 GitHub 사용자 `swkimme` 등록 →
```
ssh comma@<기기IP>
cd /data/openpilot
git remote set-url origin https://github.com/swkimme/openpilot.git   # 업데이트는 origin만 봄 — 설치기와 같은 저장소
git fetch origin ioniq5-mod && git checkout -B ioniq5-mod origin/ioniq5-mod
sudo reboot
```

**주의 — 미리 빌드된 라이브러리.** release 브랜치라 `.so`와 `prebuilt` 파일이 들어 있어 기기가 다시 빌드하지 않음. 그래서 C++ 수정(`params_keys.h`)은 안 먹음 → 기본값은 `manager.py`(§7), 새 설정 키는 만들지 않거나 없을 때를 대비(§1). 파이썬 수정은 그대로 적용됨.

## 11. 확인 체크리스트
업데이트·재설치 뒤 이 순서로 확인. 안 맞는 게 있으면 해당 절을 볼 것. 1·2·4·6·8~10 확인(2026-10-18). 3·5·11은 0.5초·메뉴 숨김 추가로 다시 확인, 7 남음.

1. [x] **버전** — Software에 브랜치 `ioniq5-mod`, 최신 커밋인지.
2. [x] **첫 화면** — 온보딩·약관·sunnylink 팝업 없음, 설정 사이드바에 sunnylink 메뉴 없음 (§6).
3. [ ] **Toggles** — Experimental Mode 켜짐, Driving Personality = Relaxed, 속도가 km/h, Use Metric System·Always-On Driver Monitoring·Disengage on Accelerator Pedal·Record and Upload Driver Camera·Record and Upload Microphone Audio 안 보임 (§7).
4. [x] **Developer** — sunnypilot Longitudinal Control (Alpha) 켜짐. 계기판 AEB 꺼짐 아이콘이 뜨는 게 정상 → 직접 운전할 때도 차 긴급제동 없음 (§7 메모).
5. [ ] **Steering** — NNLC 꺼짐(노란 경고 문구 보임), 차선 변경 타이머 0.5초, 사각지대 지연 켜짐 (§7).
6. [x] **Cruise** — Custom ACC 켜짐(짧게 5 · 길게 1), DEC 켜짐, SCC-V 켜짐 (§7).
7. [ ] **Vehicle · Models · Device · Visuals** — Enable Tesla Rainbow Mode·Display Turn Signals·Real-time Acceleration Bar·Speedometer: Hide from Onroad Screen 안 보임, HyundaiLongitudinalTuning = Dynamic, LaneTurnDesire 켜짐, QuietMode 켜짐, Max Time Offroad 3시간 (§7).
8. [x] **주행: 속도 버튼** — 짧게 누르면 5씩, 길게 누르면 1씩 (§7).
9. [ ] **주행: 차간 거리** — Relax 정속에서 30km/h 이하 약 1.6초(약 19m), 50km/h 이상 약 2초(100km/h 약 62m), 따라잡을 때도 1.2초까지 안 붙음 (§5).
10. [x] **주행: 운전자 모니터링** — 앞을 보라는 경고가 늦게(10·20·30초), 경고음이 작게 (§2·§3).
11. [ ] **주행: 차선 변경** — 깜빡이 켜고 0.5초 뒤 자동 변경, 옆 차 있으면 기다림 (§7).
12. [ ] **주행: 정지선** — 실험 모드로 빨간불에 설 때 예전보다 약 2m 덜 가서 정지선 뒤에 섬, 끝에 툭 서지 않음, 선 뒤에서 기어가지 않음, 초록불에 바로 출발, 서행 중 혼자 서지 않음 (§13).
13. [ ] **주행: 고속도로 앞차 접근** — 느린 앞차에 다가갈 때 예전보다 일찍 부드럽게 감속, 같은 속도로 따라갈 때 거리는 그대로·꿀렁임 없음 (§5).
14. [ ] **주행: 끼어들기** — 옆 차가 깜빡이 켜고 들어올 때 화면 표시·감속이 예전보다 빠름, 옆 차선 차가 그냥 지나갈 때 괜히 밟지 않음 (§4).
15. [ ] **주행: Aggressive 저속** — 정체에서 예전보다 앞차에 붙어 따라가고 약 5m에서 섬, 급정거·꿀렁임 없음, 30~50km/h 오갈 때 괜찮은지 (§5).

## 12. 당근파일럿으로 옮길 때 (검토 2026-10-18)
비교 대상: `ajouatom/openpilot` `carrot` 브랜치(커밋 `62d0043`, 2026-09-19). 결론: 대부분 옮길 수 있음. 실제로 고칠 코드는 4곳(운전자 모니터링·경고음·온보딩·기본값 덮어쓰기), 나머지는 당근 설정으로 해결.

- 구조: 0.9.x 기반, 파이썬 UI, 미리 빌드된 브랜치(`prebuilt`) → C++ 기본값이 안 먹는 문제 같음 → `manager.py` 기본값 덮어쓰기 방식(§7) 그대로 씀. 저장소에선 코드가 `openpilot/` 아래 한 단계 더 들어가 있고, 기기 OS(AGNOS)는 당근 전용 버전을 씀.

| 우리 수정 | 당근에서 | 방법 |
|---|---|---|
| 차간 시간 속도별 (§5) | 설정에 있음: 모드별 `TFollowGap1~4`(기본 1.1·1.2·1.4·1.6초), 속도 배율 `SpeedTFFactor`, 감속 중 늘리기 `TFollowDecelBoost` | 설정값으로 맞춤 |
| 운전자 모니터링 완화 (§2) | `openpilot/selfdrive/monitoring/policy.py` 원래 값 그대로 | 같은 자리 수정 |
| 경고음 볼륨 (§3) | 전체 볼륨 `SoundVolumeAdjust`만 있음 | `soundd.py`에 다시 적용 |
| 속도 버튼 짧게 5·길게 1 | `CruiseSpeedUnit`·`CruiseSpeedUnitBasic`·`CruiseButtonMode` | 설정으로 (동작 확인 필요) |
| 차선 변경 0.5초 | `LaneChangeDelay`·`LaneChangeNeedTorque`·`LaneChangeBsd` | 설정으로 |
| 온보딩 건너뛰기 (§6) | `onboarding.py` 있음, sunnylink 없음 | 약관 부분만 |
| 메뉴 숨김 | Toggles 화면 구조 다름, Visuals 없음 | 다시 짬 |
| 기본값 덮어쓰기 (§7) | `system/manager/manager.py` 기본값 루프 같은 구조 | 그대로 (키 이름은 당근 것으로) |
| NNLC·SCC-M·ICBM | sunnypilot 전용 | 해당 없음 |
| `COMFORT_BRAKE` | 2.5 그대로 | 안 건드림 (§5 교훈) |

주의:
- **AEB 문제는 그대로.** HDA2에서 openpilot 종방향이면 당근도 ADAS ECU를 끔. 18핀 하네스 배선 개조로 레이더를 살리는 방식이 있음(당근 가이드 「HDA2 차량의 배선 개조」) — 갈아타는 이유가 AEB면 이것부터 확인.
- 설정 대부분을 폰 앱(CarrotMan)이나 웹으로 바꿈 → 코드 수정이 sunnypilot보다 적음.
- 한국 내비 연동(APN, 과속카메라·방지턱 감속)은 CarrotMan 필요.

## 13. 정지선 오프셋 (2026-11-06, 11-07 수정)
- 문제: 실험 모드(e2e)에서 빨간불에 **정지선을 약 3m 넘어서** 서고 그대로 서 있음. 실험 모드는 정지선을 따로 찾지 않고 모델이 낸 감속(`modelV2.action.desiredAcceleration`)을 그대로 씀 → 모델이 배운 습관이라 차 길이 설정 같은 건 없음.
- 고친 것: `selfdrive/controls/lib/stop_line_offset.py`(새 파일), `longitudinal_planner.py`에서 호출. 모델 계획이 '정지'로 0.5초 이어지면 그 정지 지점 − **2.0m**(`STOP_LINE_OFFSET`)를 주행거리 기준으로 고정. 그 지점까지 감속 −0.6·v²/남은거리로 밟음. 이 값이 0.8m/s²를 넘으면 섞기 시작해 1.4부터 전부 적용, 한 번 시작하면 그 정지가 끝날 때까지 유지. **더 밟는 쪽으로만** 바꿈(오프셋 때문에 더 밟는 건 −2.5m/s²까지).
- 부드럽게 서기: 정지 단계(`longcontrol.py`)는 그 순간의 브레이크 값을 물고 더 밟아서, 끝까지 같은 세기로 밟으면 툭 섬. 그래서 계수를 0.5(같은 세기)보다 큰 0.6으로 해서 끝으로 갈수록 감속을 줄이고(`SOFT_STOP_K`), 0.3m/s로 목표에 닿게 맞춤. 높이면 끝은 더 부드럽고 처음이 세짐. 정지 단계로 넘기는 속도도 0.3 → 0.15m/s로 낮춤(11-08) — 정지 단계는 넘겨받은 뒤 초당 0.4씩 더 밟아서 빨리 넘길수록 멈추는 순간이 셈. 단, 모델 자체 `shouldStop`(0.3m/s 미만 + 모델이 안 가려 할 때)이 먼저 켜지면 그 경우는 예전과 같음.
- 선 뒤에 선 뒤엔 `shouldStop`을 계속 켜서 붙잡아 둠 — 안 그러면 모델이 남은 거리를 기어가려 함. 모델 계획 끝 속도가 1m/s를 넘으면(초록불·계속 가려 함) 바로 풀림.
- 안 켜지는 경우(모델대로): 처음 잡을 때 속도가 7km/h 이하·80km/h 이상, 목표까지 2m 안, 잡으려면 −2.5m/s²보다 세게 밟아야 할 때, 앞차가 목표 지점 + 15m 안(`radarState.leadOne` — 이름과 달리 이 차는 카메라로 잡은 앞차로 보임, §5).
- 이력: `b8cd561`(3m)은 한순간 정지 계획으로도 잡혀 서행 중 혼자 서고 안 풀렸음 → `0efd51a`(2.5m)에서 수정. 타 보니 조금 일찍 서고 끝이 급함(11-07) → `08051fc`. 끝을 조금만 더 부드럽게(11-08) → 지금 값.
- 가상 주행(실제 모델 값 아님, 모델을 가정해 흉내 낸 것): 30~70km/h 모델 정지점 기준 −1.7~−2.1m(`0efd51a`는 −2.6m), 모델 거리 잡음 ±1m면 −2.2~−3.2m. 멈추는 순간 감속 −1.1(`0efd51a`) → −0.5~−0.6(`08051fc`) → −0.33~−0.41(지금, 오프셋 없는 모델 흉내는 −1.5). 앞차 뒤에 서는 정지는 이 코드를 안 거쳐서 그대로. 대신 중간 감속이 빠른 정지에서 −1.4 → −1.6으로 조금 세지고 정지 시간이 약 2초 늘어남. 급한 정지(60m 앞에서 61km/h)는 오프셋 없이 모델대로. 정지 유지 → 초록불 출발, 계획 끝 2m/s 서행에서 안 섬 확인.
- 조정: 아직 넘으면 `STOP_LINE_OFFSET`을 0.5m씩 올림, 너무 일찍 서면 내림. 끄려면 0으로.
