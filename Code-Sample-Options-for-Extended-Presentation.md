# Code Samples For Extended Presentation 

## by Ryan Matlack and Travis Harvey

### NOTE: All code samples listed here must start with `<?php` and close with `?>`

**Action Hook Example 1**: This action hook code sample adds a custom meta description to the page. Inspector tools are required to see the results.

    <?php
    add_action( 'wp_head', 'my_actionhook_example' );
    //The above code tells WordPress to execute the function my_actionhook_example when the system comes across the action 
    hook called wp_head.
    function my_actionhook_example() {
    //The above code specifies what function the parameters included in the brackets will affect.
    echo '<meta name="description" content="You just used an action hook!" />' . "\n";
    //This line echoes (displays) a meta tag inside the head portion
    } // This bracket ends the action, titled my_actionhook_example()
    ?>


From: https://www.tipsandtricks-hq.com/wordpress-action-hooks-and-filter-hooks-an-introduction-4163

**Action Hook Example 2**: This action hook code sample adds a div containing text to the end of the footer.

`add_action('get_footer', 'theme_footer_end');
function theme_footer_end() {
echo '<div class="custom-text"><h2>If you can read this, then you have successfully used an action hook.</h2></div>';
}`

From: https://themify.me/docs/hooks


With additional information from: http://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373

**Filter Hook Example 1**: This filter hook code sample adds a custom "Purple" color pallette to the “twentysixteen” Wordpress theme’s selection of color customization options.

`add_filter( 'twentysixteen_color_schemes', 'child_schemes' );
function child_schemes( $schemes ){
	$schemes['Purple'] = array(
			'label'  => __( 'Purple', 'twentysixteen' ),
			'colors' => array(
				'#706987', // Main background
				'#282828', // Page background
				'#645D82', // Link color
				'#5B5669', // Main text color
				'#6C6982', // Secondary Text
			),
		);
	return $schemes;
}`

From https://wordpress.org/support/topic/add-to-twenty-sixteen-color-schemes

**Filter Hook Example 2**: This example does a “find and replace” for every post, replacing every instance of Wordpress with Internet Studio

`add_filter( 'the_content', 'replace_wordpress' );
function replace_wordpress( $content ) {
global $post;
$replace_me = array('Wordpress', 'wordpress', 'WordPress', 'wordPress');
$content = str_replace($replace_me, 'Internet Studio',$content);
return $content;
}`

From: https://themify.me/docs/hooks


With additional information from: http://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373