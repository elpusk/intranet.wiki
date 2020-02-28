# JavaScript namespace 생성 규칙
아직 배포 전이어서 수정 가능.

모두 영문 소문자, 언더바, 숫지 만 사용 할 것.


 1. 모든 라이브러리는 "elpusk" namespace 로 부터 시작.
 2. 장비 관련 라이브러리는 "elpusk.device" namespace 로 부터 시작.
    * "elpusk.device" 아래는 호스트와 인터페이스를 namespace 로.
      1. USB 는 "usb" namespace 로. : 예) "elpusk.device.usb"
         * USB HID 장비는 "hid" namespace 로. 예) 장비 모델명이 LPU-207 이면 "elpusk.device.usb.hid.lpu_207"
         * vendor defined USB 는 "vendor" namespace 로. 예) 장비 모델명이 TEST-789 이면 "elpusk.device.usb.vendor.TEST-789"
      2. RS232 는 "rs232" namespace 로. : 예) "elpusk.device.rs232"
      3. Bluetooth 는 "bluetooth" namespace 로. : 예) "elpusk.device.bluetooth"
      4. 호스트가 없는 장비는 "standalone" namespace 로. : 예) "elpusk.device.standalone"
      5. WiFi 는 "wifi" namespace 로. : 예) "elpusk.device.wifi"
      6. 유선 LAN 은 "lan" namespace 로. : 예) "elpusk.device.lan"
 3. framework 관련 라이브러리는
    *  "framework" namespace 로. : 예) framework 이름이 Good-job 이면 "elpusk.framework.good_job"


 

  * coffee framework 라이브러리는
```js
(function (windows, undefined) {
    //create namespace
    let _elpusk = window.elpusk;

    if (!_elpusk) {
        _elpusk = {};
    }
    if (!_elpusk.framework) {
        _elpusk.framework = {};
    }

    let _b_connet = false;

    if (!_elpusk.framework.coffee) {
        _elpusk.framework.coffee = {};
        _b_connet = false;
    }

    //here
    //some function is exported.

    window.elpusk = _elpusk;
}(window))

```
