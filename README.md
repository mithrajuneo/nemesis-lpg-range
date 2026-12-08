K8 LPG 주행가능거리 계산기 (NEMESIS 패키지)

<img src="widget.png" width="480">
<img src="app.png" width="480">

한국어 | English

LPG 차량은 계기판에 주행가능거리와 연비가 나오지 않습니다. 이 패키지는 주유 기록과 계기판 누적거리(odo)로 남은 거리를 직접 계산해서, 헤드유닛 화면 구석(CarPlay 위 포함)에 작은 위젯으로 보여줍니다.

충전 후 : 50.0km   / 12V : 90%
주행가능 : 432km   / 연비 : 9.4km/L

연료 센서 값으로 만든 "추정" 거리가 아니라, 내가 넣은 주유량과 실제로 달린 거리로 계산합니다.

동작 원리
항목	계산 방법
사용 가능 용량	탱크 용량 × 충전 한도. 예) 64L × 80% = 51.2L (설정에서 입력)
연비	가득충전 버튼을 누르고 주유량을 넣을 때마다 총 주행거리 ÷ 총 주유량으로 누적 갱신
첫 실측 전 연비	임시값 7.8km/L (위젯에 노란색으로 표시)
잔량	사용 가능 용량 − (가득충전 이후 거리 ÷ 연비)
주행가능거리	잔량 × 연비
거리	계기판 누적거리(odo) 증가분. odo를 못 읽을 때만 속도 적분
첫 번째 가득충전은 기준점만 잡습니다. 연비는 두 번째 가득충전부터 계산됩니다.
부분 주유(만 원어치 주유 등)는 지원하지 않습니다. 가득 주유한 구간만 계산해야 정확하기 때문입니다.
연료 센서(fuelLv)는 LPG 탱크 안에서 출렁여서 값이 튀므로 화면에 값만 보여주고 계산에는 쓰지 않습니다.
3/4 · 2/4 · 1/4 버튼은 잔량 기준점만 다시 잡습니다. 연비에는 반영하지 않습니다.
5km/h를 넘는 주행 중에는 버튼이 동작하지 않습니다.
기어가 P로 바뀌면 주행을 마감하고 요약 카드(거리, 시간, 추정 소모량)를 보여줍니다.
주요 기능
위젯: 위치(X/Y px), 글자 크기, 배경 투명도(불투명/반투명/투명)를 설정에서 조절
연비 색상: 9km/L 이상 초록, 6 이하 빨강, 첫 실측 전 노랑 / 주행가능거리 100km 이하 빨강
최근 5회 구간 연비 그래프와 평균
과거 주유 기록 추가: 주유 앱 등에서 옮겨 적기 (날짜, 구간 거리, 주유량)
가득충전 기준 직접 입력: 버튼을 못 눌렀을 때 날짜, 그때 odo, 주유량으로 기준 설정
충전 후 거리 맞추기
12V 배터리 잔량 표시 (com.hkmc.micom.system의 mBatterySoc)
앱을 지웠다 다시 설치해도 데이터 유지 (/data/local/tmp/rangeleft-keep/keep.properties)
설치 방법
USB를 FAT32로 준비하고, 릴리스의 range-left-usb-<버전>-test.zip을 USB 맨 위에 풉니다. (NEMESIS.data 파일과 packages 폴더가 보여야 합니다)
헤드유닛에 꽂으면 NEMESIS가 설치합니다.
설치 또는 업데이트 후에는 반드시 헤드유닛을 재부팅하세요. 수집 서비스(root)가 부팅 때 한 번만 시작됩니다. 재부팅 전에는 /dev/rangeleft가 없어서 값이 들어오지 않습니다.
처음 실행하면 설정 창이 뜹니다. 탱크 용량과 충전 한도를 입력하세요.
주유 후 정차 상태에서 가득충전 버튼 → 주유량(L) 입력.

숫자 입력은 키보드 없이 +10 +1 +0.1 / -10 -1 -0.1 버튼으로 합니다.

구성
NEMESIS.data            패키지 메타데이터 (v1.1)
app/RangeLeft.apk       위젯과 설정 화면
svc/collector.sh        root 수집 서비스 시작 스크립트
lib/collector.jar       차량 서비스에서 값을 읽는 수집기 (app_process)
scripts/                postinstall / preuninstall

수집기는 부팅 후 1초마다 /dev/rangeleft/speed.txt(메모리 파일시스템)에 한 줄을 씁니다.

