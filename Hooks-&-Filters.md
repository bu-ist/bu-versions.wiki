_Partial list; work-in-progress_

# Filters
## bu_alt_versions_for_type
[View Source](https://github.com/bu-ist/bu-versions/blob/0.7.7/bu-versions.php#L397)

Allows alternate versions to be disabled for a specific post type. 

Example:
```php
function myplugin_skip_awesome_posttype_buversions( $should_register, $type ){
   if( 'awesome-cpt' === $type ){
      return false;
   }
   return $should_register;
}
add_filter('bu_alt_versions_for_type', 'myplugin_skip_awesome_posttype_buversions');
add_filter('bu_alt_versions_for_type', 'myplugin_buversions_skip_awesome_posttype');
```