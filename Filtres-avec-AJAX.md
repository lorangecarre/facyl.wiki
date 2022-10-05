- [Source](https://weichie.com/blog/wordpress-filter-posts-with-ajax/)

## Notions communes

### Récupération des taxons

- Catégorie (taxon par défaut)

```php
<?php $categories = get_categories(); ?>
<ul class="cat-list">
  <li><a class="cat-list_item active" href="#!" data-slug="">All projects</a></li>

  <?php foreach($categories as $category) : ?>
    <li>
      <a class="cat-list_item" href="#!" data-slug="<?= $category->slug; ?>">
        <?= $category->name; ?>
      </a>
    </li>
  <?php endforeach; ?>
</ul>
```

- Taxonomie pour un CPT

```php
<?php
  $secteurs = get_terms(
    array(
	'taxonomy'   => 'secteur',
	'hide_empty' => true,
	)
  );
?>
<ul class="cat-list">
  <li class="cat-list_article">
    <a class="cat-list_item cat-list_item_handicap active bouton" href="#!" data-slug="">Aucun filtre</a>
  </li>
  <?php foreach ( $secteurs as $secteur ) : ?>
	<li class="cat-list_article">
		<a class="cat-list_item cat-list_item_handicap bouton" href="#!" data-slug="<?php echo $secteur->slug; ?>">
			<?php echo $secteur->name; ?>
                </a>
        </li>
<?php endforeach; ?>
```
### Script JS

- Avec les catégorie par défaut de WordPress

```js
jQuery( document ).ready(
	function( $ ) {
		$( '.cat-list_item_news' ).on(
			'click',
			function() {
				$( '.cat-list_item_news' ).removeClass( 'active' );
				$( this ).addClass( 'active' );

				$.ajax(
					{
						type: 'POST',
						url: '../../wp-admin/admin-ajax.php',
						dataType: 'html',
						data: {
							action: 'filter_projects',
							category: $( this ).data( 'slug' ),
						},
						success( res ) {
							$( '.newsPreview ' ).html( res );
						},
					}
				);
			}
		);
	}
);
```

- Avec des taxons de CPT (ici 2)

```js
jQuery( document ).ready(
	function( $ ) {
		$( '.cat-list_item_handicap' ).on(
			'click',
			function() {
				$( '.cat-list_item_handicap' ).removeClass( 'active' );
				$( this ).addClass( 'active' );

				$.ajax(
					{
						type: 'POST',
						url: '../../wp-admin/admin-ajax.php',
						dataType: 'html',
						data: {
							action: 'filter_handicaps',
							handicap: $( this ).data( 'slug' ),
							secteur: $( this ).data( 'slug' ),
						},
						success( res ) {
							$( '.structurePreview ' ).html( res );
						},
					}
				);
			}
		);
	}
);
```

## Ajout des functions de filtre

dans le fichier `./function.php` du thème:

```php
function filter_projects() {
	$catSlug   = $_POST['category'];
	$ajaxposts = new WP_Query( [
		'post_type'      => 'post',
		'posts_per_page' => - 1,
		'category_name'  => $catSlug,
		'order_by'       => 'menu_order',
		'order'          => 'desc',
	] );
	$response  = '';

	if ( $ajaxposts->have_posts() ) {
		while ( $ajaxposts->have_posts() ) : $ajaxposts->the_post();
			$response .= get_template_part( 'template-parts/component/component-newsPreview' );
		endwhile;
	} else {
		$response = 'empty';
	}

	echo $response;
	exit;
}

add_action( 'wp_ajax_filter_projects', 'filter_projects' );
add_action( 'wp_ajax_nopriv_filter_projects', 'filter_projects' );

function filter_handicaps() {
	$secteurs = get_terms(
		array(
			'taxonomy'   => 'secteur',
			'hide_empty' => true,
		)
	);

	$handicaps = get_terms(
		array(
			'taxonomy'   => 'handicap',
			'hide_empty' => true,
		)
	);
        
        // Permet de remettre à zéro les filtres au clic sur un bouton aucun filtre ou autre        

	$handicapsSlugs = array();
	foreach ( $handicaps as $handicap ) {
		$handicapsSlugs[] = $handicap->slug;
	}

	$secteursSlugs = array();
	foreach ( $secteurs as $secteur ) {
		$secteursSlugs[] = $secteur->slug;
	}
	$handicapSlug = $_POST['handicap'];
	$secteurSlug  = $_POST['secteur'];

	$handicapLength = strlen($handicapSlug);
	$secteurLength =strlen($secteurSlug);

	if ($handicapLength === 0 || $secteurLength === 0) {
		$handicapSlug = $handicapsSlugs;
		$secteurSlug = $secteurSlug;
	}

	$ajaxposts    = new WP_Query( array(
		'post_type'      => 'structure',
		'post_status'    => 'publish',
		'posts_per_page' => - 1,
		'order_by'       => 'title',
		'order'          => 'ASC',
		'tax_query'      => array(
			'relation' => 'OR',
			[
				'taxonomy' => 'handicap',
				'field'    => 'slug',
				'terms'    => $handicapSlug,
				'operator' => 'IN'
			],
			[
				'taxonomy' => 'secteur',
				'field'    => 'slug',
				'terms'    => $secteurSlug,
				'operator' => 'IN'
			]
		)
	) );
	$response     = '';

	if ( $ajaxposts->have_posts() ) {
		while ( $ajaxposts->have_posts() ) : $ajaxposts->the_post();
			$response .= get_template_part( 'template-parts/component/component-structure' );
		endwhile;
	} else {
		$response = '';
	}

	echo $response;
	exit;
}

add_action( 'wp_ajax_filter_handicaps', 'filter_handicaps' );
add_action( 'wp_ajax_nopriv_filter_handicaps', 'filter_handicaps' );

```

## Templates de page

**Il est impératif de mettre dans un fichier à part, en template part, le template appelé par la boucle de WordPress.**

### Page actualités, sans CPT

```php
<?php
/**
 * The news page template.
 *
 * Used when an individual page is queried.
 *
 * @link https://developer.wordpress.org/themes/basics/template-hierarchy/#single-page
 *
 * @package theme-tcap
 * @since   0.1.0
 */
?>
<?php get_header(); ?>
	<section id="actualites">
		<h1 class="section__title section__title--flexStart hasPirateImage setMaxWidth"><?php the_title(); ?></h1>
		<?php $categories = get_categories(); ?>
		<ul class="cat-list">
			<li class="cat-list_article"><a class="cat-list_item cat-list_item_news active bouton" href="#!" data-slug="">Tous les articles</a></li>
			<?php foreach($categories as $category) : ?>
				<li class="cat-list_article">
					<a class="cat-list_item cat-list_item_news bouton" href="#!" data-slug="<?= $category->slug; ?>">
						<?= $category->name; ?>
					</a>
				</li>
			<?php endforeach; ?>
		</ul>
		<?php
		$projects = new WP_Query([
			'post_type' => 'post',
			'posts_per_page' => -1,
			'order_by' => 'date',
			'order' => 'desc'
		]);
		?>
		<?php if($projects->have_posts()): ?>
			<ul class="newsPreview w-100">
				<?php
				while($projects->have_posts()) : $projects->the_post();
					get_template_part( 'template-parts/component/component', 'newsPreview' );
				endwhile;
				?>
			</ul>
			<?php wp_reset_postdata(); ?>
		<?php endif; ?>
	</section>
<?php get_footer(); ?>
```

### Page avec un CPT avec 2 taxons 

```php
<?php
/**
 * The annuaire page template.
 *
 * Used when an individual page is queried.
 *
 * @link https://developer.wordpress.org/themes/basics/template-hierarchy/#single-page
 *
 * @package theme-tcap
 * @since   0.1.0
 */
?>
<?php
$imageGuide    = get_field( 'annuaire_image' );
$file          = get_field( 'annuaire_fichier_telechargeable' );
$attachment_id = $file['id'];
$filesize      = filesize( get_attached_file( $attachment_id ) );
$filesize      = size_format( $filesize, 2 );
$path_info     = pathinfo( get_attached_file( $attachment_id ) );

$downloadName = get_field( 'annuaire_nom_fichier' );
$downloadInfo = get_field( 'annuaire_download_more_info' );
?>
<?php get_header(); ?>
<div id="annuaire" class="annuaire setMaxWidth">
	<header class="annuaire__header">
		<h1 class="section__title section__title--flexStart hasPirateImage mb-1"><?php the_field( 'annuaire_intro_titre' ); ?></h1>
		<div class="annuaire__introduction">
			<div class="annuaire__introductionText">
				<?php the_field( 'annuaire_intro_texte' ); ?>
			</div>
			<div class="downloadSection">
				<?php if ( $imageGuide ) : ?>
					<img src="<?php echo esc_url( $imageGuide['url'] ); ?>"
						 alt="<?php echo esc_url( $imageGuide['alt'] ); ?>"
						 class="downloadSection__image"
					>
				<?php else : ?>
					<img src="<?= get_stylesheet_directory_uri() ?>/assets/images/default_icon_x200.png"
						 alt=""
						 class="downloadSection__image"
					>
				<?php endif; ?>
				<div>
					<?php
					if ( $file ): ?>
						<a
							href="<?= $file['url']; ?>"
							class="bouton bouton--isDownload downloadSection__btn"
							<?php

							if ( $downloadName ): ?>
								download="<?php the_field( 'annuaire_nom_fichier' ); ?>.pdf"
							<?php else: ?>
								download="guide_tcap.pdf"
							<?php endif; ?>
						>
							<?php the_field( 'annuaire_bouton_texte' ); ?>

							<p class="downloadSection__fileInfo">&nbsp;(
								.<span><?= $path_info['extension']; ?> - </span><?= $filesize; ?> - FR)
							</p>
						</a>
					<?php endif; ?>
					<?php
					if ( $downloadInfo ): ?>
						<p class="downloadSection__infos"><?php the_field( 'annuaire_download_more_info' ); ?></p>
					<?php endif; ?>
				</div>
			</div>
		</div>
		<details>
			<summary>
				RECHERCHE PAR SECTEUR
			</summary>
			<?php
			$secteurs = get_terms(
				array(
					'taxonomy'   => 'secteur',
					'hide_empty' => true,
				)
			);
			?>
			<ul class="cat-list">
				<li class="cat-list_article"><a class="cat-list_item cat-list_item_handicap active bouton" href="#!"
												data-slug="">Aucun filtre</a>
				</li>
				<?php foreach ( $secteurs as $secteur ) :
					?>
					<li class="cat-list_article">
						<a class="cat-list_item cat-list_item_handicap bouton" href="#!"
						   data-slug="<?php echo $secteur->slug; ?>">
							<?php echo $secteur->name; ?>
						</a>
					</li>
				<?php endforeach; ?>
		</details>
		<details>
			<summary>
				RECHERCHE PAR HANDICAP
			</summary>
			<?php
			$handicaps = get_terms(
				array(
					'taxonomy'   => 'handicap',
					'hide_empty' => true,
				)
			);
			?>
			<ul class="cat-list">
				<li class="cat-list_article"><a class="cat-list_item cat-list_item_handicap active bouton" href="#!"
												data-slug="">Aucun filtre</a>
				</li>
				<?php foreach ( $handicaps as $handicap ) :
					$term_image = get_field( 'icone_handicap', 'handicap_' . $handicap->term_id );
					?>
					<li class="cat-list_article">
						<a class="cat-list_item cat-list_item_handicap bouton" href="#!"
						   data-slug="<?php echo $handicap->slug; ?>">
							<img src="<?php echo esc_url( $term_image['url'] ); ?>" alt="">
							<?php echo $handicap->name; ?>
						</a>
					</li>
				<?php endforeach; ?>
		</details>
	</header>
	<ul class="structurePreview">
		<?php
		$handicapsSlugs = array();
		foreach ( $handicaps as $handicap ) {
			$handicapsSlugs[] = $handicap->slug;
		}
		$secteursSlugs = array();
		foreach ( $secteurs as $secteur ) {
			$secteursSlugs[] = $secteur->slug;
		}
		$args = array(
			'post_type'      => 'structure',
			'post_status'    => 'publish',
			'posts_per_page' => - 1,
			'order_by'       => 'title',
			'order'          => 'ASC',
			'tax_query'      => array(
				'relation' => 'OR',
				[
					'taxonomy' => 'handicap',
					'field'    => 'slug',
					'terms'    => $handicapsSlugs,
					'operator' => 'IN'
				],
				[
					'taxonomy' => 'secteur',
					'field'    => 'slug',
					'terms'    => $secteursSlugs,
					'operator' => 'IN'
				]
			)
		);

		$loop = new WP_Query( $args );

		while ( $loop->have_posts() ) {
			$loop->the_post();
			get_template_part( 'template-parts/component/component', 'structure' );
		}
		wp_reset_postdata();
		?>
	</ul>
</div>

<?php get_footer(); ?>
```

