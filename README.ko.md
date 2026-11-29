# LitLink — Mac용 가상 오디오 케이블: 모든 앱의 볼륨, EQ, 라우팅

LitLink는 macOS용 무료 가상 오디오 드라이버이자 앱별 볼륨 믹서입니다. Mac의 소리와 마이크를 Discord, OBS, Zoom, QuickTime, DAW 등 어떤 앱으로든 보낼 수 있습니다. 스위치 하나면 되고 오디오 MIDI 설정은 필요 없습니다. Pro에서는 최대 31밴드 이퀄라이저, 앱별 라우팅, 여러 기기 동시 재생이 추가됩니다.

**[LitLink 무료 다운로드](https://github.com/linguaholic/litlink-app/releases/latest)** · [웹사이트 (영어)](https://litpads.app/litlink) · [LitLink Pro 구매 (영어)](https://litpads.app/litlink/buy) · [English README](README.md)

macOS 14 이상 · Apple Silicon 및 Intel · 약 10.2MB · Apple 공증 완료

> 앱은 현재 영어로 제공됩니다. 그래서 버튼 이름은 LitLink에 표시되는 그대로 적었습니다.

## LitLink란?

LitLink는 Mac에 **LitLink Audio Bridge**라는 가상 오디오 기기를 추가합니다. 어떤 앱이든 이 기기를 입력으로 선택하면 Mac의 소리, 마이크 또는 둘 다를 받을 수 있습니다. BlackHole이나 다른 가상 오디오 케이블과 달리 오디오 MIDI 설정에서 직접 구성할 필요 없이 스위치 하나로 모두 설정됩니다. 그리고 macOS에 없던 앱별 볼륨 믹서도 제공합니다.

## LitLink Free (무료, 계정 불필요, 기간 제한 없음)

- **앱별 볼륨:** 앱마다 슬라이더와 음소거 버튼을 앱과 메뉴 막대에서 사용할 수 있습니다.
- **System Audio Passthrough:** Mac의 소리를 계속 들으면서 모든 소리를 LitLink Audio Bridge로 보냅니다.
- **Mic Passthrough:** 마이크(USB, 내장, 오디오 인터페이스, AirPods 같은 Bluetooth 헤드셋)를 함께 섞습니다.
- **녹음:** 시스템 오디오, 마이크 또는 둘 다를 WAV 파일로 녹음합니다.
- **메뉴 막대, 설정 가이드,** 재시동 후에도 유지되는 설정.

## LitLink Pro (29달러 일회 결제 또는 월 3.99달러, 7일 무료 체험)

- **이퀄라이저:** 3, 10, 31밴드 또는 파라메트릭, 프리셋 35개. 앱 하나, 트랙 하나 또는 들리는 모든 소리에 적용하며 리미터가 포함됩니다.
- **최대 400% 볼륨:** 소리가 작은 앱을 키울 수 있습니다.
- **앱별 라우팅:** 각 앱을 8개의 LitLink 트랙 중 하나 또는 다른 출력 기기로 보냅니다.
- **여러 출력 동시 사용:** 스피커, 헤드폰, TV가 동기화되어 함께 재생됩니다.
- **Mix Mode와 Hear yourself:** 방송, 녹음, 통화용 믹스를 만들고 아주 적은 지연으로 자신의 소리를 들을 수 있습니다.
- **멀티트랙 녹음과 편집기,** 두 번째 마이크나 악기, Audio Unit 효과, OBS·Discord·DAW용 사용자 지정 트랙 이름.

라이선스 하나로 최대 2대의 Mac에서 사용할 수 있습니다.

## 5단계로 시작하기

1. [LitLink 설치 프로그램](https://github.com/linguaholic/litlink-app/releases/latest)을 다운로드하여 엽니다.
2. 응용 프로그램 폴더에서 LitLink를 실행합니다.
3. **System Audio Passthrough**를 켭니다.
4. Discord, OBS, Zoom 또는 다른 앱에서 입력으로 **LitLink Audio Bridge**를 선택합니다.
5. 원한다면 **Mic Passthrough**를 켜서 목소리도 함께 보냅니다.

## 자주 묻는 질문

**Windows처럼 Mac에도 볼륨 믹서가 있나요?**  
macOS에는 모든 소리에 적용되는 볼륨이 하나뿐입니다. LitLink는 무료 볼륨 믹서를 추가합니다. 소리를 재생하는 앱마다 슬라이더와 음소거 버튼이 생깁니다.

**LitLink는 SoundSource의 대안인가요?**  
네. 앱별 볼륨과 음소거는 LitLink에서 무료입니다. Pro(29달러 일회 결제)에서는 EQ, 최대 400% 볼륨, Audio Unit 효과, 앱별 출력 기기가 추가됩니다. SoundSource는 49달러입니다. LitLink의 EQ는 헤드폰과 스피커 모두에서 작동합니다. 사용 중인 헤드폰 모델에 맞춘 보정 프로필(Headphone EQ)이나 Magic Boost가 필요하다면 SoundSource를 선택하세요.

**LitLink는 BlackHole이나 Loopback의 대안인가요?**  
네. Mac의 소리와 마이크를 다른 앱으로 보낼 수 있고(무료), 앱을 각각의 트랙이나 출력으로 보낼 수 있습니다(Pro). 최대 64채널 기기가 필요하면 Loopback(99달러)을, 앱 없이 오픈 소스 드라이버만 원하면 BlackHole을 선택하세요. 영어 비교: [BlackHole alternative for Mac](https://litpads.app/litlink/blackhole-alternative-mac).

**LitLink에 Mac용 이퀄라이저가 있나요?**  
네, Pro에 있습니다. 3, 10, 31밴드 또는 파라메트릭이며 프리셋이 35개입니다. 무료 버전에는 이퀄라이저가 없지만 카드 없이 7일간 체험할 수 있습니다.

**Mac의 내부 소리를 녹음하려면?**  
System Audio Passthrough를 켜고 Record를 클릭하세요. Mac에서 재생되는 모든 소리가 WAV 파일로 저장됩니다. 무료이며 시간 제한이 없습니다.

**LitLink는 안전한가요?**  
LitLink는 Developer ID 인증서로 서명되고 Apple의 공증을 받았습니다. 드라이버는 커널 확장이 아니라 macOS 오디오 서비스 안에서 Core Audio 플러그인으로 동작합니다.

**LitLink를 제거하려면?**  
LitLink 사이드바 아래쪽의 **Uninstall Driver**를 클릭한 다음 응용 프로그램 폴더에서 LitLink를 삭제하세요.

## Support

지원은 영어 또는 독일어로 제공됩니다: [support@litpads.app](mailto:support@litpads.app)
