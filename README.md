# Лабораторная работа №3: Разработка простой темы WordPress


## Шаг 1. Подготовка среды

В папке `wp-content/themes/` была создана директория `usm-theme` со следующей структурой файлов:

```
wp-content/themes/usm-theme/
├── style.css        ← метаданные темы + стили
├── index.php        ← главный шаблон
├── header.php       ← шапка сайта
├── footer.php       ← подвал сайта
├── sidebar.php      ← боковая панель
├── single.php       ← шаблон одиночного поста
├── page.php         ← шаблон статической страницы
├── archive.php      ← шаблон архивных страниц
├── comments.php     ← блок комментариев
├── functions.php    ← функции темы
└── screenshot.png   ← превью темы (1200×900px)
```

В файле `wp-config.php` была активирована отладка:

```php
define('WP_DEBUG', true);
```

---

## Шаг 2. Создание обязательных файлов темы

Два обязательных файла для любой темы WordPress — `style.css` и `index.php`. Файл `style.css` обязательно должен содержать блок метаданных в виде комментария:

```css
/*
Theme Name: USM Theme
Theme URI: https://usm.md
Author: Student USM
Author URI: https://usm.md
Description: Простая учебная тема WordPress, разработанная
             в рамках лабораторной работы №3.
Version: 1.0.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: usm-theme
Tags: blog, two-columns, right-sidebar, custom-header
*/
```
```css
:root {
    --color-primary: #1a3a5c;
    --color-accent:  #e8732a;
    --color-light:   #f5f7fa;
    --color-white:   #ffffff;
    --color-text:    #2c2c2c;
    --color-muted:   #6b7280;
    --color-border:  #e2e8f0;

    --font-heading:  'Georgia', 'Times New Roman', serif;
    --font-body:     'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;

    --radius:        6px;
    --shadow:        0 2px 8px rgba(0,0,0,0.08);
    --max-width:     1140px;
    --sidebar-width: 300px;
    --gap:           30px;
}

body {
    font-family: var(--font-body);
    color: var(--color-text);
    background: var(--color-light);
    line-height: 1.75;
}
```

Файл является точкой входа темы. В него подключаются `header.php`, `footer.php` и запускается WordPress Loop:

```php
<?php
get_header();
?>

<div class="site-container">
    <div class="site-wrapper">
        <main id="main-content" class="site-main" role="main">

            <!-- WordPress Loop -->
            <?php if ( have_posts() ) : ?>
                <div class="posts-list">
                    <?php while ( have_posts() ) : the_post(); ?>
                        <article id="post-<?php the_ID(); ?>"
                                 <?php post_class('post-card'); ?>>
                            <h2 class="entry-title">
                                <a href="<?php the_permalink(); ?>">
                                    <?php the_title(); ?>
                                </a>
                            </h2>
                            <div class="entry-summary">
                                <?php echo esc_html( usm_get_excerpt(25) ); ?>
                            </div>
                            <a href="<?php the_permalink(); ?>"
                               class="read-more-btn">Читать далее →</a>
                        </article>
                    <?php endwhile; ?>
                </div>
            <?php else : ?>
                <p>Записей не найдено.</p>
            <?php endif; ?>

        </main>

        <?php get_sidebar();  ?>
    </div>
</div>

<?php
get_footer();
```

---

## Шаг 3. Общие части шаблонов

Содержит всё содержимое страницы до начала основного контента: объявление DOCTYPE, тег `<head>` с функцией `wp_head()`, шапку сайта и навигационное меню.

```php
<!DOCTYPE html>
<html <?php language_attributes(); ?>>
<head>
    <meta charset="<?php bloginfo('charset'); ?>">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <?php wp_head(); ?> <!-- обязательно: подключает стили, скрипты WP -->
</head>

<body <?php body_class(); ?>>
<?php wp_body_open(); ?>

<header id="site-header" role="banner">
    <div class="header-inner">

        <div class="site-branding">
            <p class="site-title">
                <a href="<?php echo esc_url( home_url('/') ); ?>" rel="home">
                    <?php bloginfo('name'); ?>
                </a>
            </p>
            <p class="site-description">
                <?php bloginfo('description'); ?>
            </p>
        </div>

        <nav id="site-navigation" role="navigation">
            <?php wp_nav_menu([
                'theme_location' => 'primary',
                'menu_id'        => 'primary-menu',
            ]); ?>
        </nav>

    </div>
</header>
```

### 3.2 Файл `footer.php`

