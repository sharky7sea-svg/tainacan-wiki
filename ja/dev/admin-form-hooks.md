# 管理画面のフォームフック

<div style="position: relative; z-index: 1;">

![Tainacan Interfaceテーマが登録した追加オプションを表示しているコレクションのフォーム。](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/admin-form-hooks-1.png ':size=450 :class=alignright')

</div>

管理画面のフォームフックは、*Tainacanのエンティティ*に機能を追加したい開発者のための強力な仕組みです。

> [!NOTE]
> 似た概念に[設定オプション](/ja/dev/creating-options-in-the-settings-page.md)があります。これは、WordPressのOptions APIを使って設定ページにオプションを追加する方法です。そのオプションは、プラグイン全体、さらにはサイト全体で利用できるものとして作成・保存されます。

一方、**Tainacanの管理画面のフォームフック**では、*Tainacanのエンティティ*のいずれかに結び付いたデータ、つまりコレクション、タクソノミー、アイテムなどの新しい情報を保存します。データは各エンティティのREST APIから取得でき、Tainacanの管理画面にある対応するフォームの、専用の灰色のボックス内で編集できます。

> 管理画面のフォームフックの典型的な用途は、テーマのオプションです。たとえば、**Tainacan Interface**テーマはコレクションのフォームにオプションを追加し、各コレクションページのメタデータセクションのレイアウトや、ヘッダーバナーの色を利用者がカスタマイズできるようにしています。**これらは各コレクションに属するオプションですが、テーマのコードによって定義・使用されます**。

## 利用可能なフォームフック

使い方を説明する前に、Tainacanの管理画面で利用できるフォームフックを確認しましょう。

| エンティティ名 | エンティティのフォーム | 利用可能な配置位置 |
| --- | --- | --- |
| コレクション | `collection` | `begin-left` `begin-right` `end-left` `end-right` |
| アイテム | `item` | `begin-left` `begin-right` `end-left` `end-right` |
| メタデータセクション | `metadataSection` | `begin-left` `end-left` |
| メタデータ | `metadatum` | `begin-left` `end-left` |
| フィルター | `filter` | `begin-left` `end-left` |
| タクソノミー | `taxonomy` | `begin-left` `end-left` |
| タクソノミーのターム | `term` | `begin-left` `end-left` |
| ユーザーロール | `role` | `begin-left` `begin-right` `end-left` `end-right` |

位置そのものは、コード内で固定されています。たとえば、コレクションの`begin-left`にオプションを挿入すると、コレクションのフォームの「名前」と「説明」の間に表示されます。

## 動作の仕組み

フォームフックの仕組みは、主に次の4つの要素で構成されています。

1. **フックの登録** - Tainacanにフォームフックを登録します。
2. **フォームの描画** - HTMLのフォームフィールドを作成します。値は管理画面UIが自動的に設定します。
3. **データの保存** - フォーム送信時に独自のデータを保存する処理を行います。
4. **APIとの連携** - REST APIを通じて独自のフィールドを公開します。

> **重要**: 作成したフォームフィールドは、Tainacanの管理画面のVue.jsインターフェース内で描画されます。既存のエンティティを編集する際は、管理画面UIがデータベース内の現在の値をフォームフィールドに自動的に設定します。HTML内でフォームの値を手動で取得・設定する必要はありません。

## 基本的な実装

### 手順1 フッククラスの作成

```php
<?php
/**
 * Example: Adding a custom field to collections
 */
class My_Collection_Hooks {
    
    // Define your custom field meta key
    public $custom_field_key = 'my_custom_collection_field';
    
    public function __construct() {
        // Register the form hook
        add_action('tainacan-register-admin-hooks', array($this, 'register_hook'));
        
        // Save data when collection is created/updated
        add_action('tainacan-insert-tainacan-collection', array($this, 'save_data'));
        
        // Add custom field to REST API response
        add_filter('tainacan-api-response-collection-meta', array($this, 'add_meta_to_response'), 10, 2);
    }
    
    // Continue with other methods...
}
```

クラスを使う方法を選ぶかどうかは自由です。ただし、クラスを使わない場合は、`add_action('tainacan-register-admin-hooks', 'register_hook');`のように、関数名を直接指定することを覚えておいてください。

### 手順2 フォームフックの登録

```php
public function register_hook() {
    if (function_exists('tainacan_register_admin_hook')) {
        tainacan_register_admin_hook(
            'collection',                    // Entity type: 'collection', 'item', 'taxonomy', etc.
            array($this, 'form'),           // Callback function that renders the form
            'end-right'                     // Position: 'end-right', 'end-left', 'begin-right', 'begin-left'
        );
    }
}
```

