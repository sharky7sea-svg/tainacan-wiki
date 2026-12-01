# 設定ページへのオプションの追加

Tainacan（バージョン1.0.0以降）は、開発者がTainacanの設定ページに独自のオプションを追加するための、簡潔な方法を提供しています。WordPressのオプションの登録とUIの作成を自動的に処理するため、コードを重複させずに設定を拡張できます。

![このチュートリアルで登録した項目が設定ページに表示されている例。](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/creating-options-in-the-settings-page.png)

## 動作の仕組み

Tainacanの設定の仕組みは、シングルトンとして呼び出せる`\Tainacan\Settings`クラスを中心に構築されています。`create_tainacan_setting()`メソッドは、内部で次を処理します。

1. **WordPressのオプションの登録**: `register_setting()`を呼び出し、データベースのオプションを作成します。
2. **設定フィールドの作成**: `add_settings_field()`を呼び出し、フォームフィールドを追加します。
3. **UIの描画**: 組み込みのコールバックを使い、フォームの要素を描画します。
4. **データのサニタイズ**: 利用者の入力にサニタイズ用のコールバックを適用します。

WordPressがオプションの登録や設定フィールドをどのように扱うかを詳しく理解するには、公式ドキュメントを参照してください。

- [Settings APIの概要](https://developer.wordpress.org/plugins/settings/settings-api/)
- [register_setting()](https://developer.wordpress.org/reference/functions/register_setting/)
- [add_settings_field()](https://developer.wordpress.org/reference/functions/add_settings_field/)

> [!NOTE]
> これらは通常、プラグイン全体、さらにはWebサイト全体で利用する汎用のオプションです。そのため、WordPressのOptions APIを使って保存します。一方で、コレクション、アイテム、メタデータなど、Tainacanの特定のエンティティに結び付いた追加データを保存したい場合もあるでしょう。その場合は、[管理画面のフォームフック](/ja/dev/admin-form-hooks.md)のドキュメントで、それぞれの管理フォームにフィールドを追加する方法を確認してください。

## 基本的な使い方

### 手順1 設定の初期化へのフック

```php
add_action('admin_init', 'your_plugin_settings_init');

function your_plugin_settings_init() {
    // Your settings will be added here
}
```

### 手順2 設定セクションの作成

既存のセクション（`tainacan_settings_search_and_performance`、`tainacan_settings_input_fields`、`tainacan_settings_theme_templates`、`tainacan_settings_items_list_defaults`など）を使う場合は、この手順を省略できます。

```php
function your_plugin_settings_init() {
    // Add a new section to the Tainacan settings page
    add_settings_section(
        'your_plugin_settings_section',            // Section ID
        __('Your Plugin Settings', 'your-plugin'), // Section title
        'your_section_description_callback',       // Description callback
        'tainacan_settings'                        // Page (always 'tainacan_settings')
    );
    
    // Add your settings here
    // ...
}
```

### 手順3 設定の登録

```php
function your_plugin_settings_init() {
    // Section 'your_plugin_settings_section' added above
    //...
    
    // Get the Tainacan Settings instance
    $tainacan_settings = \Tainacan\Settings::get_instance();
    
    // Register a simple text field
    $tainacan_settings->create_tainacan_setting([
        'id' => 'your_text_option',
        'title' => __('Your Text Option', 'your-plugin'),
        'section' => 'your_plugin_settings_section',
        'type' => 'string',
        'input_type' => 'text',
        'description' => __('Description of what this option does.', 'your-plugin'),
        'default' => 'default value'
    ]);
    
    // Register a checkbox
    $tainacan_settings->create_tainacan_setting([
        'id' => 'your_checkbox_option',
        'title' => __('Enable Feature', 'your-plugin'),
        'section' => 'your_plugin_settings_section',
        'type' => 'boolean',
        'input_type' => 'checkbox',
        'label' => __('Check this to enable the feature', 'your-plugin'),
        'description' => __('This will enable additional functionality.', 'your-plugin'),
        'default' => false
    ]);
}
```

> [!NOTE] `type`はデータ型、`input_type`はHTML要素の種類を指すことに注意してください。詳しくは[利用できる設定の種類](#利用できる設定の種類)を参照してください。

### 手順4 セクションの説明の追加（任意）

```php
function your_section_description_callback() {
    echo '<p class="settings-section-description">';
    _e('Configure your plugin settings below. These options will affect how your plugin behaves.', 'your-plugin');
    echo '</p>';
}
```

## 全体の実装例

Tainacanに独自の設定を追加する、全体が動作する例を示します。

```php
<?php
/*
Plugin Name: Your Tainacan Plugin
Description: Adds custom settings to Tainacan
Version: 1.0.0
*/

if (!defined('ABSPATH')) {
    exit;
}

class Your_Tainacan_Plugin_Settings {
    
    public function __construct() {
        add_action('admin_init', [$this, 'init_settings']);
    }
    
    public function init_settings() {
        // Add custom section
        add_settings_section(
            'your_plugin_settings',
            __('Your Plugin Settings', 'your-plugin'),
            [$this, 'section_description'],
            'tainacan_settings'
        );
        
        // Get Tainacan Settings instance
        $tainacan_settings = \Tainacan\Settings::get_instance();
        
        // Text field example
        $tainacan_settings->create_tainacan_setting([
            'id' => 'custom_api_endpoint',
            'title' => __('Custom API Endpoint', 'your-plugin'),
            'section' => 'your_plugin_settings',
            'type' => 'string',
            'input_type' => 'url',
            'description' => __('Enter the URL for your custom API endpoint.', 'your-plugin'),
            'default' => 'https://api.example.com'
        ]);
        
        // Number field example
        $tainacan_settings->create_tainacan_setting([
            'id' => 'max_collections_per_page',
            'title' => __('Maximum Collections Per Page', 'your-plugin'),
            'section' => 'your_plugin_settings',
            'type' => 'integer',
            'input_type' => 'number',
            'input_attrs' => 'min=1 max=100',
            'description' => __('Set the maximum number of collections to display per page (1-100).', 'your-plugin'),
            'default' => 20
        ]);
        
        // Select field example
        $tainacan_settings->create_tainacan_setting([
            'id' => 'display_mode',
            'title' => __('Display Mode', 'your-plugin'),
            'section' => 'your_plugin_settings',
            'type' => 'string',
            'input_type' => 'select',
            'input_inner_html' => '
                <option value="grid">Grid View</option>
                <option value="list">List View</option>
                <option value="table">Table View</option>
            ',
            'description' => __('Choose how items should be displayed by default.', 'your-plugin'),
            'default' => 'grid'
        ]);
        
        // More complex, multiple checkbox example
        $tainacan_settings->create_tainacan_setting([
            'id' => 'enabled_features',
            'title' => __('Enabled Features', 'your-plugin'),
            'section' => 'your_plugin_settings',
            'type' => 'array',
            'input_type' => 'checkbox',
            'label' => [
                'search' => __('Advanced Search', 'your-plugin'),
                'filters' => __('Custom Filters', 'your-plugin'),
                'export' => __('Data Export', 'your-plugin'),
                'analytics' => __('Usage Analytics', 'your-plugin')
            ],
            'default' => [ 'search', 'filters' ],
            'description' => __('Select which features should be enabled.', 'your-plugin'),
            'sanitize_callback' => function( $input ) {
				return is_array( $input )
					? array_map( 
						'sanitize_text_field', 
						array_filter( 
							$input, 
							function($value) { 
								return in_array($value,  [ 'search', 'filters', 'export', 'analytics' ]);
							} 
						) 
					)
					: [];
			},
        ]);
    }
    
    public function section_description() {
        echo '<p class="settings-section-description">';
        _e('Configure your plugin settings. These options will customize how your plugin integrates with Tainacan.', 'your-plugin');
        echo '</p>';
    }
}

// Initialize the settings
new Your_Tainacan_Plugin_Settings();
```

## 利用できる設定の種類

<div class="two-columns-list">

### 入力の種類

- **`text`** - 1行のテキスト入力
- **`textarea`** - 複数行のテキスト入力
- **`email`** - メールアドレスの入力
- **`url`** - URLの入力
- **`number`** - 数値の入力
- **`password`** - パスワードの入力
- **`checkbox`** - 単一または複数のチェックボックス
- **`radio`** - ラジオボタンのグループ
- **`select`** - ドロップダウンによる選択
- **`color`** - 色の選択
- **`date`** - 日付の選択
- **`range`** - 範囲を指定するスライダー

</div>

<div class="two-columns-list">

### データ型

- **`string`** - テキストデータ
- **`boolean`** - true/falseの値
- **`integer`** - 整数
- **`number`** - 小数
- **`array`** - 値の配列
- **`object`** - オブジェクトのデータ

</div>

## 応用機能

### 条件付きフィールド

`input_disabled`を使い、ほかの設定値などの条件に応じてフィールドを無効にできます。

```php
$tainacan_settings->create_tainacan_setting([
    'id' => 'conditional_option',
    'title' => __('Conditional Option', 'your-plugin'),
    'section' => 'your_plugin_settings',
    'type' => 'string',
    'input_type' => 'text',
    'input_disabled' => get_option('tainacan_option_something', 'no'), // That 'something' option is set to no, so we don't want to enable changing this.
    'description' => __('This field is only editable by administrators.', 'your-plugin')
]);
```

### 値の固定

定数を優先したい場合などには、`input_disabled`と`forced_value`を組み合わせ、利用者の入力をあらかじめ定めた値で上書きできます。

```php
$tainacan_settings->create_tainacan_setting([
    'id' => 'readonly_option',
    'title' => __('Read-only Option', 'your-plugin'),
    'section' => 'your_plugin_settings',
    'type' => 'string',
    'input_type' => 'text',
    'input_disabled' => defined('MY_CONSTANT_WINS_OVER_USER'),
    'default' => defined('MY_CONSTANT_WINS_OVER_USER') ? MY_CONSTANT_WINS_OVER_USER : '',
    'forced_value' => defined('MY_CONSTANT_WINS_OVER_USER') ? MY_CONSTANT_WINS_OVER_USER : '',
    'description' => __('This option may be override by the system.', 'your-plugin')
]);
```

### 独自のサニタイズ

独自のサニタイズ用コールバックを使用します。

```php
$tainacan_settings->create_tainacan_setting([
    'id' => 'custom_sanitized_option',
    'title' => __('Custom Sanitized Option', 'your-plugin'),
    'section' => 'your_plugin_settings',
    'type' => 'string',
    'input_type' => 'text',
    'sanitize_callback' => function($input) {
        // Custom sanitization logic
        return strtoupper(sanitize_text_field($input));
    },
    'description' => __('This value will be converted to uppercase.', 'your-plugin')
]);
```

## 設定の取得

### オプション値の取得

> **重要: `create_tainacan_setting()`で登録したすべてのオプションには、データベース内で自動的に`'tainacan_option_'`という接頭辞が付けられます。**
> つまり、次のようになります。
> - `'id' => 'my_setting'`としてオプションを登録した場合、
> - `wp_options`テーブルに保存される実際のオプション名は、`'tainacan_option_my_setting'`になります。
> - `get_option()`、`update_option()`などを呼び出す際は、接頭辞を含む完全な名前を使用する必要があります。

```php
// Get the option value (note the prefix!)
$api_endpoint = get_option('tainacan_option_custom_api_endpoint', 'default_value');

// Get with default fallback
$max_collections = get_option('tainacan_option_max_collections_per_page', 20);

// Get array option
$enabled_features = get_option('tainacan_option_enabled_features', []);
```

## トラブルシューティング

### よくある問題

1. **設定が表示されない**: `admin_init`にフックし、正しいページスラッグ（`tainacan_settings`）を使っているか確認してください。

2. **値が保存されない**: サニタイズ用コールバックが有効なデータを返しているか確認してください。`get_option`を呼び出すときは、設定IDに`'tainacan_option_'`という接頭辞を付ける必要があることを忘れないでください。

3. **UIが描画されない**: `create_tainacan_setting()`を呼び出す前に、TainacanのSettingsクラスが利用できるか確認してください。

4. **権限エラー**: 設定にアクセスする利用者が、`manage_options`権限を持っているか確認してください。

## まとめ

Tainacanの設定の仕組みは、管理インターフェースを拡張するための強力で柔軟な方法です。`create_tainacan_setting()`を使うことで、WordPressの標準との完全な互換性を維持しながら、最小限のコードで整った設定フォームを作成できます。

主な利点は次のとおりです。
- **UIの自動生成** - HTMLのフォームを書く必要がありません。
- **組み込みの検証** - WordPressのサニタイズ関数を含みます。
- **統一されたスタイル** - Tainacanの管理インターフェースに合った見た目になります。
- **保守のしやすさ** - 設定を一元管理できます。

詳しくは、[WordPress Settings APIのドキュメント](https://developer.wordpress.org/plugins/settings/)と、[Tainacan本体のSettingsクラス](https://github.com/tainacan/tainacan/blob/master/src/views/settings/class-tainacan-settings.php)を参照してください。プラグインの拡張APIの全体像は、[プラグイン開発ガイドライン](/ja/dev/plugin-development-guidelines.md)で説明しています。
