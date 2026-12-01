# Tainacanの管理ページの作成

Tainacan 1.0.0では、Tainacanの管理インターフェースに統合された独自の管理ページを、開発者が作成するための仕組みが導入されました。この仕組みはWordPressの推奨事項に従っており、プラグイン開発者にとって慣れた方法で開発できます。

## サンプルプラグイン

全体が動作する例は、[Tainacanのサンプルプラグイン](https://github.com/tainacan/tainacan-sample-plugin)を参照してください。このドキュメントで扱うすべての概念を示しています。Tainacanの管理画面内にページを作成し、新しい開発ツールである`wp-scripts`を使って、フロントエンドの`.js`や`.scss`をコンパイルする基本的なビルドの仕組みも備えています。

![サンプルプラグインで作成した管理ページの例。](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/creating-tainacan-admin-pages.png)

## 概要

Tainacanの管理ページの仕組みは、独自の管理インターフェースを作るための基盤となる抽象クラス`\Tainacan\Pages`を中心に構築されています。このクラスを継承すると、ページは次のものを自動的に引き継ぎます。

- Tainacanのナビゲーション用サイドバーとレイアウト
- 統一されたスタイルとテーマの適用
- 利用者の設定の管理
- アセットの読み込みと管理
- WordPressの管理画面との統合

## 基本概念

### 1. Pages基底クラス

抽象クラス`\Tainacan\Pages`は、Tainacanのすべての管理ページの基盤です。次の機能を提供します。

- **ナビゲーションとの統合**: Tainacanのサイドバーナビゲーションに自動的に統合します。
- **アセット管理**: CSSとJavaScriptの読み込み機能を備えています。
- **利用者の設定**: Tainacanの利用者設定の仕組みにアクセスできます。
- **管理画面UIのオプション**: 管理インターフェースのさまざまな要素を制御できます。
- **WordPressとの統合**: WordPressの管理画面のフックと円滑に連携します。

### 2. 必須のメソッド

`\Tainacan\Pages`を継承するクラスは、必ず次を実装する必要があります。

- `get_page_slug()`: ページの一意な識別子を返します。
- `render_page_content()`: ページのメインコンテンツを描画します。

### 3. 任意のメソッド

次のメソッドをオーバーライドして、動作をカスタマイズできます。

- `add_admin_menu()`: メニュー項目を登録します。
- `admin_enqueue_css()`: 独自のCSSを読み込みます。
- `admin_enqueue_js()`: 独自のJavaScriptを読み込みます。
- `load_page()`: ページ固有の読み込み処理を扱います。

## 実装ガイド

### 手順1 プラグインの構成

次の構成でプラグインを作成します。

```
your-plugin/
├── your-plugin.php
├── class-your-plugin.php
├── page.php
├── src/
│   ├── index.js
│   └── index.scss
├── build/
├── package.json
└── build.sh
```

### 手順2 メインのプラグインファイル

```php
<?php
/*
Plugin Name: Your Tainacan Plugin
Plugin URI: https://your-site.com/
Description: Your plugin description
Author: Your Name
Version: 1.0.0
Requires at least: 6.5
Tested up to: 6.7
Requires PHP: 7.0
Stable tag: 1.0.0
Text Domain: your-plugin
License: GPLv2 or later
Requires Plugins: tainacan
*/

if (!defined('ABSPATH')) {
    exit; // Avoid direct access
}

add_action('plugins_loaded', function() {
    if (class_exists('\Tainacan\Pages')) {
        require_once(__DIR__ . '/class-your-plugin.php');
        $Your_Plugin = \Tainacan\Your_Plugin::get_instance();
    } else {
        add_action('admin_notices', function() {
            echo '<div class="notice notice-error is-dismissible"><p>' . 
                 __('Your Plugin requires Tainacan plugin with version greater than or equal to 1.0.0 to be installed and activated.', 'your-plugin') . 
                 '</p></div>';
        });
    }
});
```

### 手順3 メインクラスの実装

```php
<?php

namespace Tainacan;

class Your_Plugin extends \Tainacan\Pages {
    use \Tainacan\Traits\Singleton_Instance;

    /**
     * Define the unique page slug for your admin page
     */
    protected function get_page_slug() : string {
        return 'your_plugin_page';
    }

    /**
     * Initialize the plugin
     */
    public function init() {
        parent::init();
        // Add your custom initialization logic here
    }

    /**
     * Register the admin menu item
     */
    public function add_admin_menu() {
        $page_suffix = add_submenu_page(
            $this->tainacan_root_menu_slug,        // Parent menu (Tainacan root)
            __('Your Plugin', 'your-plugin'),      // Page title
            '<span class="icon">' . $this->get_svg_icon('star') . '</span>' . 
            '<span class="menu-text">' . __('Your Plugin', 'your-plugin') . '</span>', // Menu text
            'read',                                // Capability required
            $this->get_page_slug(),                // Menu slug
            array(&$this, 'render_page'),          // Callback function
            3                                      // Position in menu
        );
        
        // Hook to load page-specific assets
        add_action('load-' . $page_suffix, array(&$this, 'load_page'));
    }

    /**
     * Load page-specific CSS
     */
    function admin_enqueue_css() {
        $asset_file = include(plugin_dir_path(__FILE__) . 'build/index.asset.php');
        
        wp_enqueue_style(
            'your-plugin-page',
            plugins_url('build/index.css', __FILE__),
            $asset_file['dependencies'],
            $asset_file['version']
        );
    }

    /**
     * Load page-specific JavaScript
     */
    function admin_enqueue_js() {
        $asset_file = include(plugin_dir_path(__FILE__) . 'build/index.asset.php');
        
        wp_enqueue_script(
            'your-plugin-page',
            plugins_url('build/index.js', __FILE__),
            $asset_file['dependencies'],
            $asset_file['version'],
            true
        );
    }

    /**
     * Render the main page content
     */
    public function render_page_content() {
        require_once('page.php');
    }
}
```

### 手順4 ページのテンプレート

```php
<div class="wrap tainacan-page-container-content">
    <div class="tainacan-fixed-subheader">
        <h1 class="tainacan-page-title">
            <?php _e('Your Plugin Page', 'your-plugin'); ?>
        </h1>
    </div>
    
    <div class="your-plugin-content">
        <?php _e('This is your custom plugin page content.', 'your-plugin'); ?>
        
        <!-- Add your custom HTML, forms, tables, etc. here -->
        <div class="your-custom-section">
            <h2><?php _e('Custom Section', 'your-plugin'); ?></h2>
            <p><?php _e('This is where you can add your custom functionality.', 'your-plugin'); ?></p>
        </div>
    </div>
</div>
```

### 手順5 フロントエンドのアセット

#### SCSS (src/index.scss)

```scss
/**
 * Your Plugin Styles
 */
.your-plugin-content {
    padding: 20px;
    
    .your-custom-section {
        background: #fff;
        border: 1px solid #ddd;
        border-radius: 4px;
        padding: 20px;
        margin-top: 20px;
        
        h2 {
            margin-top: 0;
            color: #333;
        }
    }
}
```

#### JavaScript (src/index.js)

```javascript
import './index.scss';

document.addEventListener("DOMContentLoaded", () => {
    console.log("Your Plugin Loaded");
    
    // Add your custom JavaScript functionality here
    // You can interact with Tainacan's global objects:
    // - tainacan_user: User data and capabilities
    // - tainacan_plugin: Plugin configuration and settings
});
```

### 手順6 ビルドの設定

#### package.json

```json
{
  "name": "your-tainacan-plugin",
  "version": "1.0.0",
  "description": "Your Tainacan plugin description",
  "scripts": {
    "build": "wp-scripts build",
    "start": "wp-scripts start",
    "lint": "wp-scripts lint-js",
    "format": "wp-scripts format-js"
  },
  "devDependencies": {
    "@wordpress/scripts": "^30.11.0"
  }
}
```

#### build.sh

```bash
echo "Building Your Plugin..."
cd ./your-plugin
npm install
npm run build
cd ../

if [ -z "$1" ]
then
    echo "Build complete!"
else
    echo "Moving files to destination folder: $1"
    rm -rf $1/your-plugin
    cp -r ./your-plugin $1
    echo "Cleaning build files..."
    rm -f $1/your-plugin/package.json
    rm -f $1/your-plugin/package-lock.json
    rm -rf $1/your-plugin/node_modules
    rm -rf $1/your-plugin/src
    echo "Build complete!"
fi
```

## 応用機能

### 1. メニューの配置

Tainacanの管理メニュー内で、ページを表示する位置を制御します。

```php
public function add_admin_menu() {
    // Add to root level (main Tainacan menu)
    $page_suffix = add_submenu_page(
        $this->tainacan_root_menu_slug,    // Root level
        __('Your Plugin', 'your-plugin'),
        __('Your Plugin', 'your-plugin'),
        'read',
        $this->get_page_slug(),
        array(&$this, 'render_page'),
        3  // Position: 1=Home, 2=Repository, 3=Collections, etc.
    );
    
    // Or add to "Others" menu (collapsible section)
    $page_suffix = add_submenu_page(
        $this->tainacan_other_links_slug,  // Others menu
        __('Your Plugin', 'your-plugin'),
        __('Your Plugin', 'your-plugin'),
        'read',
        $this->get_page_slug(),
        array(&$this, 'render_page')
    );
}
```

### 2. 独自のアイコン

Tainacanに組み込まれたSVGアイコンを使用するか、独自のアイコンを追加します。

```php
// Use built-in icons
$this->get_svg_icon('star')      // Star icon
$this->get_svg_icon('home')      // Home icon
$this->get_svg_icon('settings')  // Settings icon

// Add custom icons via filter
add_filter('tainacan-svg-icons-folder-path', function($path) {
    return plugin_dir_path(__FILE__) . 'assets/icons/';
});
```

## 推奨事項

### 命名規則

- 意味の分かるクラス名を使ってください: `class Tainacan_Your_Plugin extends \Tainacan\Pages`
- ファイル名の付け方を統一してください: `class-tainacan-your-plugin.php`
- 一意のページスラッグを使ってください: `your_plugin_page`

WordPressの開発に関するほかの推奨事項は、[WordPressのコーディング規約](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/)と[プラグイン開発ハンドブック](https://developer.wordpress.org/plugins/)を参照してください。

## トラブルシューティング

### よくある問題

1. **メニューにページが表示されない**: Tainacanが有効になっており、バージョンが1.0.0以降であるか確認してください。
2. **アセットが読み込まれない**: `load_page()`フックが正しく設定されているか確認してください。
3. **アクセスが拒否される**: 利用者の権限とnonceの検証を確認してください。
4. **スタイルの問題**: CSSがTainacanのクラスの命名規則に従っているか確認してください。

## まとめ

Tainacanの管理ページの仕組みは、管理インターフェースを拡張する方法を提供します。このドキュメントで示した実装パターンや推奨事項に従えば、Tainacanの操作環境に統合された管理ページを作成できます。

次の点を忘れないでください。
- 常に`\Tainacan\Pages`クラスを継承する。
- 必須の抽象メソッドを実装する。
- WordPressとTainacanのコーディング規約に従う。
- 異なるユーザーロールや権限で十分にテストする。
- 利用者向けの適切なドキュメントを用意する。

追加の説明や使用例は、[TainacanのドキュメントWiki](https://wiki.tainacan.org/)で確認するか、[Tainacanのコミュニティ](https://tainacan.org/community/)に参加してください。プラグインを使う場面やAPIの選び方を広く把握するには、[プラグイン開発ガイドライン](/ja/dev/plugin-development-guidelines.md)を参照してください。
