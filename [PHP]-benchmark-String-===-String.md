        $str = 'post';

        if ($str == 'post') {
            echo "String";
        }
        // String - 0.0000360012

        if ((string) $str === 'post') {
            echo "String";
        }
        // String - 0.0000028610

        if (strcmp($str, 'post') == 0) {
            echo "String";
        }
        // String - 0.0000040531


> $ php -v

> PHP 5.6.30 (cli) (built: Jan 19 2017 08:09:42) 

> Copyright (c) 1997-2016 The PHP Group

> Zend Engine v2.6.0, Copyright (c) 1998-2016 Zend Technologies