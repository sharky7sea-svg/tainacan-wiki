# 追加の表示モード

追加の表示モードは、アイテム一覧の表示用に独自のテンプレートを作成する仕組みです。Tainacanは、既定で次の表示モードを提供します。

- テーブル
- カード
- レコード
- メーソンリー
- サムネイル（Tainacan Interfaceテーマが登録）
- スライドショー
- リスト

それぞれに特徴がありますが、これらでは十分でない場合、開発者はプラグインを作成して、アイテム一覧を表示する独自のテンプレートを簡単に提供できます。

## 独自の追加表示モードの作成

[追加表示モードについての記事](http://tainacan.org/2018/06/13/custom-view-modes-how-will-the-world-see-your-collection/)で紹介したように、独自の表示モードのアイデアを示す[サンプルプラグイン](https://wordpress.org/plugins/tainacan-extra-view-modes/)を作成しています。次の例も、その1つです。

![アイテムのサムネイルの周囲に枠を表示する、追加表示モードの例](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/Example_of_an_Extra_View_Mode.jpeg ':class=alignwide')

ここでは、このようなプラグインを作成する手順を説明します。2つの方式があります。

1. [PHPテンプレート](#テンプレート方式)を使ってアイテム一覧を作成する。
2. [Vue.jsコンポーネント](#コンポーネント方式)を使ってアイテム一覧を表示する。

後者は複雑ですが、より多くのカスタマイズや対話的な操作を実現できます。

> [!WARNING]
> 以下の内容は、**[こちらで公開している](https://github.com/tainacan/tainacan-extra-view-mode-sample ":ignore")2つのサンプルプロジェクト**のソースコードと併せて読むと、理解しやすくなります。

### テンプレート方式

テンプレートを使って登録するには、3つのファイルが必要です。

1. プラグインと表示モードを登録する_.php_ファイル。
2. アイテム一覧のテンプレートを記述する_.php_ファイル。
3. テンプレートのスタイルを指定する_.css_ファイル。

#### プラグインの登録

ほかのWordPressプラグインと同様に、最初に次のようなPHPのヘッダーを作成します。

```php
<?php
/*
Plugin Name: Tainacan Extra View Mode Demo Template
Plugin URI: https://tainacan.org/
Description: Adds one extra viewmode to be used by your theme
Author: your-name-here
Version: 0.0.1
Text Domain: tainacan-extra-viewmode-demo-template
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-3.0.html
*/

/** Plugin version */
const TAINACAN_EXTRA_VIEWMODE_DEMO_TEMPLATE_PLUGIN_VERSION = '0.0.1';
```

必須なのはPlugin Nameだけです。プラグインに固有の名前でファイルを保存します。`name-of-your-extra-view-mode-plugin.php`のように、プラグイン名を使うのがよい方法です。

ファイルの残りの部分には、表示モードを登録する関数を記述します。以下で詳しく説明します。

```php

/**
 * Here we register the new view modes using the Tainacan plugin
 * function 'tainacan_register_view_mode'. Checking if it exists also
 * is a way of making sure that the Tainacan itself is active.
 */
add_action( 'after_setup_theme', 'tainacan_extra_viewmode_template_demo_register_templates' );
function tainacan_extra_viewmode_template_demo_register_templates() {

	if ( function_exists( 'tainacan_register_view_mode' ) ) {

		// Registering the view modes
		tainacan_register_view_mode('demo-1', [
			'label' 			=> 'Demo 1',
			'description' 		=> __('A boring template demo view mode.', 'tainacan-extra-viewmode-template-demo'),
			'icon' 				=> '<span class="icon"><i><svg fill="var(--tainacan-info-color, #555758)" xmlns="http://www.w3.org/2000/svg" height="24" width="24" viewBox="0 0 46 46"><path d="..."/></svg></i></span>',
			'dynamic_metadata' 	=> false,
			'template' 			=> __DIR__ . '/templates/view-mode-demo-1.php',

		]);
	}
};

/**
 * Template view modes have their style separated from the php file
 * so we enqueue them here.
 */
add_action( 'wp_print_scripts', 'tainacan_extra_viewmode_template_demo_enqueue_styles' );
function tainacan_extra_viewmode_template_demo_enqueue_styles() {

	// Enqueue template view mode styles
	$baseurl =  plugins_url('', __FILE__);
	wp_enqueue_style( 'tainacan-extra-viewmodes-view-mode-demo-1', $baseurl . '/css/_view-mode-demo-1.css', [], TAINACAN_EXTRA_VIEWMODE_DEMO_TEMPLATE_PLUGIN_VERSION );
};

?>

> [!NOTE]
> /* End of file */
```

`tainacan_register_view_mode`関数は、Tainacanプラグインの一部です。第1引数は、表示モードの識別に使う固有の_スラッグ_です。その後に、次のパラメーターの配列を渡します。

| 型 | 名前 | 説明 | 既定値 |
|----|------|------|--------|
| string | label | 表示モードのドロップダウンで、ユーザーに表示するラベルです。 | 変数`$slug`と同じ値 |
| string | icon | 表示モードを表すアイコンを出力するHTMLです。表示モードのドロップダウンで、ユーザーに表示されます。 | なし |
| string | description | 説明です。管理画面の編集者だけに表示されます。 | なし |
| string | type | 種類です。指定できる値は'template'または'component'です。 | _template_ |
| string | template | 使用するテンプレートファイルの完全なパスです。$typeがtemplateの場合は必須です。 | _theme-path/tainacan/view-mode-`$slug`.php_ |
| string | component | コンポーネントのタグ名です。WebコンポーネントのJavaScriptを読み込む必要があり、items（描画するアイテムの一覧）とdisplayed-metadata（表示するメタデータの一覧）の2つのpropsを受け取る必要があります。 | _view-mode-`$slug`_ |
| string | thumbnail | 表示モードを表すサムネイルの完全なURLです。管理画面だけに表示されます。 | なし |
| string | skeleton_template | 読み込むアイテムのプレビューを出力するHTMLです。アイテムの形を模した灰色のブロックなどを使います。 | なし |
| bool | show_pagination | ページネーションの操作部分を表示するかどうかを指定します。 | `true` |
| bool | full_screen | 表示モードを全画面で表示するかどうかを指定します。 | `false` |
| bool | dynamic_metadata | 「表示するメタデータ」の選択欄を表示して使うかどうかを指定します。 | `false` |
| bool | implements_skeleton | 表示モード自身が、アイテムの読み込み用にスケルトン／ゴーストのCSSクラスを表示する処理を行うかどうかを指定します。 | `false` |

ここでは、`type`パラメーターが特に重要です。テンプレートを使う場合は、ファイルのパスを指定する必要があります。

![有効なメタデータのドロップダウン](https://raw.githubusercontent.com/tainacan/tainacan/dc6a670dc75d0b23a65a2ee5e98b8048073d1599/docs/_assets/images/Enabled_Metadata_Dropdown.png ':class=alignright')

カードやグリッドなどの表示モードでは、ユーザーに表示するメタデータを選ばせず、特定のメタデータだけが表示されるようにします。このような表示モードでは、`dynamic_metadata`パラメーターに`false`を指定します。

既定では、アイテムの取得中に、円が回転する読み込みアニメーションが表示されます。公式の表示モードの多くは、アイテムが届く前に、その形に似せた灰色のブロックの一覧を表示する、スケルトン／ゴースト一覧でこれを置き換えています。独自の表示モードでもこの処理を行う場合は、`implements_skeleton`をtrueに設定し、スケルトンを描画するHTMLテンプレートを`skeleton_template`に渡してください。Tainacanが、アイテムの読み込み中にこのスケルトンを描画します。

### 追加表示モードのテンプレートの作成

上の登録処理で指定したファイルパスは、テンプレートを記述した.phpファイルを指している必要があります。おそらく、次のサンプルと似た構造になるでしょう。

```php
<?php if (have_posts()):  ?>

    <div class="tainacan-demo-1-container">

        <?php while (have_posts()): the_post(); ?>

                <div class="tainacan-demo-1">
                    <a href="<?php the_permalink(); ?>">
                        <?php if ( has_post_thumbnail() ): ?>
                            <?php the_post_thumbnail('tainacan-medium-full'); ?>
                        <?php else: ?>
                            <?php echo '<img alt="Thumbnail placeholder" src="' . plugins_url('', __FILE__ ) . '/thumbnail_placeholder.png">'?>
                        <?php endif; ?>
                    </a>
                    <a href="<?php the_permalink(); ?>">
                        <p class="metadata-title"><?php the_title(); ?></p>
                    </a>
                </div>

        <?php endwhile; ?>

    </div>

<?php else: ?>
    <div class="tainacan-demo-1-container">
        <section class="section">
            <div class="content has-text-gray4 has-text-centered">
                <p>
                    <span class="icon is-large">
                        <i class="tainacan-icon tainacan-icon-48px tainacan-icon-items"></i>
                    </span>
                </p>
                <p><?php echo__('No item found', 'tainacan-extra-viewmode-template-demo') ?></p>
            </div>
        </section>
    </div>
<?php endif; ?>
```

`tainacan-demo-1-container`や`tainacan-demo-1`などのクラスは、自分のスタイルファイルで実装する必要があります。`skeleton`や`section`などのほかのクラスは、TainacanプラグインのCSSの一部です。標準のスタイルに合わせたい場合は、それらを使えます。

サムネイルは、`the_post_thumbnail()`関数で取得します。第1引数には、次のいずれかを指定できます。

- `tainacan-small`：幅40px、高さ40px、切り抜きあり。
- `tainacan-medium`：幅275px、高さ275px、切り抜きあり。
- `tainacan-medium-full`：最大幅205px、最大高さ1500px、切り抜きなし。

そのアイテムにサムネイルがない場合に表示するため、プラグインのフォルダー内に保存した_プレースホルダー_画像も読み込んでいます。

この表示モードでは、タイトルのメタデータだけを使っています。ほかのメタデータも描画したい場合は、ヘルパー関数`tainacan_the_metadata()`を使えます。

### コンポーネント方式

コンポーネント方式では、少なくとも2つのファイルが必要です。

1. プラグイン、表示モード、コンポーネントを登録する_.php_ファイル。
2. _vuejs_コンポーネントの定義と登録を記述する_.js_ファイル。

ただし、Vueコンポーネントを別ファイルに分ける利点があり、それを通常のJavaScriptにバンドルする必要があるため、次のような構成になることがよくあります。

1. プラグイン、表示モード、コンポーネントを登録する_.php_ファイル。
2. コンポーネントの登録を記述する_.js_ソースファイル。
3. コンポーネントの登録処理をまとめた_.bundle.js_ファイル。
4. 一覧のテンプレート、ロジック、スタイルを記述する_.vue_ソースファイル。
5. Vueファイル内でスタイルを記述しない場合に使う、コンポーネントのスタイル用_.css_ファイル。
6. 依存関係と外部のnpmライブラリを管理する_.package.json_ファイル。
7. バンドルの方法を定義する_.webpack.config.js_ファイル。

順を追って見ていきましょう。

```php
<?php
/*
Plugin Name: Tainacan Extra View Mode Component Demo
Plugin URI: https://tainacan.org/new
Description: Add one extra viewmode to be used by your theme
Author: your-name-here
Version: 0.0.1
Text Domain: tainacan-extra-viewmode-component-demo
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-3.0.html
*/

/** Plugin version */
const TAINACAN_EXTRA_VIEWMODES_COMPONENT_DEMO_PLUGIN_VERSION = '0.0.1';

/**
 * View modes that are made of Vuejs components instead of php
 * templates have to be registered first on the plugin
 */
add_action("tainacan-register-vuejs-component", "tainacan_extra_viewmode_component_demo_register_components");
function tainacan_extra_viewmode_component_demo_register_components($helper) {

    if ( function_exists( 'tainacan_register_view_mode' ) ) {

		// Enqueues necessary third party or modified libraries to this view mode
		$baseurl =  plugin_dir_url(__FILE__);

        // Registering the Vue Component
        $handle = 'tainacan-demo-2-viewmode';
        $component_script_url = $baseurl . 'components/demo-2-view-mode.bundle.js';
		$helper->register_vuejs_component($handle, $component_script_url, [ 'public' => true, 'deps' => ['wp-i18n'] ], null, true);

		// Registering the view mode
        tainacan_register_view_mode('demo-2', [
            'label' 				=> 'Demo 2',
			'description' 			=> __('A boring component demo view mode.', 'tainacan-extra-viewmode-component-demo'),
			'icon' 					=> '<span class="icon"><i><svg fill="var(--tainacan-info-color, #555758)" xmlns="http://www.w3.org/2000/svg" height="24" width="24"><path d="..."/></svg></i></span>',
            'type' 					=> 'component',
			'component' 			=> 'view-mode-demo-2',
			'dynamic_metadata' 		=> true,
			'implements_skeleton' 	=> true
        ]);
    }
}

/**
 * Template view modes have their style separated from the php file
 * so we enqueue them here.
 */
add_action( 'wp_print_scripts', 'tainacan_extra_viewmode_component_demo_enqueue_styles' );
function tainacan_extra_viewmode_component_demo_enqueue_styles() {

	// Enqueue template view mode styles
	$baseurl =  plugins_url('', __FILE__);
	wp_enqueue_style( 'tainacan-extra-viewmodes-view-mode-demo-2', $baseurl . '/css/_view-mode-demo-2.css', [], TAINACAN_EXTRA_VIEWMODES_COMPONENT_DEMO_PLUGIN_VERSION );

};

?>
```

登録関数は、少し複雑になります。ここでは、`register_vuejs_component`を使って、バンドル済みの_.js_を参照する必要があります。この関数は、Tainacanプラグイン内の`wp_enqueue_script()`のラッパーです。そのため、クライアント側でWordPressの翻訳関数を使うための`wp-i18n`パッケージなど、依存関係も渡せます。

コンポーネントのタグ名は、登録関数の`'component'`オプションに渡します。また、`'type' => 'component'`も渡します。Vue.jsコンポーネントに慣れていれば、コンポーネントを`Vue`インスタンスに登録する必要があることをご存じでしょう。この場合、そのインスタンスはTainacanプラグイン自身が宣言しています。どのように動作するのでしょうか。このコードでは`demo-2-view-mode.js`という名前の、メインの`.js`ファイルを見てみましょう。

```js
import ViewModeDemo2 from "./demo-2-view-mode.vue";

window.tainacan_extra_components =
  typeof window.tainacan_extra_components != "undefined"
    ? window.tainacan_extra_components
    : {};
window.tainacan_extra_components["view-mode-demo-2"] = ViewModeDemo2;
```

このシンプルなファイルは、`window.tainacan_extra_components`にアクセスし、`view-mode-demo-2`というタグの表示モードコンポーネントに対応するコードを指定します。これにより、Tainacanプラグイン内の`Vue`インスタンスが、そのコードにアクセスし、クライアント側でも登録できるようになります。

> [!WARNING]
> プラグインが独自のコンポーネントの読み込みに使う名前なので、`window.tainacan_extra_components`は必ずそのまま維持してください。また、全体を上書きしないように注意してください。ほかのプラグインも、そこにコンポーネントを登録している可能性があります。

コンポーネント本体は、次の`.vue`ファイルからインポートします。

```vue
<template>
  <div class="demo-2-view-mode grid-demo-2">
    <!-- Empty result placeholder -->
    <section v-if="!isLoading && items.length <= 0" class="section">
      <div class="content has-text-gray4 has-text-centered">
        <p>
          <span class="icon is-large">
            <i class="tainacan-icon tainacan-icon-36px tainacan-icon-items" />
          </span>
        </p>
        <p>
          {{ __("No item found", "tainacan-extra-viewmode-component-demo") }}
        </p>
      </div>
    </section>

    <!-- SKELETON LOADING -->
    <ul v-if="isLoading" class="grid tainacan-masonry-container">
      <li
        :key="item"
        v-for="item in 12"
        :style="{ 'min-height': randomHeightForMasonryItem() + 'px' }"
        class="skeleton tainacan-masonry-item"
      />
    </ul>

    <ul v-if="!isLoading && items.length > 0" class="grid">
      <li v-for="(item, index) of items" :key="index">
        <a target="_blank" :href="getItemLink(item.url, index)">
          <figure>
            <img
              :alt="
                item.thumbnail_alt
                  ? item.thumbnail_alt
                  : $i18n.get('label_thumbnail')
              "
              v-if="item.thumbnail != undefined"
              :src="
                item['thumbnail']['tainacan-medium-full']
                  ? item['thumbnail']['tainacan-medium-full'][0]
                  : item['thumbnail'].medium
                  ? item['thumbnail'].medium[0]
                  : thumbPlaceholderPath
              "
            />
            <figcaption>
              <h3>
                <span
                  v-for="(column, metadatumIndex) in displayedMetadata"
                  :key="metadatumIndex"
                  v-if="
                    column.display &&
                    column.metadata_type_object != undefined &&
                    column.metadata_type_object.related_mapped_prop == 'title'
                  "
                  v-html="
                    item.metadata != undefined && collectionId
                      ? renderMetadata(item.metadata, column)
                      : item.title
                      ? item.title
                      : `<span class='has-text-gray3 is-italic'>` +
                        $i18n.get('label_value_not_provided') +
                        `</span>`
                  "
                />
              </h3>
              <a
                v-if="isSlideshowViewModeEnabled"
                @click.prevent="starSlideshowFromHere(index)"
              >
                <span class="icon slideshow-icon">
                  <i
                    class="tainacan-icon tainacan-icon-1-125em tainacan-icon-viewgallery"
                  />
                </span>
              </a>
            </figcaption>
          </figure>
        </a>
      </li>
    </ul>
  </div>
</template>

<script>
import qs from "qs";

export default {
  name: "ViewModeDemo2",
  data() {
    return {
      thumbPlaceholderPath:
        tainacan_plugin.base_url + "/assets/images/placeholder_square.png",
      isSlideshowViewModeEnabled: false,
    };
  },
  props: {
    collectionId: Number,
    displayedMetadata: Array,
    items: {
      type: Array,
      default: () => [],
      required: true,
    },
    isLoading: false,
    totalItems: Number,
    isFiltersMenuCompressed: Boolean,
    enabledViewModes: Array,
  },
  computed: {
    __() {
      return wp.i18n ? wp.i18n.__ : (str, ctx) => str;
    },
    queries() {
      let currentQueries = JSON.parse(JSON.stringify(this.$route.query));
      if (currentQueries) {
        delete currentQueries["view_mode"];
        delete currentQueries["fetch_only"];
        delete currentQueries["fetch_only_meta"];
      }
      return currentQueries;
    },
  },
  mounted() {
    console.log(this.items);
    this.isSlideshowViewModeEnabled =
      this.enabledViewModes.findIndex((viewMode) => viewMode == "slideshow") >=
      0;
  },
  methods: {
    getItemLink(itemUrl, index) {
      if (this.queries) {
        // Inserts information necessary for item by item navigation on single pages
        this.queries["pos"] =
          (this.queries["paged"] - 1) * this.queries["perpage"] + index;
        this.queries["source_list"] = this.$root.termId
          ? "term"
          : !this.$root.collectionId || this.$root.collectionId == "default"
          ? "repository"
          : "collection";
        this.queries["ref"] = this.$route.path;
        return itemUrl + "?" + qs.stringify(this.queries);
      }
      return itemUrl;
    },
    renderMetadata(itemMetadata, metadatum) {
      let metadata =
        itemMetadata && itemMetadata[metadatum.slug] != undefined
          ? itemMetadata[metadatum.slug]
          : false;

      if (!metadata) return "";
      else return metadata.value_as_html;
    },
    randomHeightForMasonryItem() {
      let min = 120;
      let max = 380;

      return Math.floor(Math.random() * (max - min + 1) + min);
    },
    starSlideshowFromHere(index) {
      this.$router
        .replace({
          query: { ...this.$route.query, ...{ "slideshow-from": index } },
        })
        .catch((error) => this.$console.log(error));
    },
  },
};
</script>
```

このコンポーネントは、テンプレート版の表示モードよりも多くの機能を扱っています。ここでは、`displayedMetadata`、`isLoading`、`isFiltersMenuCompressed`などのpropsにアクセスしています。ただし、最も重要なのは、引き続き`items`配列です。この配列の描画方法を決め、後からCSSでスタイルを整えます。

最後に、メインの_.js_をバンドルする必要があります。そのために重要なファイルが2つあります。まず、依存関係を記述し、ビルドコマンドを定義する_package.json_です。

```json
{
  "name": "tainacan-extra-viewmode-component-demo",
  "version": "0.0.1",
  "description": "",
  "scripts": {
    "build": "npx webpack demo-2-view-mode.js"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "qs": "^6.9.6"
  },
  "devDependencies": {
    "@babel/core": "^7.8.4",
    "babel-loader": "^8.0.6",
    "vue-loader": "^15.9.0",
    "vue-template-compiler": "^2.6.11",
    "webpack": "^4.44.2",
    "webpack-cli": "^3.3.12",
    "webpack-dev-server": "^3.10.3"
  }
}
```

表示モードによっては、さらに外部のnpmパッケージが必要になります。それらをここに追加し、`npm install`でインストールできます。ビルドスクリプトを定義し、メインの`.js`ファイルを渡している点に注目してください。

最後に、webpackを使ってローダーとコンパイラーを設定します。

```js
let path = require("path");
let webpack = require("webpack");
const VueLoaderPlugin = require("vue-loader/lib/plugin");

module.exports = {
  output: {
    path: path.resolve(__dirname, ""),
    filename: "demo-2-view-mode.bundle.js",
  },
  module: {
    rules: [
      {
        test: /\.vue$/,
        loader: "vue-loader",
      },
      {
        test: /\.js$/,
        loader: "babel-loader",
      },
    ],
  },
  node: {
    fs: "empty",
  },
  plugins: [new VueLoaderPlugin()],
};
```

ここでは、登録用の_.php_ファイルから呼び出す、バンドル済みファイルの名前を定義しています。

サンプルリポジトリには、インストールとビルドの処理を呼び出し、必要に応じて必要なファイルをプラグインのディレクトリに移動する、`build.sh`スクリプトもあります。詳しくは、その内容も確認してください。

## まとめ

アイテム一覧の表示を改善するために、できることはたくさんあります。[サンプルファイル](https://github.com/tainacan/tainacan-extra-view-mode-samples ":ignore")と[デモプラグイン](https://wordpress.org/plugins/tainacan-extra-view-modes/ ":ignore")が、独自の表示モードを作成する出発点になれば幸いです。問題について相談したい場合は、[TainacanのDiscourseフォーラム](https://tainacan.discourse.group ":ignore")で気軽にお知らせください。