seq kmh fuel=.. range=.. fuelLv=.. odo=.. bcmOdo=.. batSoc=.. pgsP=.. ...

앱은 이 파일을 읽어서 계산하고, 계산 상태는 버튼을 누를 때와 일정 거리 주행 후에만 저장합니다 (저장소 쓰기 최소화).

보안 / 프라이버시
앱 권한은 RECEIVE_BOOT_COMPLETED, SYSTEM_ALERT_WINDOW 두 가지뿐입니다. 인터넷 권한이 없습니다.
수집기는 순정 차량 서비스에서 값을 읽기만 하고 아무 설정도 바꾸지 않습니다.
수집기와 앱은 NEMESIS 구조상 root로 실행됩니다. 설치 전에 소스를 확인하세요.
저장 파일은 앱 삭제 후에도 남도록 /data/local/tmp에 둡니다. 지우려면 직접 삭제해야 합니다.
확인된 환경
기아 K8 2023 LPG (3.5 LPi), NEMESIS 1.16.9 + HMG-API, 무선 CarPlay
다른 차종이나 헤드유닛은 확인하지 못했습니다. 순정 서비스 이름과 값이 다르면 동작하지 않을 수 있습니다.
이 값은 추정치입니다. 계기판 경고등과 실제 연료 상태를 우선하세요. 이 앱을 믿고 운행하다 연료가 떨어지는 문제에 대해 책임지지 않습니다.
알려진 한계
속도 값이 계기판 속도보다 크게 읽히는 경우가 있어, odo를 못 읽는 상황에서는 거리가 부풀려질 수 있습니다. 정상 상태에서는 odo 증가분을 사용하므로 영향이 없습니다.
연비는 누적 평균이라 고속도로와 시내 주행이 섞이면 둘의 중간값이 나옵니다. 시내 위주로 타면 남은 거리가 후하게 보일 수 있습니다.
12V 배터리 값(mBatterySoc)은 순정 서비스 값이며, 다른 앱의 표시와 몇 % 차이가 날 수 있습니다.
문제 해결
증상	확인
값이 - 또는 "읽기 실패"	설치 후 재부팅했는지. cat /dev/rangeleft/speed.txt 로 한 줄이 나오는지
거리가 쌓이지 않음	앱 하단 차량값 줄이 거리=누적거리인지 (속도적분이면 odo를 못 읽는 중)
수집 로그	cat /data/local/tmp/rangeleft/collector.log
재설치 후 기록 유실	/data/local/tmp/rangeleft-keep/keep.properties 존재와 권한(666) 확인

헤드유닛 쉘에는 tail 명령이 없습니다. cat을 쓰세요.

라이선스 / 면책

개인 용도로 만든 시험판입니다. 차량 개조(NEMESIS 사용)로 인한 보증이나 문제는 사용자 책임입니다.

## 개발 방식

이 프로젝트의 코드와 문서는 AI(Anthropic의 Claude)의 도움을 받아 작성했고, 제가 실제 차량(K8 2023 LPG)에서 직접 설치해 테스트하며 수정했습니다.
계산 로직에는 단위 테스트가 있지만, 차량 서비스에서 값을 읽는 부분과 위젯 화면은 실차에서만 확인했습니다.
root 권한으로 실행되는 패키지이니 설치 전에 코드를 직접 확인하시길 권합니다.

<a id="english"></a>

K8 LPG Range Calculator (NEMESIS package)

한국어 | English

LPG cars do not show remaining range or fuel economy on the instrument cluster. This package calculates both from your fill-ups and the cluster odometer (odo), and shows them in a small overlay widget on the head unit (on top of CarPlay as well).

Since fill : 50.0km   / 12V : 90%
Range      : 432km    / Economy : 9.4km/L

(The widget itself is displayed in Korean: 충전 후 / 주행가능 / 연비.)

This is not an "estimate" from the fuel sensor. It is calculated from the liters you enter and the distance you actually drove.

