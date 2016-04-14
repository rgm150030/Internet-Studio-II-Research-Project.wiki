# Code Samples For Extended Presentation 

## by Ryan Matlack and Travis Harvey

### NOTE: All code samples listed here must start with `<?php` and close with `?>`

**Action Hook Example 1**: This action hook code sample adds a custom meta description to the page. Inspector tools are required to see the results.

    <?php
        add_action( 'wp_head', 'my_actionhook_example' );
    //The above code tells WordPress to execute the function my_actionhook_example when the system comes across the action  
    //hook called wp_head.
        function my_actionhook_example() {
    //The above code specifies what function the parameters included in the brackets will affect.
            echo '<meta name="description" content="You just used an action hook!" />' . "\n";
    //This line instructs the system to echo (display) a meta tag inside the head portion of the website.
        } // This bracket concludes the action, titled my_actionhook_example()
    ?>



From: https://www.tipsandtricks-hq.com/wordpress-action-hooks-and-filter-hooks-an-introduction-4163

**Action Hook Example 2**: This action hook code sample adds a div containing text to the end of the footer.

    <?php
        add_action('get_footer', 'theme_footer_end');
    //The above code tells Wordpress to execute the function theme_footer_end when the system comes across the action hook  
    //called get_footer.
        function theme_footer_end() {
    //The above code specifies what function the parameters included in the brackets will affect.
        echo '<div class="custom-text"><h2>Awesome!!! You used an action hook.</h2></div>';
        } //This bracket concludes the action, titled them_footer_end
    ?>
From: https://themify.me/docs/hooks


With additional information from: http://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373

**Filter Hook Example 1**: This filter hook code sample adds a custom "Purple" color pallette to the “twentysixteen” Wordpress theme’s selection of color customization options.

    <?php
        add_filter( 'twentysixteen_color_schemes', 'child_schemes' );
    //The above code tells Wordpress to execute the contractor function child_schemes when the system comes across the   
    //filter hook called twentysixteen_color_schemes.
        function child_schemes( $schemes ){
    //The above code spells out that this is a php function being enacted. The $schemes part designates the function’s   
    argument, or what gets passed to the contract function to be accomplished.
	    $schemes['Purple'] = array(
			'label'  => __( 'Purple', 'twentysixteen' ),
			'colors' => array(
				'#706987', // Main background
				'#282828', // Page background
				'#645D82', // Link color
				'#5B5669', // Main text color
				'#6C6982', // Secondary Text
			    ),
    //These represent the parameters of the function being passed to the contractor function
		    );
	return $schemes;
    //The function then gives back the function the original executor.
        }
    ?>

From https://wordpress.org/support/topic/add-to-twenty-sixteen-color-schemes

**Filter Hook Example 2**: This example does a “find and replace” for every post, replacing every instance of Wordpress with Internet Studio

    <?php
        // In this example, the function manipulates the contents of every post by replacing the word wordpress with  
        //internet studio
        add_filter( 'the_content', 'replace_wordpress' );
        //The above code tells Wordpress to execute the contractor function replace_wordpress when the system comes across  
        //the filter hook called the_content.
        function replace_wordpress( $content ) {
            // Create an array variable with the different variations on the word ‘Wordpress’ that may be found in a post.
            $replace_me = array('Wordpress', 'wordpress', 'WordPress', 'wordPress');
            // Using the PHP str_replace function, create a new copy of the post’s content that replaces anything found in   
            //post  
            //that is also in the $replace_me variable with ‘Internet Studio’, thus doing a find and replace with the words.
            $content = str_replace($replace_me, 'Internet Studio',$content);
            // The function then returns the post to the main Wordpress loop to be displayed
            //return $content;
        }
    ?>


From: https://themify.me/docs/hooks


With additional information from: http://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373