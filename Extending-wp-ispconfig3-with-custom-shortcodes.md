**WP-ISPConfig3 now supports Gutenberg Blocks.**

If you are still missing a field, check out the [supported action/filter hooks](https://github.com/ole1986/wp-ispconfig3/wiki/Use-wp-ispconfig3-action-and-filter-hooks)

You need a more advanced solution using your own shortcode while accessing the ISPConfig REST API?<br />

Check out the below shortcode example of `[IspconfigShowTemplates]`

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

new IspconfigShowTemplates();
```

The next lines of code is a more advanced example of a registration form using the shortcode `[IspconfigRegisterClient ]`

```
<?php
/**
 * Plugin Name: WP-ISPConfig3 Registration Form
 * Description: Example plugin allowing a user to register an new client and website using shortcode [IspconfigRegisterClient]
 * Version: 1.0.0
 * Author: ole1986 <ole.k@web.de>
 * Author URI: https://github.com/ole1986/wp-ispconfig3
 */
if(!defined('ABSPATH')) exit;

require_once ABSPATH . '/wp-content/plugins/wp-ispconfig3/ispconfig-abstract.php';

class IspconfigRegisterClient extends IspconfigAbstract
{
    /**
     * Called when user submits the data from register form - see Ispconfig::Display() for more details
     */
    protected function onPost()
    {
        if ('POST' !== $_SERVER[ 'REQUEST_METHOD' ]) {
            return;
        }
        
        try {
            // at least chekc if the client limit template exists in ISPConfig
            $templates = $this->withSoap()->GetClientTemplates();
            $filtered = array_filter(
                $templates,
                function ($v) {
                    return $v['template_id'] == $_POST['template'];
                }
            );
            if (empty($filtered)) {
                throw new Exception('No Limit template found for ID ' . $_POST['template']);
            }
            $opt = ['company_name' => $_POST['empresa'],
                    'contact_name' => $_POST['cliente'],
                    'email' => $_POST['email'],
                    'domain' => $_POST['domain'],
                    'username' => $_POST['username'],
                    'password' => $_POST['password'],
                    'template_master' => $_POST['template']
            ];
            
            $client = $this->GetClientByUser($opt['username']);
            
            if (!empty($client)) {
                throw new Exception('The user already exist. Please choice a different name');
            }
            
            // add the customer
            $this->AddClient($opt)->AddWebsite(['domain' => $opt['domain'], 'password' => $_POST['password']]);
            
            echo "<div class='ispconfig-msg ispconfig-msg-success'>" . sprintf(__('Your account %s has been created', 'wp-ispconfig3'), $opt['username']) ."</div>";
            
            // send confirmation mail
            if (!empty(WPISPConfig3::$OPTIONS['confirm'])) {
                $sent = $this->SendConfirmation($opt);
                if ($sent) {
                    echo "<div class='ispconfig-msg ispconfig-msg-success'>" . __('You will receive a confirmation email shortly', 'wp-ispconfig3') . "</div>";
                }
            }
            
            echo "<div class='ispconfig-msg'>" . __('You can now login here', 'wp-ispconfig3') .": <a href=\"https://".$_SERVER['HTTP_HOST'].":8080/\">click</a></div>";
            
            $this->closeSoap();
        } catch (SoapFault $e) {
            //WPISPConfig3::soap->__getLastResponse();
            echo '<div class="ispconfig-msg ispconfig-msg-error">SOAP Error: '.$e->getMessage() .'</div>';
        } catch (Exception $e) {
            echo '<div class="ispconfig-msg ispconfig-msg-error">Exception: '.$e->getMessage() . "</div>";
        }
    }
    
    /**
     * Display the formular and submit button
     * Usually called through shortcode
     *
     * @param array $opt options
     */
    public function Display($attr, $content = null)
    {
        $defaultOptions = ['title' => 'WP-ISPConfig3', 'button' => 'Click to create Client', 'subtitle' => 'New Client (incl. Website and Domain)','showtitle' => true];
        
        if (is_array($attr)) {
            $opt = array_merge($defaultOptions, $attr);
        } else {
            $opt = $defaultOptions;
        }
            
        ?>
        <div class="wrap">
            <h2><?php if ($opt['showtitle']) {
                _e($opt['title'], 'wp-ispconfig3');
} ?></h2>
            <?php
                $this->onPost();
            ?>
            <form method="post" class="ispconfig" action="">
            <div id="poststuff" class="metabox-holder has-right-sidebar">
                <div id="post-body">
                    <div id="post-body-content">
                        <div id="normal-sortables" class="meta-box-sortables ui-sortable">
                            <div class="postbox inside">
                                <h3><?php _e($opt['subtitle'], 'wp-ispconfig3');?></h3>
                                <div class="inside">
                                    <div>
                                    <?php
                                        WPISPConfig3::getField('domain', 'Domain:', 'text', ['container' => 'div']);
                                        WPISPConfig3::getField('cliente', 'Full Name:', 'text', ['container' => 'div']);
                                        WPISPConfig3::getField('email', 'e-Mail:', 'email', ['container' => 'div']);
                                        WPISPConfig3::getField('empresa', 'Company Name:', 'text', ['container' => 'div']);
                                        WPISPConfig3::getField('username', 'Username:', 'text', ['container' => 'div']);
                                        WPISPConfig3::getField('password', 'Password:', 'password', ['container' => 'div']);
                                        WPISPConfig3::getField('ip', 'Client IP:', 'text', ['container' => 'div']);
                                        WPISPConfig3::getField('ns1', 'NameServer 1:', 'text', ['container' => 'div']);
                                        WPISPConfig3::getField('ns2', 'NameServer 2:', 'text', ['container' => 'div']);
                                    ?>
                                    <div>
                                    <label><?php echo __('Template:'); ?></label>
                                    <select name="template">
                                        <option value="1">5GB Webspace</option>
                                        <option value="2">2GB Webspace</option>
                                        <option value="3">10GB Webspace</option>
                                        <option value="4">Free Webspace</option>
                                    </select>
                                    </div>
                                </div>
                                <p></p>
                                <p><input type="submit" class="button-primary" name="submit" value="<?php _e($opt['button']);?>" /></p>
                                <p></p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            </form>

            </div>
        <?php
    }
}

new IspconfigRegisterClient();
```

### Upgrade Notice (v1.3 to v1.4)

* The previous shortcodes for `IspconfigRegisterClient`, `IspconfigRegisterFree` and `IspconfigRegisterCancelled` has been replaced with Gutenberg blocks and are no longer available
* When creating custom shortcodes the class must be inherited from `IspconfigAbstract` (wp-ispconfig/ispconfig-abstract.php)
* The use of custom shortcodes has been changed from `[Ispconfig class=<YourClassName>]` to `[YourClassName]`