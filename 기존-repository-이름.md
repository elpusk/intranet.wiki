# 기존 Elpusk github repository
새로운 작업에 사용 금지

## naming rule.

이 규칙은 호환성을 위해 기등록(旣登錄)된 repositories 에는 미적용.

- 사용자가 특정된 경우,배포하는 바이너리(실행가능한 파일 및 installer) 는 public.(dot 포함)으로 시작. 
- 사용자기 비특정인 경우,배포하는 바이너리(실행가능한 파일 및 installer) 는 publish.(dot 포함)으로 시작. 
- Hardware 제품 생산에 필요한 모든 정보는 product. (dot 포함)으로 시작.
- Firmware 소스코드는 device. (dot 포함)으로 시작.
- 예제소스 코드는 example. (dot 포함)으로 시작.
- Library는 library.(dot 포함)으로 시작.
- Java script library는 library.js. (dot 포함)으로 시작.
- software source code 는 code.(dot 포함)으로 시작. 다음은 장비명 추가.(ex lpu237 software source code 는 code.lpu237. 로 시작.)

## repositories( 2026.10.21 )

- [elpusk/library.js.coffee.2nd](https://github.com/elpusk/library.js.coffee.2nd)
  + Public.MIT, javascript library for coffee manager 2nd
  + 중요
  + [elpusk/public.lpu237.software](https://github.com/elpusk/public.lpu237.software) 에서 배포 중인 프로그램 대체 목적

- [elpusk/so.jpos.lpu237](https://github.com/elpusk/so.jpos.lpu237)
  + Public.MIT, lpu237 device javapos service object source code & java application sample
  + 중요
  + lpu237 jpos 지원을 위해 필요.

- [elpusk/publish.framework.coffee.2nd](https://github.com/elpusk/publish.framework.coffee.2nd)
  + Public.MIT, coffee framework second edition
  + 중요
  + [elpusk/public.lpu237.software](https://github.com/elpusk/public.lpu237.software) 에서 배포 중인 프로그램 대체 목적

- [elpusk/public.lpu237.software](https://github.com/elpusk/public.lpu237.software)
  + Public, installer package of lpu237' software.(OLD STYLE)
  + 중요
  + 현재 lpu237 지원 공식 프로그램  

- [elpusk/toy](https://github.com/elpusk/toy)
  + Private, lpu237 mapper 프로그램 [elpusk/public.lpu237.software](https://github.com/elpusk/public.lpu237.software) 소스
  + 중요

- [elpusk/elpusk.github.io](https://github.com/elpusk/elpusk.github.io)
  + Public, elpusk technical information, Elpusk Main Page
  + 중요
  + github 에서 제공하는 web site 사용하는 홈페이지
 
- [elpusk/library.cpp.lpu230](https://github.com/elpusk/library.cpp.lpu230)
  + Public.MIT, [elpusk/publish.framework.coffee.2nd](https://github.com/elpusk/publish.framework.coffee.2nd) 소스
  + 중요

- [elpusk/device.lpu208d](https://github.com/elpusk/device.lpu208d)
  + Private, lpu208 장비 데이터
  + 회로도(LED 보드, 거버), 문서 케이블 도면, 펨웨어(소스 없음), 이메일 송신 내역

- [elpusk/library.js.coffee](https://github.com/elpusk/library.js.coffee)
  + Public.MIT, JavaScript library for coffee manager(1'st edition) for coffee manager 1'st
  + 개발 중단, 과거 사용자를 위해 repo 만 유지 할 것

- [elpusk/public.lpu237.firmware](https://github.com/elpusk/public.lpu237.firmware)
  + Public. lpu237 / lpu238 firmware 배포
  + 중요
  + 현재 lpu237 firmware 공식 배포 사이트

- [elpusk/second](https://github.com/elpusk/second)
  + Public.MIT, second edition c++ library 소스(Don't use this library in new project.)
  + 과거에 사용하던 C++ 라이브러리로 repo 만 유지 할 것

- [elpusk/third](https://github.com/elpusk/third)
  + Private.MIT, third edition c++ library 소스(Don't use this library in new project.)
  + 과거에 사용하던 C++ 라이브러리로 repo 만 유지 할 것

- [elpusk/report.lpu237](https://github.com/elpusk/report.lpu237)
  + Public.MIT, the environment report of lpu237
  + 즁요
  + 여기에 lpu237 관련 ROHS 자료 업로드 하세요

- [elpusk/web.lpu23x](https://github.com/elpusk/web.lpu23x)
  + Public, the base of all lp23x device information
  + [elpusk/elpusk.github.io](https://github.com/elpusk/elpusk.github.io) 의 구성 page
  + 중요
  + lpu237 서브 모델 생기면, 사진 찍어서 여기에 업로드 하세요

- [elpusk/device.lpu237_css](https://github.com/elpusk/device.lpu237_css)
  + Private.MIT, MH1902T micom 을 사용한 lpu237(himalia) 와 lpu238(elara), FW 소스, 회로도, 거버, 개발툴, 정보
  + 중요
  + 개발 중

- [elpusk/device.lpu238](https://github.com/elpusk/device.lpu238)
  + Private.MIT, LPC1343을 사용한 lpu238(europa) device firmware 소스
  + LPC1343 단종으로 더 이상 필요 없을 것 같아 repo 만 유지

- [elpusk/device.lpu237](https://github.com/elpusk/device.lpu237)
  + Private.MIT, LPC1343을 사용한 lpu237(callisto, ganymede) device firmware 소스(lpu208d 및 폐기된 security 도 포함)
  + LPC1343 단종으로 더 이상 필요 없을 것 같아 repo 만 유지

- [elpusk/product.lpu237](https://github.com/elpusk/product.lpu237)
  + Private, lpu237 series 생산에 필요한 정보.
  + 중요
  + 생산에 생산 요청하려면, 이 곳에 각 제품에 대한 브랜치 만들고, 생산에 필요한 모든 자료 업로드 필수.

- [elpusk/tools.py.mh1902t_loader](https://github.com/elpusk/tools.py.mh1902t_loader)
  + Private.MIT, MH1902T firmware Downloader of lpu237
  + Python 를 사용한 tool
  + 중요
  + mh1902t 를 사용하는 제품 생산시 편리를 위해 만든 프로그램 소스 및 배포

- [elpusk/library.java.lpu237](https://github.com/elpusk/library.java.lpu237)
  + Public.MIT, Java library for lpu237 of Android.
  + 중요
  + lpu237 Android lib 소스, 고객이 이 소스 받아서 조금 고쳐 사용 할 수 있도록 할 것.

- [elpusk/code_tools](https://github.com/elpusk/code_tools)
  + Private.MIT, c++ inline library

- [elpusk/framework.coffee](https://github.com/elpusk/framework.coffee)
  + Private.MIT, coffee framework first edition source
  + 사용 중단

- [elpusk/example.adr.lib](https://github.com/elpusk/example.adr.lib)
  + Public.MIT, Android liblpu237 aar library 사용 예제
  + 중요
  + 고객이 이 소스 받아서 조금 고쳐 사용 할 수 있도록 할 것.

- [elpusk/device.lpu237_adr](https://github.com/elpusk/device.lpu237_adr)
  + Public, lpu237 configurarion app for android 12 와 소스
  + 중요
  + lpu237 Android app 소스, 고객이 이 소스 받아서 조금 고쳐 사용 할 수 있도록 할 것.

- [elpusk/example.adr.editor](https://github.com/elpusk/example.adr.editor)
  + Public.MIT, editor of keyboard input example source

- [elpusk/example.lpu237](https://github.com/elpusk/example.lpu237)
  + Public.MIT, 고객 요청으로 vs2019 에서 제공되는 dll 을 가지고, lpu237 설정 변경, 읽기 테스트 프로그램 작성 예시

- [elpusk/tools.hidboot](https://github.com/elpusk/tools.hidboot)
  + Public.MIT, tg_lpu237_fw.dll 사용 예제 및 소스

- [elpusk/public.doc.else.lpu237](https://github.com/elpusk/public.doc.else.lpu237)
  + Public, POSBANK 와 관련 없는 LPU237 문서.

- [elpusk/code.lpu237.opos](https://github.com/elpusk/code.lpu237.opos)
  + Public.MIT, CUI 에서 lpu237 MSR OPOS 사용 예제 source code.
  + [elpusk/code_tools](https://github.com/elpusk/code_tools) 라이브러리 사용

- [elpusk/example_api](https://github.com/elpusk/example_api)
  + Public.MIT, device 지원을 위한 dynamic linked library(이하 dll)의 기본 구조 예시.

- [elpusk/test.wix](https://github.com/elpusk/test.wix)
  + Public.MIT, wix3를 이용하여 windows installer 제작 예시.

- [elpusk/publish.framework.coffee](https://github.com/elpusk/publish.framework.coffee)
  + Public, coffee framework 1'st edition 배포.
  + 사용 중단.

- [elpusk/device.base.ccid](https://github.com/elpusk/device.base.ccid)
  + Private.MIT,usb ccid 를 usb 통신 목적으로 사용하는 LPC1343을 위한 실험 펨웨어 및 소스.

- [elpusk/tools.keytools](https://github.com/elpusk/tools.keytools)
  + Public.MIT, 입력된 keyboard input 을 보여주는 프로그램 및 소스

- [elpusk/tools.scr](https://github.com/elpusk/tools.scr)
  + Public.MIT, winscard lib 를 이용한 연결된 smart card reader 표시하는 예제 프로그램 및 소스.

- [elpusk/device.lpu207](https://github.com/elpusk/device.lpu207)
  + Private, the information of lpu-207 device 자료, 소스 없음, 회로도, 인증서, 케이블 도면, 날펨웨어

- [elpusk/intranet](https://github.com/elpusk/intranet)
  + Public, 지금 이 wiki repo
