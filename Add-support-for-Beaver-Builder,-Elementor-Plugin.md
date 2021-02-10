thanks @marktenney at Issue [#84](https://github.com/bueltge/multisite-global-media/issues/84#issuecomment-776237138)

```php
<?php
// Add Global Media Gallery JS to Customize.php
function add_multisite_global_media_to_customizer() {
    wp_register_script(
        'multisite_global_media',
        '/wp-content/plugins/multisite-global-media/assets/js/global-media.js',
        ['jquery'],
        '1.1',
        true
    );
    wp_enqueue_script( 'multisite_global_media' );
}
add_action( 'customize_controls_print_footer_scripts', 'add_multisite_global_media_to_customizer' );
add_action( 'wp_enqueue_media', 'add_multisite_global_media_to_customizer' );
```