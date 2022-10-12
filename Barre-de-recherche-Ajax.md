# Notions communes

Le code HTML est excatement le même que pour les filtres ajax

## A ajouter dans fonction.php

```php
function filter_projects_keyword() {
	$keyword   = $_POST['keyword'];
	$ajaxposts = new WP_Query( [
		'post_type'      => 'post',
		'posts_per_page' => - 1,
		's'  => $keyword,
		'order_by'       => 'menu_order',
		'order'          => 'desc',
	] );
	$response  = '';

	if ( $ajaxposts->have_posts() ) {
		while ( $ajaxposts->have_posts() ) : $ajaxposts->the_post();
			$response .= get_template_part( 'template-parts/component/realisations' );
		endwhile;
	} else {
		$response = 'empty';
	}

	echo $response;
	exit;
}

add_action( 'wp_ajax_filter_projects_keyword', 'filter_projects_keyword' );
add_action( 'wp_ajax_nopriv_filter_projects_keyword', 'filter_projects_keyword' );
```

## Code ajax

```js
jQuery(document).ready(
  ($) => {
    $('.search-button').on(
      'click',
      () => {
        $.ajax(
          {
            type: 'POST',
            url: '/wp-admin/admin-ajax.php',
            dataType: 'html',
            data: {
              action: 'filter_projects_keyword',
              keyword: $('#searchbar').val(),
            },
            success(res) {
              $('.newsPreview').html(res);
            },
          },
        );
      },
    );
  },
);
```


