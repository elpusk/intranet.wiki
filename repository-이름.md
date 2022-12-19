# Elpusk github repository naming rule.
이 규칙은 호환성을 위해 기등록(旣登錄)된 repositories 에는 미적용.

- 배포하는 바이너리(실행가능한 파일 및 installer) 는 public.(dot 포함)으로 시작.
- Hardware 제품 생산에 필요한 모든 정보는 product. (dot 포함)으로 시작.
- Firmware 소스코드는 device. (dot 포함)으로 시작.
- 예제소스 코드는 example. (dot 포함)으로 시작.
- Library는 library.(dot 포함)으로 시작.
- Java script library는 library.js. (dot 포함)으로 시작.
- software source code 는 code.(dot 포함)으로 시작. 다음은 장비명 추가.(ex lpu237 software source code 는 code.lpu237. 로 시작.)

# 기등록 repositories( 2022.12.19 )
- code_tools
  + 제4세대 C++ libraray source code
- framework.coffee
  + websocket 을 이용한 usb device framework source code.
- product.lpu237
  + lpu237 제품 생산에 필요한 정보.
- toy
  + lpu237 mapper 관련 software source code.
- public.lpu237.software
  + lpu237용 PC software
- example.lpu237
  + lpu237용 software 개발지원을 위한 예제 source code.
- third
  + 제3세대 C++ libraray source code
- library.js.coffee
  + coffee framework client 용 java script library source code.
- device.lpu237
  + lpu237 firmware source.
- second
  + 제2세대 C++ libraray source code
- example_api
  + device 지원 dll design guide line.
- test.wix
  + WIX installer 생성 예제.
- public.framework.coffee
  + coffee framework 배포용 설치파일.
- codesign
  + coffee framework 에서 사용하는 실행파일 코드 싸인 기록.
- device.lpu237_adr
  + android lpu237 mapper source code.
- report.lpu237
  + lpu237 환경문서 자료.
- tools.hidboot
  + lpui237 firmware update 전용 PC software source code.
- library.ocx.ifd
  + smart card reader 지원 ocx source code.
- device.base.ccid
  + lpu237 hardware에 CCID interface 를 구현한 firmware source code.
- tools.keytools
  + keyboard input 를 화면에 표시하는 PC software source code.
- tools.scr
  + smartcard reader 정보표시 PC software source code.
- device.lpu207
  + lpu207 개발 자료.
- device.lpu208d
  + lpu208d 개발 자료.
- intranet 지금 이 repository
  + 개발에 필요한 규칙 및 자료 wiki 전용 [지금](https://github.com/elpusk/intranet/wiki)
