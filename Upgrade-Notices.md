### Version 1.4.X

Please note about the below when upgrading from v1.3 to v1.4

* the previous shortcodes for IspconfigRegisterClient, IspconfigRegisterFree and IspconfigRegisterCancelled has been replaced with Gutenberg blocks and are no longer available
* when creating custom shortcodes the class must be inherited from IspconfigAbstract (wp-ispconfig/ispconfig-abstract.php)
* the use of custom shortcodes has been changed from [Ispconfig class=<YourClassName>] to [YourClassName]