# Notions communes

## HTML

### Barre de recherche
```html
<input type="text" name="search" id="searchbar" class="searchbar" placeholder="Rechercher...">
<a href="#" class="search-button">Rechercher</a>
```

### Affichage resultats
```html
<?php $projects = new WP_Query([
	'post_type' => 'post',
	'posts_per_page' => -1,
	'order_by' => 'date',
	'order' => 'desc',
	]);

 if ( $projects->have_posts() ) : ?>
      <div class="articles newsPreview">
        <?php while ( $projects->have_posts() ) : $projects->the_post();
             get_template_part( 'template-parts/component/realisations' );
         endwhile; ?>
      </div>
    <?php wp_reset_postdata(); ?>
<?php endif; ?>

```

### Template-parts realisations
```html
<div class="article">
  <?php echo get_the_post_thumbnail( get_the_ID(), 'large' ); ?>
  <div class="article-info">
    <h3><?php echo esc_html( get_the_title() ) ?></h3>
    <p><?php echo esc_html( get_the_excerpt() ) ?></p>
    <a href="<?php echo esc_html( get_the_guid() ) ?>" target="_blank">Lire la suite</a>
  </div>
</div>
```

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


