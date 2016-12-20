`<?php`
`if ( ! function_exists('meta'))`
`{`
    `/**`
     `* Generates meta tags from an array of key/values`
     `*`
     `* @param   array`
     `* @param   string`
     `* @param   string`
     `* @param   string`
     `* @return  string`
     `*/`
    `function meta($name = '', $content = '', $type = 'name', $newline = "\n") {`
        `if ( ! is_array($name)) {`
            `$name = array(array('name' => $name, 'content' => $content, 'type' => $type, 'newline' => $newline));`
        `}`
        `elseif (isset($name['name'])) {`
            `// Turn single array into multidimensional`
            `$name = array($name);`
        `}`

        `$str = '';`
        `foreach ($name as $meta) {`
            `$type = (isset($meta['type']) && $meta['type'] !== 'name') ? : 'name';`
            `$name = isset($meta['name']) ? $meta['name'] : '';`
            `$content    = isset($meta['content']) ? $meta['content']  : '';`
            `$newline    = isset($meta['newline']) ? $meta['newline']  : "\n";`

            `if (isset($meta['type']) && $meta['type'] !== 'name') {`
                `$type = 'http-equiv';`
            `}`
            `else if (isset($meta['property'])) {`
                `$type = 'property';`
                `$name = $meta['property'];`
            `}`
            `else {`
                `$type = 'name';`
            `}`
            `$str .= '<meta '.$type.'="'.$name.'" content="'.$content.'">'.$newline;`
        `}`

        `return $str;`
    `}`
`}`