WP-ISPConfig3 now supports Gutenberg Blocks.

If you are still missing a field, check out the [supported action/filter hooks](https://github.com/ole1986/wp-ispconfig3/wiki/Use-wp-ispconfig3-action-and-filter-hooks)

Or create form or information pages based on ISPConfig3 REST API data using your own shortcode.

**Here an example code displaying all available client templates using `[IspconfigShowTemplates]` shortcode**

```
/**
 * Plugin Name: WP-ISPConfig3 Show Templates Example
 * Description: Example plugin to display all available ISPConfig3 client templates using shortcode [IspconfigShowTemplates]
 * Version: 1.0.0
 * Author: ole1986 <ole.k@web.de>
 * Author URI: https://github.com/ole1986/wp-ispconfig3
 */
require_once ABSPATH . '/wp-content/plugins/wp-ispconfig3/ispconfig-abstract.php';

class IspconfigShowTemplates extends IspconfigAbstract
{
    public function Display($attr, $content = null)
    {
        // connect to ispconfig3 through REST API
        $this->withSoap();
        // fetch all available client templates
        $templates = $this->GetClientTemplates();
        // output only the names
        $templateNames = array_map(function($item) { return $item['template_name']; }, $templates);
        return implode('<br />', $templateNames);
    }   
}
```

### Upgrade Notice (v1.3 to v1.4)

* The previous shortcodes for `IspconfigRegisterClient`, `IspconfigRegisterFree` and `IspconfigRegisterCancelled` has been replaced with Gutenberg blocks and are no longer available
* When creating custom shortcodes the class must be inherited from `IspconfigAbstract` (wp-ispconfig/ispconfig-abstract.php)
* The use of custom shortcodes has been changed from `[Ispconfig class=<YourClassName>]` to `[YourClassName]`