* 부모 elpusk.device class를 아래와 같이 선언 하면.
```js
    if (!_elpusk.device) {
        'use strict';
        /**
         * @constructs elpusk.device
         * @param {string} s_path the path of device.
        */
        _elpusk.device = function(s_path)
        {
            if( typeof s_path !== 'string' ){
                this._s_path = "";
            }
            else{
                this._s_path = s_path;
            }
        };

        /**
         * @public
         * @function get_path
         * @return {string} device path.
         */
        _elpusk.device.prototype.get_path = function()
        {
            return this._s_path;
        }

    }


    // the end of function
    window.elpusk = _elpusk;

```

* 자식 elpusk.device.usb class 는 다음과 같이 선언한다.
```js
    if (!_elpusk.device.usb) {
        'use strict';
        /**
         * @constructs elpusk.device.usb
         * @param {string} s_path the path of usb device.
        */
        _elpusk.device.usb = function(s_path){
            elpusk.device.call(this,s_path);
        };

        _elpusk.device.usb.prototype = Object.create(elpusk.device.prototype);
        _elpusk.device.usb.prototype.constructor = _elpusk.device.usb;
        /*
        부모 class 인 elpusk.device 의 get_path method 를 override 하고 싶다면 여기서
        _elpusk.device.usb.prototype.get_path = function()
        {
          //override function
        }
        처럼 추가 한다.
        */
    }


    // the end of function
    window.elpusk = _elpusk;

```