Содержит подвал сайта и обязательный вызов `wp_footer()`:

```php
<footer id="site-footer" role="contentinfo">
    <div class="footer-inner">

        <!-- Колонка 1: О сайте -->
        <div class="footer-col">
            <h4><?php bloginfo('name'); ?></h4>
            <p><?php bloginfo('description'); ?></p>
        </div>

        <!-- Колонка 2: Навигация -->
        <div class="footer-col">
            <h4>Навигация</h4>
            <?php wp_nav_menu(['theme_location' => 'footer']); ?>
        </div>

        <!-- Колонка 3: Последние записи -->
        <div class="footer-col">
            <h4>Последние записи</h4>
            <?php
            $recent = new WP_Query([
                'post_type'      => 'post',
                'posts_per_page' => 4,
            ]);
            if ( $recent->have_posts() ) :
                echo '<ul>';
                while ( $recent->have_posts() ) : $recent->the_post();
                    echo '<li><a href="' . get_the_permalink() . '">'
                        . get_the_title() . '</a></li>';
                endwhile;
                echo '</ul>';
                wp_reset_postdata();
            endif; ?>
        </div>

    </div>

    <div class="footer-bottom">
        <p>&copy; <?php echo date('Y'); ?> <?php bloginfo('name'); ?></p>
    </div>
</footer>

<?php wp_footer(); ?> <!-- ОБЯЗАТЕЛЬНО — подключает JS-скрипты WordPress -->
</body>
</html>
```

### 3.3 Вывод 5 последних записей

В `index.php` для вывода последних 5 записей используется пользовательский запрос `WP_Query`:

```php
<?php
$custom_query = new WP_Query([
    'post_type'      => 'post',
    'posts_per_page' => 5,        // количество записей
    'post_status'    => 'publish',
    'orderby'        => 'date',
    'order'          => 'DESC',   // от новых к старым
]);

if ( $custom_query->have_posts() ) :
    while ( $custom_query->have_posts() ) : $custom_query->the_post();
        echo '<h2><a href="' . get_the_permalink() . '">'
            . get_the_title() . '</a></h2>';
        echo '<p>' . get_the_excerpt() . '</p>';
    endwhile;
    wp_reset_postdata(); // сброс глобального поста — обязателен!
endif;
?>
```

---

## Шаг 4. Файл функций

### 4.1 Файл `functions.php`

Файл `functions.php` подключается WordPress автоматически при загрузке темы. В нём регистрируются все возможности темы.

#### Подключение стилей через `wp_enqueue_style()`

```php
<?php
function usm_theme_enqueue_assets() {

    // Подключаем основной файл style.css темы
    wp_enqueue_style(
        'usm-theme-style',               //  ID
        get_stylesheet_uri(),            // URL к style.css
        [],                              // зависимости
        wp_get_theme()->get('Version')   // версия для сброса кэша
    );

    wp_enqueue_style(
        'usm-google-fonts',
        'https://fonts.googleapis.com/css2?family=Merriweather&display=swap',
        [],
        null
    );


    if ( is_singular() && comments_open() && get_option('thread_comments') ) {
        wp_enqueue_script('comment-reply');
    }
}
add_action('wp_enqueue_scripts', 'usm_theme_enqueue_assets');
```

#### Настройки темы (Theme Support)

```php
function usm_theme_setup() {

    add_theme_support('title-tag');      
    add_theme_support('post-thumbnails'); 
    add_theme_support('automatic-feed-links'); 
    add_theme_support('html5', [
        'search-form', 'comment-form', 'comment-list',
    ]);

    register_nav_menus([
        'primary' => 'Главное меню',
        'footer'  => 'Меню в футере',
    ]);
}
add_action('after_setup_theme', 'usm_theme_setup');
```

#### Регистрация сайдбаров (виджет-зон)

```php
function usm_theme_register_sidebars() {
    register_sidebar([
        'name'          => 'Боковая панель',
        'id'            => 'sidebar-main',
        'before_widget' => '<div id="%1$s" class="sidebar-widget %2$s">',
        'after_widget'  => '</div>',
        'before_title'  => '<h3 class="widget-title">',
        'after_title'   => '</h3>',
    ]);
}
add_action('widgets_init', 'usm_theme_register_sidebars');
```

---

## Шаг 5. Дополнительные шаблоны

Отображает полный текст одной записи, навигацию между постами и блок комментариев.

