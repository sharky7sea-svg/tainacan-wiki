# 独自のVueコンポーネントの登録

Tainacanの機能を拡張するプラグインを作る際には、管理画面の実装にコミュニティが採用しているJavaScriptフレームワーク、Vue.jsのコードを扱うことがあります。多くの場合は、Tainacanプラグインにすでに含まれているライブラリで、必要な機能を実装できます。それで足りない場合には、**追加のVueJSコンポーネント**を登録する必要があります。例を挙げます。

* 位置情報の[新しいメタデータタイプ](/ja/dev/creating-metadata-type.md)を作るために、[地図コンポーネント](https://github.com/vue-leaflet/Vue2Leaflet ':ignore')が必要になる場合。
* 色に基づく[新しいフィルタータイプ（原文未執筆）](/ja/dev/creating-filters-type.md)を登録したり、コレクションの設定を充実させるフォームフックを追加したりするために、[色選択コンポーネント](https://github.com/xiaokaike/vue-color ':ignore')を使いたい場合。
* 新しい全画面の[追加表示モード（英語）](/dev/extra-view-modes.md)を作るために、[見栄えのよいギャラリーコンポーネント](https://github.com/KitchenStories/vue-gallery-slideshow ':ignore')を使いたい場合。

ここでは、次の点を詳しく見ていきます。

* TainacanのVueインスタンスへの[グローバルコンポーネントの登録](#グローバルコンポーネントの登録)の仕組み。
* [独自のコンポーネントを登録する方法](#独自のコンポーネントの登録)。
* [外部のコンポーネントを登録する方法](#外部のコンポーネントの登録)。

## グローバルコンポーネントの登録

Vue.JSコードのグローバルコンポーネントは、すべて`/src/views/admin/js/main.js`（管理画面用）、または`/src/views/theme-search/theme-main.js`（[アイテム一覧（英語）](/dev/the-vue-items-list-component.md)を描画するバンドル用）で登録しています。通常、これらのファイルには3つの部分があります。

1. `import VueMasonry from 'vue-masonry-css';`や`import FilterNumeric from '../../admin/components/filter-types/numeric/Numeric.vue';`のように、プラグインのバンドルからライブラリを読み込むインポート。
2. `Vue.use(VueMasonry);`や`Vue.component('tainacan-filter-numeric', FilterNumeric);`のように、グローバルなVueインスタンスへコンポーネントやプラグインを登録する部分。
3. 必要なすべての設定を渡して行う、`new Vue(...)`によるインスタンスの作成。

この処理により、ソースコード内のVueコンポーネントは、`<masonry>`や`<component is="tainacan-filter-numeric">`などのタグを認識し、登録されたコンポーネントを描画できます。独自のコンポーネントを登録するには、前述の手順1と2に*フックする*必要があります。そのために役立つのが、次の処理です。`/src/views/admin/js/main.js`の73～78行と、`/src/views/theme-search/theme-main.js`の46～51行にあります。

```javascript
/* Registers Extra Vue Components passed to the window.tainacan_extra_components  */
if (typeof window.tainacan_extra_components != "undefined") {
    for (let [extraVueComponentName, extraVueComponentObject] of Object.entries(window.tainacan_extra_components))
        Vue.component(extraVueComponentName, extraVueComponentObject);
}
```

Vueコンポーネントは、設定を含む通常のJavaScriptオブジェクトとしてエクスポートできます。そのため、ここではグローバル配列*window.tainacan_extra_components*に渡されたコンポーネントをすべて登録しています。この配列にコンポーネントを追加するために、プラグイン開発者向けの専用ヘルパーメソッド`tainacan-register-vuejs-component()`があります。使い方を見てみましょう。

## 独自のコンポーネントの登録

プラグインのメインファイルとなる、次のPHPファイルを考えます。

```php
<?php
/*
Plugin Name: Some Tainacan Plugin
Plugin URI: https://tainacan.org/new
Description: "Some Tainacan Plugin that registers a third party VueJS component."
Author: "Your Name Here"
Version: 0.1
Text Domain: some-tainacan-plugin
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-3.0.html
*/
add_action("tainacan-register-vuejs-component", "register_vuejs_component");

function register_vuejs_component($helper) {
	$handle = 'some-tainacan-plugin-component';
	$component_script_url = plugin_dir_url(__FILE__) . '/some-tainacan-plugin-component.js';

	$helper->register_vuejs_component($handle, $component_script_url);
}
?>
```

このシンプルなプラグインは、Tainacanの`main.js`や`theme-main.js`よりも先に読み込むべきJavaScriptコードの場所を伝えています。`some-tainacan-plugin-component.js`の内容は、次のとおりです。

```javascript
// Getting existing or creating the window.tainacan_extra_components object
var window.tainacan_extra_components = typeof window.tainacan_extra_components != "undefined" ? window.tainacan_extra_components : {};

// Creating your own VueJS component and passing it
const SomeTainacanPluginComponent = {
	name: "SomeTainacanPluginComponent",
	data: {
        // ...
    },
    methods: {
        // ...
    },
	template: `
     <!-- Here goes the template, including any components that we desire -->
	`
}
window.tainacan_extra_components["some-tainacan-plugin-component"] = SomeTainacanPluginComponent;
```

前述の処理により、`<some-tainacan-plugin-component>`コンポーネントが利用できるようになります。

> [!WARNING]
> 注意: プラグインは`window.tainacan_extra_components`という名前で独自のコンポーネントを読み込むため、この名前を必ず維持してください。また、配列全体を上書きしないように注意してください。ほかのプラグインも、ここにコンポーネントを登録している可能性があります。

コンポーネントは、Tainacanのバンドル全体と同じ*Vueインスタンス*に登録されるため、ほかのグローバルに登録されたプラグインやコンポーネントも利用できます。つまり、*SomeTainacanPluginComponent*の内部から、[Buefy](https://buefy.org/ ':ignore')のすべてのコンポーネントや、[VTooltip](https://akryum.github.io/v-tooltip/#/ ':ignore')、[VueMasonry](https://github.com/paulcollett/vue-masonry-css ':ignore')、[VueDraggable](https://github.com/SortableJS/Vue.Draggable ':ignore')などのプラグインにアクセスできます。Tainacan用に作られたユーティリティープラグインも使えます。たとえば、利用者の設定を取得・変更するメソッドを公開する[UserPrefsPlugin](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/js/utilities.js#L126 ':ignore')や、利用者の権限の確認を助ける[UserCapabilitiesPlugin](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/js/utilities.js#L346 ':ignore')があります。

## 外部のコンポーネントの登録

では、外部のコンポーネントを使いたい場合はどうでしょうか。プラグインの提供方法によっては、手順が少し複雑になります。CDNから内容を読み込んでJavaScript内で単に`require()`する方法が使えない場合は、グローバル配列に渡すために追加の作業が必要です。理想的には、次のようにします。

```javascript
// Getting existing or creating the window.tainacan_extra_components object
var window.tainacan_extra_components = window.tainacan_extra_components ? window.tainacan_extra_components : {};

// Importing and Passing a Third Party Component ...
import SomeThirdPartyComponent from 'some-third-party-component';
window.tainacan_extra_components["some-third-party-component"] = SomeThirdPartyComponent;
```

ただし、「*some-third-party-component*」を事前に利用できる状態にしておく必要があります。通常は`npm install some-third-party-component`で準備します。そのため、プロジェクトには、バンドラーとパッケージ管理用のファイルが必要です。さまざまなライブラリで実現できますが、ここでは*パッケージマネージャー*としてNPM、*バンドラー*としてWebpackを使います。プロジェクトには**package.json**ファイルが必要です。`npm init .`を呼び出して作成することもできます。ファイルを開き、基本的な依存関係を設定します。

```json
{
  "name": "third-party-component",
  "version": "1.0.0",
  "description": "",
  "scripts": {
    "build": "npx webpack some-plugin-component.js" // You can decide the build strategy that you prefer here
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "some-third-party-component": "^0.1.0" // Any third party vue component that you wish
  },
  "devDependencies": {
	"@babel/core": "^7.8.4",
    "babel-loader": "^8.0.6",
    "webpack": "^4.41.6",
    "webpack-cli": "^3.3.11",
    "vue-loader": "^15.9.0",
    "vue-template-compiler": "^2.6.11",
    "webpack-dev-server": "^3.10.3"
  }
}
```

`npm install`を実行して、指定した依存関係を新しい`node_modules`フォルダーにダウンロードするか、各依存関係を1つずつ手動でインストールします。devDependenciesには`--save-dev`を渡してください。この例では、使用したいVueコンポーネントに相当する`some-third-party-component`を、すでにインストールしていることに注目してください。

次に、`npm run build`経由で`npx webpack some-plugin-component.js`を実行した際にJavaScriptをバンドルできるよう、Webpackを設定する必要があります。通常は、`webpack.config.js`ファイルで行います。

```js
let path = require('path');
let webpack = require('webpack');
const VueLoaderPlugin = require('vue-loader/lib/plugin');

module.exports = {
    entry: './some-plugin-component.js',
	output: {
		path: path.resolve(__dirname, 'dist'),
		filename: 'some-plugin-component.bundle.js'
	}
	module:{
		rules: [
            {
                test: /\.vue$/,
                loader: 'vue-loader'
            },
            {
                test: /\.js$/,
                loader: 'babel-loader',
            }
		]
	},
	plugins: [
		new VueLoaderPlugin()
	]
}
```

ここに挙げたパッケージやローダーは、作成するコンポーネントによって大きく変わります。たとえば、SASSやLESSのローダーが必要なコンポーネントもあります。

最後に、`npm run build`を実行すると、`/dist/some-plugin-component.bundle.js`ファイルが作成されます。`$helper->register_vuejs_component($handle, $component_script_url)`関数の`$component_script_url`には、このファイルを指定する必要があります。

## まとめ

VueコンポーネントをTainacanプラグインと同じインスタンスに登録するには、Vueコンポーネントのオブジェクトを、グローバル配列*window.tainacan_extra_components*に渡します。これは、プラグイン内で`tainacan-register-vuejs-component()`ヘルパーメソッドを使って設定したJavaScriptファイルから参照できます。ただし、外部のコンポーネントを登録する場合は、JavaScriptファイル内のインポート処理をどのようにバンドルするかも扱う必要があります。

この方法の使用例は、次のドキュメントでも確認できます。

* [新しいメタデータタイプの作成](/ja/dev/creating-metadata-type.md)
* [新しいフィルタータイプの作成（原文未執筆）](/ja/dev/creating-filters-type.md)
* [追加の表示モードの作成（英語）](/dev/extra-view-modes.md)
