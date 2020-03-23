* 정의는 아래 와 같이

```js
(function (windows, undefined) {
    "use strict";

    var _elpusk = window.elpusk;

    if (!_elpusk) {
        _elpusk = {};
    }

    if(!_elpusk.class_name ){

        //static private variables
        var _static_private_var1 = "good job";

        /**
         * class definition
         */
        _elpusk.class_name = function( s_path ){

            /**
             * private member
             */
           this._s_path = s_path;
           _static_private_var1 = s_path;


            /**
             * private methods
             */
            this._private_fun1 =  function()
            {
                return ( "_private_fun1 : " + this._s_path + " : " + _static_private_var1 );
            }


        };

        //public method
        _elpusk.class_name.prototype.get_path = function()
        {
            return this._s_path + " [=] " + this._private_fun1();
        }

    }


    // export object
    window.elpusk = _elpusk;
}(window));

```

* 사용은 아래와 같이

```js
            var class_instance1 = new elpusk.class_name("good job1");
            var class_instance2 = new elpusk.class_name("good job2");
            var class_instance3 = new elpusk.class_name("good job3");

            addMessage( class_instance1.get_path() );
            addMessage( class_instance2.get_path() );
            addMessage( class_instance3.get_path() );

```