```php
<?php get_header(); ?>

<div class="site-container">
    <div class="site-wrapper">
        <main class="site-main">

            <?php if ( have_posts() ) : while ( have_posts() ) : the_post(); ?>

                <article id="post-<?php the_ID(); ?>"
                         <?php post_class('single-post-wrap'); ?>>

                    <?php if ( has_post_thumbnail() ) : ?>
                        <div class="featured-image-wrap">
                            <?php the_post_thumbnail('full'); ?>
                        </div>
                    <?php endif; ?>

                    <header class="entry-header">
                        <h1 class="entry-title"><?php the_title(); ?></h1>
                        <div class="entry-meta">
                            <span>Автор: <?php the_author(); ?></span>
                            <span>Дата: <?php the_date(); ?></span>
                            <span>Категории: <?php the_category(', '); ?></span>
                        </div>
                    </header>

                    <div class="entry-content">
                        <?php the_content(); ?>
                    </div>

                </article>

                <nav class="post-navigation">
                    <?php
                    $prev = get_previous_post();
                    $next = get_next_post();
                    if ($prev) echo '<a href="' . get_permalink($prev->ID) . '">← ' . get_the_title($prev->ID) . '</a>';
                    if ($next) echo '<a href="' . get_permalink($next->ID) . '">' . get_the_title($next->ID) . ' →</a>';
                    ?>
                </nav>

                <!-- Комментарии -->
                <?php if ( comments_open() || get_comments_number() ) :
                    comments_template(); 
                endif; ?>

            <?php endwhile; endif; ?>

        </main>

        <?php get_sidebar(); ?>
    </div>
</div>

<?php get_footer(); ?>
```

Отличается от `single.php` тем, что не выводит категории, теги и навигацию между постами:

```php
<?php get_header(); ?>

<div class="site-container">
    <div class="site-wrapper">
        <main class="site-main">

            <?php if ( have_posts() ) : while ( have_posts() ) : the_post(); ?>

                <article id="post-<?php the_ID(); ?>"
                         <?php post_class('page-wrap'); ?>>

                    <header class="entry-header">
                        <h1 class="entry-title"><?php the_title(); ?></h1>
                        <div class="entry-meta">
                            <!-- Для страниц — только дата обновления -->
                            Обновлено: <?php the_modified_date(); ?>
                        </div>
                    </header>

                    <div class="entry-content">
                        <?php the_content(); ?>
                    </div>

                </article>

                <!-- Комментарии (если разрешены для страниц) -->
                <?php if ( comments_open() || get_comments_number() ) :
                    comments_template(); 
                endif; ?>

            <?php endwhile; endif; ?>

        </main>

        <?php get_sidebar(); ?>
    </div>
</div>

<?php get_footer(); ?>
```
Подключается в шаблонах функцией `get_sidebar()`:

```php
<aside id="secondary" role="complementary">

    <?php if ( is_active_sidebar('sidebar-main') ) :
        dynamic_sidebar('sidebar-main');
    else : ?>

        <!-- Статический контент, если виджеты не добавлены -->

        <div class="sidebar-widget">
            <h3 class="widget-title">Поиск</h3>
            <?php get_search_form(); ?>
        </div>

        <div class="sidebar-widget">
            <h3 class="widget-title">Последние записи</h3>
            <?php
            $recent = new WP_Query(['post_type' => 'post', 'posts_per_page' => 5]);
            if ( $recent->have_posts() ) :
                echo '<ul>';
                while ( $recent->have_posts() ) : $recent->the_post();
                    echo '<li><a href="' . get_the_permalink() . '">'
                        . get_the_title() . '</a></li>';
                endwhile;
                echo '</ul>';
                wp_reset_postdata();
            endif; ?>
        </div>

        <div class="sidebar-widget">
            <h3 class="widget-title">Категории</h3>
            <ul>
                <?php wp_list_categories([
                    'orderby'    => 'count',
                    'show_count' => true,
                    'title_li'   => '',
                ]); ?>
            </ul>
        </div>

        <div class="sidebar-widget">
            <h3 class="widget-title">Архив</h3>
            <ul>
                <?php wp_get_archives(['type' => 'monthly', 'limit' => 6]); ?>
            </ul>
        </div>

    <?php endif; ?>

</aside>
```

Подключается через `comments_template()` в `single.php` и `page.php`:

