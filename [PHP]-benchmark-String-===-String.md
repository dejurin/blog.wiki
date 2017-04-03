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