Universal solution for OpenGraph and meta html.

$meta = array(
array('name' => 'description', 'content' => 'Desc'),
array('property' => 'og:title', 'content' => 'title')
);
meta($meta);

//

> meta name="description" content="Desc"

> meta property="og:title" content="title"

***
    function meta($name = '', $content = '', $type = 'name', $newline = "\n") {
        if ( ! is_array($name)) {
            $name = array(array('name' => $name, 'content' => $content, 'type' => $type, 'newline' => $newline));
        }
        else if (isset($name['name'])) {
            // Turn single array into multidimensional
            $name = array($name);
        }

        $str = '';
        foreach ($name as $meta) {
            $type = (isset($meta['type']) && $meta['type'] !== 'name') ? : 'name';
            $name = isset($meta['name']) ? $meta['name'] : '';
            $content    = isset($meta['content']) ? $meta['content']  : '';
            $newline    = isset($meta['newline']) ? $meta['newline']  : "\n";

            if (isset($meta['type']) && $meta['type'] !== 'name') {
                $type = 'http-equiv';
            }
            else if (isset($meta['property'])) {
                $type = 'property';
                $name = $meta['property'];
            }
            else {
                $type = 'name';
            }
            $str .= '<meta '.$type.'="'.$name.'" content="'.$content.'">'.$newline;
        }

        return $str;
    }
***