```php
<?php

if ( post_password_required() ) { return; }
?>

<section id="comments" class="comments-area">

    <?php if ( have_comments() ) : ?>

        <h2 class="comments-title">
            <?php comments_number('Нет комментариев', '1 комментарий', '% комментариев'); ?>
        </h2>

        <ol class="comment-list">
            <?php wp_list_comments([
                'style'      => 'ol',
                'short_ping' => true,
                'callback'   => 'usm_comment_template', 
            ]); ?>
        </ol>

    <?php endif; ?>

    <!-- Форма добавления комментария -->
    <?php comment_form([
        'title_reply'   => 'Оставить комментарий',
        'label_submit'  => 'Отправить',
    ]); ?>

</section>
```

Callback-функция для отрисовки каждого комментария:

```php
function usm_comment_template( $comment, $args, $depth ) {
    $GLOBALS['comment'] = $comment;
    ?>
    <li id="comment-<?php comment_ID(); ?>" <?php comment_class(); ?>>
        <div class="comment-body">

            <!-- Аватар и автор -->
            <div class="comment-author vcard">
                <?php echo get_avatar($comment, 48); ?>
                <cite class="fn"><?php comment_author_link(); ?></cite>
            </div>

            <!-- Дата -->
            <div class="comment-metadata">
                <time><?php comment_date('d.m.Y'); ?> в <?php comment_time('H:i'); ?></time>
            </div>

            <!-- Текст -->
            <div class="comment-content">
                <?php comment_text(); ?>
            </div>

            <!-- Кнопка "Ответить" -->
            <?php comment_reply_link(array_merge($args, [
                'depth'    => $depth,
                'max_depth'=> $args['max_depth'],
            ])); ?>

        </div>
    <?php
    // Не закрываем <li> — WordPress делает это сам
}
```

Используется для страниц категорий, тегов, архивов по датам и авторам:

```php
<?php get_header(); ?>

<div class="site-container">
    <div class="site-wrapper">
        <main class="site-main">

            <?php if ( have_posts() ) : ?>

                <!-- Заголовок архива (Category: PHP / Tag: WordPress / etc.) -->
                <header class="archive-header">
                    <?php the_archive_title('<h1 class="archive-title">', '</h1>'); ?>
                    <?php the_archive_description('<div class="archive-description">', '</div>'); ?>
                </header>

                <div class="posts-list">
                    <?php while ( have_posts() ) : the_post(); ?>
                        <article <?php post_class('post-card'); ?>>
                            <h2 class="entry-title">
                                <a href="<?php the_permalink(); ?>">
                                    <?php the_title(); ?>
                                </a>
                            </h2>
                            <div class="entry-summary">
                                <?php echo esc_html( usm_get_excerpt(20) ); ?>
                            </div>
                            <a href="<?php the_permalink(); ?>"
                               class="read-more-btn">Читать далее →</a>
                        </article>
                    <?php endwhile; ?>
                </div>

                <!-- Пагинация -->
                <?php the_posts_pagination([
                    'prev_text' => '← Предыдущая',
                    'next_text' => 'Следующая →',
                ]); ?>

            <?php else : ?>
                <p>Записей в этом архиве нет.</p>
            <?php endif; ?>

        </main>

        <?php get_sidebar(); ?>
    </div>
</div>

<?php get_footer(); ?>
```

---

## Шаг 6. Стилизация темы

Полная стилизация реализована в файле `style.css`. Ниже приведены ключевые блоки.

### Стили шапки (header)

```css
#site-header {
    background: var(--color-primary);
    color: var(--color-white);
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 10px rgba(0,0,0,0.2);
}

.header-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 18px 20px;
    max-width: var(--max-width);
    margin: 0 auto;
}

#site-navigation ul li a {
    color: rgba(255,255,255,0.85);
    padding: 8px 14px;
    border-radius: var(--radius);
    transition: background 0.2s, color 0.2s;
}

#site-navigation ul li a:hover {
    background: var(--color-accent);
    color: var(--color-white);
}
```

### Стили карточек записей

```css
.post-card {
    background: var(--color-white);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    padding: 28px 32px;
    border-left: 4px solid transparent;
    transition: box-shadow 0.25s ease, transform 0.25s ease;
}

.post-card:hover {
    box-shadow: 0 6px 20px rgba(0,0,0,0.14);
    transform: translateY(-2px);
    border-left-color: var(--color-accent);
}

.entry-title {
    font-family: var(--font-heading);
    font-size: 1.45rem;
    line-height: 1.3;
    margin-bottom: 12px;
}
```

### Стили боковой панели