How it works
Item	Calculation
Usable capacity	Tank size × fill limit. e.g. 64 L × 80% = 51.2 L (set in the settings)
Economy	Updated cumulatively as total km ÷ total liters every time you press the full-fill button and enter the liters
Economy before the first measurement	Temporary value 7.8 km/L (shown in yellow on the widget)
Remaining fuel	Usable capacity − (distance since the last full fill ÷ economy)
Range	Remaining fuel × economy
Distance	Increase of the cluster odometer (odo). Speed integration is used only while odo is unavailable
The first full fill only sets a baseline. Economy is calculated from the second full fill on.
Partial fills (e.g. topping up a fixed amount of money) are not supported. Only full-tank intervals give an accurate result.
The fuel level sensor (fuelLv) jumps around because LPG sloshes in the tank, so it is only displayed and never used in the calculation.
The 3/4 · 2/4 · 1/4 buttons only re-anchor the remaining-fuel baseline. They do not affect economy.
Buttons are ignored while driving above 5 km/h.
When the gear changes to P, the trip is closed and a summary card (distance, time, estimated consumption) is shown.
Features
Widget position (X/Y px), font size and background transparency (opaque / translucent / transparent) are adjustable in the settings
Economy color: green at 9 km/L or more, red at 6 or less, yellow before the first measurement / range turns red at 100 km or less
Graph of the last 5 per-fill economy values with their average
Add past fills: copy them from a fuel-log app (date, distance, liters)
Manual baseline: if you missed the button, enter the date, the odometer at that time and the liters
Adjust distance since the last fill
12V battery level (mBatterySoc from com.hkmc.micom.system)
Data survives uninstall/reinstall (/data/local/tmp/rangeleft-keep/keep.properties)
Installation
Prepare a FAT32 USB drive and extract the release range-left-usb-<version>.zip to its root. (You should see the NEMESIS.data file and the packages folder at the top level.)
Plug it into the head unit and NEMESIS installs the package.
Always reboot the head unit after installing or updating. The root collector service starts only once at boot. Before a reboot /dev/rangeleft does not exist and no values come in.
On first launch a settings dialog opens. Enter the tank size and the fill limit.
After refueling, while stopped, press 가득충전 (full fill) and enter the liters.

Numbers are entered without a keyboard, using +10 +1 +0.1 / -10 -1 -0.1 buttons.

Layout
NEMESIS.data            package metadata (v1.1)
app/RangeLeft.apk       widget and settings screen
svc/collector.sh        starts the root collector service
lib/collector.jar       collector that reads vehicle values (app_process)
scripts/                postinstall / preuninstall

After boot the collector writes one line per second to /dev/rangeleft/speed.txt (a memory filesystem).

seq kmh fuel=.. range=.. fuelLv=.. odo=.. bcmOdo=.. batSoc=.. pgsP=.. ...

The app reads this file and does the calculation. State is saved only when you press a button or after driving a certain distance, to keep storage writes low.

Security / privacy
The app requests only two permissions: RECEIVE_BOOT_COMPLETED and SYSTEM_ALERT_WINDOW. It has no internet permission.
The collector only reads values from the stock vehicle services and changes no settings.
Because of how NEMESIS works, the collector and the app run as root. Review the source before installing.
Saved data is kept in /data/local/tmp so it survives uninstalling the app. Delete it manually if you want it gone.
Tested environment
Kia K8 2023 LPG (3.5 LPi), NEMESIS 1.16.9 + HMG-API, wireless CarPlay
Other models and head units have not been tested. If the stock service names or values differ, it may not work.
Values are estimates. Trust the cluster warning lights and the real fuel state first. The author takes no responsibility for running out of fuel while relying on this app.
Known limitations
The speed value can read higher than the cluster speed, so distance may be inflated while odo is unavailable. In normal operation the odo delta is used and this does not matter.
Economy is a cumulative average, so mixing highway and city driving gives a value in between. If you drive mostly in the city, the displayed range can look generous.
The 12V battery value (mBatterySoc) comes from a stock service and may differ by a few percent from other apps.
Troubleshooting
Symptom	What to check
Values show - or "읽기 실패" (read failed)	Did you reboot after installing? Does cat /dev/rangeleft/speed.txt print a line?
Distance does not accumulate	Does the bottom "vehicle values" line of the app say 거리=누적거리 (odometer)? 속도적분 means odo is not being read
Collector log	cat /data/local/tmp/rangeleft/collector.log
Data lost after reinstall	Check that /data/local/tmp/rangeleft-keep/keep.properties exists and has mode 666

The head unit shell has no tail command. Use cat.

License / disclaimer

A personal hobby project, released as a test version. Any warranty issue or problem caused by modifying the vehicle (using NEMESIS) is the user's own responsibility.

## How it was built

The code and documentation of this project were written with the help of AI (Anthropic's Claude), and I iterated on them by installing and testing on my own car (Kia K8 2023 LPG).
The calculation logic has unit tests, but reading values from the vehicle services and the widget display were verified only on the real car.
Because the package runs as root, please review the code yourself before installing.
