New share buttons can be added and made available using a few filters.

* Reddit
* Yumly
* SMS

>**Note:** You are responsible for adding the actual icon (using Font Awesome, etc) as Shared Counts only includes icons for the services included in the core plugin.

## Reddit
```php
/**
 * Add Reddit to Shared Count admin Services setting.
 *
 * @param $services array Available services.
 *
 * @return array
 */
function shared_counts_reddit_admin_services( $services ) {

	$services['reddit'] = 'Reddit';
	return $services;
}
add_filter( 'shared_counts_admin_services', 'shared_counts_reddit_admin_services' );

/**
 * Add Reddit Link to available output.
 * 
 * @param array $link Available link properties.
 *
 * @return array
 */
function shared_counts_reddit_link_properties( $link ) {

	if ( 'reddit' === $link['type'] ) {
		$link['link']   = 'https//www.reddit.com/submit?url=' . $link['url'];
		$link['target'] = '_blank';
		$link['icon']   = 'YOUR SVG HERE';  // Don't forget to include you own SVG!
	}
	
	return $link;
}
add_filter( 'shared_counts_link', 'shared_counts_reddit_link_properties' );
```

## SMS
Hat tip [Stiz Media](https://thestizmedia.com/add-sms-share-button-ea-share-count-plugin/) for original EASC snippet.
```php
<?php

/**
 * Add SMS to Shared Count admin Services setting.
 *
 * @param $services array Available services.
 *
 * @return array
 */
function shared_counts_sms_admin_services( $services ) {

	$services['sms'] = 'SMS';
	return $services;
}
add_filter( 'shared_counts_admin_services', 'shared_counts_sms_admin_services' );

/**
 * Add SMS Link to available output.
 * 
 * @param array $link Available link properties.
 *
 * @return array
 */
function shared_counts_sms_link_properties( $link ) {

	if ( 'sms' === $link['type'] ) {
		$body         = 'Check out this post: ' . $link['url'];
		$link['link'] = 'sms:?&amp;body=' . rawurlencode( $body );
		$link['SMS']  = 'Yumly';
		$link['icon'] = 'YOUR SVG HERE';  // Don't forget to include you own SVG!
	}

	return $link;
}
add_filter( 'shared_counts_link', 'shared_counts_sms_link_properties' );
```