```css
#secondary {
    width: var(--sidebar-width);
    flex-shrink: 0;
}

.sidebar-widget {
    background: var(--color-white);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    padding: 24px;
    margin-bottom: 24px;
}

.sidebar-widget .widget-title {
    font-family: var(--font-heading);
    font-size: 1rem;
    color: var(--color-primary);
    text-transform: uppercase;
    letter-spacing: 0.08em;
    padding-bottom: 10px;
    border-bottom: 2px solid var(--color-accent);
    margin-bottom: 16px;
}
```

### Стили подвала (footer)

```css
#site-footer {
    background: var(--color-primary);
    color: rgba(255,255,255,0.7);
    padding: 40px 20px;
}

.footer-inner {
    max-width: var(--max-width);
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 40px;
}

.footer-bottom {
    max-width: var(--max-width);
    margin: 28px auto 0;
    padding-top: 20px;
    border-top: 1px solid rgba(255,255,255,0.12);
    text-align: center;
    font-size: 0.82rem;
    color: rgba(255,255,255,0.45);
}
```

### Адаптивность (Responsive)

```css
@media (max-width: 900px) {
    .site-wrapper {
        flex-direction: column; /* сайдбар уходит под контент */
    }

    #secondary {
        width: 100%;
    }

    .footer-inner {
        grid-template-columns: 1fr 1fr;
    }
}

@media (max-width: 600px) {
    .header-inner {
        flex-direction: column;
        gap: 14px;
        text-align: center;
    }

    .footer-inner {
        grid-template-columns: 1fr;
    }
}
```

---

## Шаг 7. Скриншот темы

В папку темы добавлен файл `screenshot.png` размером **1200×900 пикселей**. WordPress отображает его в разделе **Внешний вид → Темы** как превью темы.

Файл должен быть в формате PNG или JPG и располагаться в корне папки темы:

```
usm-theme/
└── screenshot.png   ← 1200×900px
```

---

## Шаг 8. Активация темы

1. Зайти в **Консоль WordPress → Внешний вид → Темы**
2. Найти тему **USM Theme** и нажать **Активировать**
3. Открыть сайт и проверить отображение

---

## Ответы на контрольные вопросы

### 1. Какие два файла являются обязательными для любой темы WordPress?

Обязательных файла два:

- **`style.css`** — должен содержать заголовочный комментарий с метаданными темы (название, автор, версия и т.д.). Без него WordPress не распознает папку как тему.
- **`index.php`** — главный резервный шаблон. WordPress использует его, если не найден более подходящий шаблон (например, `single.php` или `page.php`).

### 2. Как подключаются общие части шаблонов (header, footer, sidebar)?

Общие части подключаются с помощью специальных функций-хелперов WordPress:

```php
get_header();   // подключает header.php
get_footer();   // подключает footer.php
get_sidebar();  // подключает sidebar.php
```

Также существуют функции для подключения произвольных шаблонов:

```php
get_template_part('template-parts/content', 'post');
```

### 3. Чем отличаются `index.php`, `single.php` и `page.php`?

| Файл | Когда используется | Особенности |
|---|---|---|
| `index.php` | Резервный шаблон для любого запроса, если нет более точного | Самый общий, показывает список записей |
| `single.php` | Один пост (тип `post`) | Полный текст, категории, теги, навигация prev/next, комментарии |
| `page.php` | Статическая страница (тип `page`) | Нет категорий и тегов, нет навигации между постами |

WordPress выбирает шаблон по **иерархии шаблонов** — от наиболее конкретного к наиболее общему. Например, для поста: `single-post-{slug}.php` → `single-post.php` → `single.php` → `index.php`.

### 4. Зачем нужен файл `functions.php` в теме?

`functions.php` — это файл с PHP-кодом, который WordPress автоматически подключает при загрузке темы. Он используется для:

- **Подключения стилей и скриптов** через `wp_enqueue_style()` и `wp_enqueue_script()` — единственный правильный способ добавить ресурсы в тему
- **Объявления возможностей темы** через `add_theme_support()` (миниатюры, меню, HTML5 и т.д.)
- **Регистрации навигационных меню** через `register_nav_menus()`
- **Регистрации виджет-зон** через `register_sidebar()`
- **Определения вспомогательных функций** (хелперов), используемых в шаблонах
- **Добавления хуков и фильтров** через `add_action()` и `add_filter()`

```php

function usm_theme_setup() {
    add_theme_support('title-tag');
    add_theme_support('post-thumbnails');
    register_nav_menus(['primary' => 'Главное меню']);
}
add_action('after_setup_theme', 'usm_theme_setup');
```