Tainacanが有効になっていれば、`tainacan_register_admin_hook`は公開され、利用できるはずです。この関数の応用的な使い方は、後述の[条件付きフック](#条件付きフック)を参照してください。

### 手順3 フォームフィールドの作成

```php
<?php

public function form() {
    if (!function_exists('tainacan_get_api_postdata')) {
        return '';
    }
    
    ob_start();
    ?>
    <div class="field tainacan-collection--section-header">
        <h4><?php _e('My Custom Settings', 'my-plugin'); ?></h4>
        <hr>
    </div>
    
    <div class="field">
        <label class="label"><?php _e('Custom Field', 'my-plugin'); ?></label>
        <div class="control">
            <input 
                type="text" 
                name="<?php echo esc_attr($this->custom_field_key); ?>"
                class="input"
                placeholder="<?php esc_attr_e('Enter your custom value', 'my-plugin'); ?>"
            />
        </div>
        <p class="help"><?php _e('This is a custom field for collections.', 'my-plugin'); ?></p>
    </div>
    <?php
    
    return ob_get_clean();
}
```

必須ではありませんが、このテンプレートをこれらのクラスとともに使うことを勧めます。

管理画面のフォームフックに見出しを追加すると、そのフィールドがプラグインやテーマによって追加されており、それを無効にするとオプションも表示されなくなることを、利用者に分かりやすく伝えられます。また、これらのフィールドは、フォームのほかの部分と少し動作が異なる場合があることも伝えやすくなります。たとえば、アイテムのフォームは入力中にメタデータの値を保存しますが、追加したフィールドはそうではありません。

さらに、`field`、`control`、`input`などの[Bulma](https://bulma.io/)のクラスを使えば、フォームの見た目をTainacanの管理画面UIになじませることができます。

> [!NOTE]
> 分かりにくい点の1つは、`<input>`要素の値を定義していないことです。これは、**この場所ではコレクションのオブジェクトにアクセスできない**ためです。ここで作るのは、Tainacanの管理画面のVueコンポーネントに渡すHTMLテンプレートにすぎません。そのコンポーネントがHTMLを描画し、フィールドの`name`属性に基づいて正しい値を設定します。

### 手順4 独自データの保存

```php
public function save_data($object) {
    if (!function_exists('tainacan_get_api_postdata')) {
        return;
    }
    
    $post = tainacan_get_api_postdata();
    
    // Check if user can edit this collection
    if ($object->can_edit() && isset($post->{$this->custom_field_key})) {
        update_post_meta(
            $object->get_id(), 
            $this->custom_field_key, 
            $post->{$this->custom_field_key}
        );
    }
}
```

データの保存先は、自分で決められます。最も一般的な方法は、`'tainacan-insert-tainacan-<entity-name>'`アクションを使い、データを`post_meta`として保存することです。このアクションは、その名前にかかわらず、エンティティを作成・更新するたびに実行されます。また、この場所で受信した値をサニタイズしてから、`update_post_meta`の第3引数に渡すことも考えられます。WordPressの投稿メタについて詳しくは、[こちらの記事](https://developer.wordpress.org/plugins/metadata/managing-post-metadata/)を参照してください。

> [!NOTE]
> `post_meta`を使用しない例の1つは、ユーザーロールのフォームです。ロールに関する独自データを保存する標準テーブルはないため、ロールの一覧を含む配列を持つ`wp_option`を定義し、現在保存しているロールの新しいフィールドを、その中に保存する方法があります。

### 手順5 REST APIを通じたデータの公開

```php
public function add_meta_to_response($extra_meta, $request) {
    $extra_meta[] = $this->custom_field_key;
    return $extra_meta;
}
```

REST APIからデータを取得する予定がない場合は、`get_post_meta()`で直接アクセスすればよいため、この手順は任意に思えるかもしれません。しかし、管理画面UIがエンティティを取得して既存のフォームに値を設定する際に、追加したフィールドを見つけられるようにするため、実際には重要な手順です。省略せず、これまでの手順と同じフィールド名を渡していることを確認してください。

### 手順6 フックの初期化

```php
// Initialize the hook class
new My_Collection_Hooks();
```

最後に、クラスを使う実装の場合は、ここで初期化します。この種類のクラスをシングルトンにして、内部のコードが複数回実行されないようにすることも一般的です。

## 全体が動作する実装例

コレクションに「お気に入りのコレクション」フィールドを追加する、全体の例を示します。

```php
<?php
/*
Plugin Name: Tainacan Collection Is Favorite Hook
Description: Adds a field to Tainacan Collections that allows to define them as Favorite.
Version: 1.0.0
*/

if (!defined('ABSPATH')) {
    exit;
}

class Tainacan_Collection_Favorite_Hook {
    
    public $favorite_field_key = 'collection_is_favorite';
    
    public function __construct() {
        add_action('tainacan-register-admin-hooks', array($this, 'register_hook'));
        add_action('tainacan-insert-tainacan-collection', array($this, 'save_data'));
        add_filter('tainacan-api-response-collection-meta', array($this, 'add_meta_to_response'), 10, 2);
    }
    
    public function register_hook() {
        if (function_exists('tainacan_register_admin_hook')) {
            tainacan_register_admin_hook(
                'collection',
                array($this, 'form'),
                'end-right'
            );
        }
    }
    
    public function form() {
        if (!function_exists('tainacan_get_api_postdata')) {
            return '';
        }
        
        ob_start();
        ?>
        <div class="field tainacan-collection--section-header">
            <h4><?php _e('Collection Favorites', 'my-plugin'); ?></h4>
            <hr>
        </div>
        
        <div class="field">
            <label class="checkbox">
                <input 
                    type="checkbox" 
                    name="<?php echo esc_attr($this->favorite_field_key); ?>"
                />
                <?php _e('Mark this collection as favorite', 'my-plugin'); ?>
            </label>
            <p class="help"><?php _e('Favorite collections will be highlighted in the admin interface.', 'my-plugin'); ?></p>
        </div>
        
        <?php
        
        return ob_get_clean();
    }
    

    
    public function save_data($object) {
        if (!function_exists('tainacan_get_api_postdata')) {
            return;
        }
        
        $post = tainacan_get_api_postdata();
        
        if ($object->can_edit() && isset($post->{$this->favorite_field_key})) {
            update_post_meta(
                $object->get_id(),
                $this->favorite_field_key,
                $post->{$this->favorite_field_key}
            );
        }
    }
    
    public function add_meta_to_response($extra_meta, $request) {
        $extra_meta[] = $this->favorite_field_key;
        return $extra_meta;
    }
}

// Initialize the hook
new Tainacan_Collection_Favorite_Hook();
```

## データの取得

### テーマやプラグインでの取得

```php
// Get the custom field value
$is_favorite = get_post_meta($collection_id, 'collection_is_favorite', true);

// Use in your template
if (!empty($is_favorite)) {
    echo '<div class="favorite-badge">⭐ Favorite Collection</div>';
}
```

取得方法は、[手順4](#手順4-独自データの保存)でフィールドをどこに保存したかによって異なります。適切な場所を参照しているか確認してください。

## 応用機能

### 条件付きフック

`tainacan_register_admin_hook`には、条件の配列を定義できる*第4*引数があります。現在のエンティティが指定した条件を満たさない場合、フォームは表示されません。

たとえば、関係型のメタデータにだけ表示するフォームフックを登録するには、次のようにします。

```php
public function register_hook() {
    if (function_exists('tainacan_register_admin_hook')) {
        tainacan_register_admin_hook(
            'metadatum',                    // Entity type: 'collection', 'item', 'taxonomy', etc.
            array($this, 'form'),           // Callback function that renders the form
            'end-right'                     // Position: 'end-right', 'end-left', 'begin-right', 'begin-left',
            [ 'metadata_type' => 'Tainacan\Metadata_Types\Relationship' ] // Conditional: must be of this 'metadata_type'
        );
    }
}
```

どのフィールドが利用できるかを確かめるには、対象のエンティティのAPI応答を確認してください。

> [!WARNING]
> 複数の条件を指定できるのは、Tainacanのバージョン`1.0.0`以降です。

### 独自のスタイル

`admin_enqueue_script`フックを使い、独自の`.css`、さらには`.js`も追加できます。対象には`.form-hook-region`クラスを指定してください。より細かく指定する必要がある場合は、`#form-<entity>-<location>`というIDを使います。たとえば、`#form-collection-end-right`です。

```php
public function __construct() {
    // Add your existing hooks...
    
    // Enqueue custom CSS
    add_action('admin_enqueue_scripts', array($this, 'enqueue_styles'));
}

public function enqueue_styles() {
    wp_enqueue_style(
        'my-hook-styles',
        plugin_dir_url(__FILE__) . 'css/hook-styles.css',
        array(),
        '1.0.0'
    );
}
```

## トラブルシューティング

### よくある問題

1. **フォームが表示されない**: `tainacan_register_admin_hook()`を正しく呼び出しているか確認してください。
2. **データが保存されない**: `tainacan_get_api_postdata()`が利用できるか確認してください。
3. **APIにフィールドが含まれない**: `add_meta_to_response()`にフィールドのキーを追加しているか確認してください。
4. **スタイルの問題**: CSSが正しく読み込まれているか確認してください。

## まとめ

Tainacanの管理画面のフォームフックは、管理インターフェースを拡張するための強力で柔軟な方法です。プラグインを使う場面やAPIの選び方を広く把握するには、[プラグイン開発ガイドライン](/ja/dev/plugin-development-guidelines.md)を参照してください。プラグインがフォームの外からメタデータを書き込み、そのフィールドの表示を更新する必要がある場合は、[アイテム編集フォームの再読み込み](/ja/dev/reloading-the-item-editing-form.md)を参照してください。プラグインの拡張については、関連する次のトピックも役立ちます。

- [設定ページへのオプションの追加](/ja/dev/creating-options-in-the-settings-page.md) - Tainacanの設定ページ内でオプションを登録・表示するためのガイドです。
- [Tainacanの管理ページの作成](/ja/dev/creating-tainacan-admin-pages.md) - Tainacanの管理画面内に独自のページを作るためのガイドです。
- [新しいメタデータタイプの作成](/ja/dev/creating-metadata-type.md) - 独自のメタデータタイプを作るためのガイドです。
- [新しいフィルタータイプの作成（原文未執筆）](/ja/dev/creating-filters-type.md) - 独自のフィルタータイプを作るためのガイドです。
