techglobal-theme/
│── style.css
│── index.php
│── functions.php
/*
Theme Name: TechGlobal Theme
Theme URI: https://github.com/yourusername/techglobal-theme
Author: Your Name
Author URI: https://github.com/yourusername
Description: A basic WordPress theme created for testing and learning.
Version: 1.0
License: GNU General Public License v2 or later
Text Domain: techglobal
*/<?php
get_header(); ?>

<h1>Welcome to TechGlobal Theme!</h1>
<p>This is a basic WordPress theme created for learning purposes.</p>

<?php
get_footer();
?><?php
// Add Theme Support
function techglobal_theme_setup() {
    add_theme_support( 'title-tag' );
    add_theme_support( 'post-thumbnails' );
}
add_action( 'after_setup_theme', 'techglobal_theme_setup' );

// Load CSS
function techglobal_enqueue_styles() {
    wp_enqueue_style( 'techglobal-style', get_stylesheet_uri() );
}
add_action( 'wp_enqueue_scripts', 'techglobal_enqueue_styles' );
?>
