# 独自のメタデータタイプの作成

メタデータタイプは、利用できるメタデータの種類を表すオブジェクトです。たとえば、「テキスト」「長いテキスト」「日付」「別のアイテムとの関係」などがあります。各メタデータタイプのオブジェクトは、設定と、インターフェースを描画するためのWebコンポーネントを持ちます。

Tainacan 0.16以降では、開発者がプラグインを通じて独自のメタデータタイプを作成できます。この記事では、その方法を次の項目に分けて説明します。

- メタデータタイプの[登録](#メタデータタイプの登録)
- [PHPクラスの作成](#phpクラスの作成)
- [VueのWebコンポーネントの作成](#vueのwebコンポーネントの作成)
- [メタデータフォーム用のVueのWebコンポーネントの作成](#メタデータフォーム用のvueのwebコンポーネントの作成)
- 外部の[Vueコンポーネントの応用的な利用](#vueコンポーネントの応用的な利用)

> ここで使うサンプルを試したい場合は、すべて[こちらのGitHubリポジトリ](https://github.com/tainacan/custom-metadata-type-samples ":ignore")で公開しています。 :wink:

## メタデータタイプの登録

最初に、メタデータタイプのクラスを登録する必要があります。Tainacanプラグインがインストールされていれば利用できる`Metadata Type Helper`の`register_metadata_type`メソッドを呼び出します。説明を簡単にするため、既存の_数値_メタデータタイプを独自に変更し、「Custom Metadata Type」と名付けるとします。メインのプラグインファイル`custom-metadata-type.php`は、次のような内容になります。

```php
<?php
/*
Plugin Name: Custom Metadata Type
Plugin URI: https://tainacan.org/new
Description: "A Custom Metadata Type for Tainacan, that does pretty much what the Numeric metadata type does"
Author: "Your Name Here"
Version: 0.1
Text Domain: custom-metadata-type
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-3.0.html
*/
add_action("tainacan-register-metadata-type", "register_metadata_type");
function register_metadata_type($helper) {

    // Registering the Class
    require_once( plugin_dir_path(__FILE__) . 'metadata_type/metadata-type.php' );

    // Registering the Vue Component
    $handle = 'custom-metadata-type';
    $class_name = 'Custom_Metadata_Type';
    $metadata_script_url = plugin_dir_url(__FILE__) . 'metadata_type/metadata-type.js';
    $helper->register_metadata_type($handle, $class_name, $metadata_script_url);
}

add_action("tainacan-register-vuejs-component", "register_metadata_type_form");
function register_metadata_type_form($helper) {

    // Registering the Vue Component for the Metadata Options Form
    $handle2 = 'custom-metadata-type-form';
    $component_script_url = plugin_dir_url(__FILE__) . 'metadata_type/metadata-type-form.js';
    $helper->register_vuejs_component($handle2, $component_script_url);
}
?>
```

クラスとコンポーネントを分けて配置するために、「metadata_type」というフォルダーを用意しています。ただし、プラグイン内のファイル構成は、好みに合わせて整理できます。ここから、登録した各部分の意味を詳しく見ていきます。

## PHPクラスの作成

登録したクラスを作成し、そのコンストラクターでメタデータタイプの基本的な機能を設定します。`metadata_type/metadata-type.php`の内容を、順を追って確認しましょう。

```php
<?php

/**
 * Class Custom_Metadata_Type
 * This is inside "metadata_type/metadata-type.php"
 */
class Custom_Metadata_Type extends \Tainacan\Metadata_Types\Metadata_Type {

	function __construct() {

		parent::__construct();

		// Basic options
		$this->set_name( __('Custom Metadata Type', 'custom-metadata-type') );
		$this->set_description( __('A numeric value, integer or float', 'custom-metadata-type') );
		$this->set_primitive_type(['float']);
		$this->set_component('tainacan-metadata-type-custom');
		$this->set_preview_template('
			<div>
                <div class="control is-clearfix">
                    <input type="number" placeholder="3,1415" class="input">
                </div>
            </div>
		');

		// For custom Metadata Type Options
		$this->set_form_component('tainacan-metadata-form-type-custom');
		$this->set_default_options([
            'step' => 1
        ]);
	}
	// ... More to bellow ...
}
?>
```

メタデータタイプを設定するために呼び出すメソッドは、次のとおりです。

- **set_name(string \$name)** - メタデータタイプの名前を設定します。利用者がフロントエンドで見る名前なので、自分のテキストドメイン（`custom-metadata-type`）で国際化してください。
- **set_description(string \$description)** - メタデータタイプの説明を設定します。利用者がフロントエンドで見る文章なので、自分のテキストドメイン（`custom-metadata-type`）で国際化してください。
- **set_primitive(string \$type)** - 保存するデータの基本的な型を指定します。主にフィルタータイプが、各メタデータタイプにどのフィルターを使用できるかを判断するために使います。現在使用されているプリミティブ型は、`string`、`date`、`float`、`item`、`term`、`long_string`です。新しい型を作ることもできますが、すべてのフィルタータイプで利用できるとは限りません。
- **set_component(string \$component_name)** - 次の節で作成するVueコンポーネントの名前です。衝突を避けるため、_tainacan-metadata-type-_という接頭辞を付けることを勧めます。
- **set_preview_template(string \$template)** - コンポーネントの外観を示すHTMLのプレビューです。利用者がメタデータタイプのボタンにポインターを合わせると、「Metadata Type Preview」というツールチップ内に表示されます。ここでは[Bulma](https://bulma.io ":ignore")や[Buefy](https://buefy.org/ ":ignore")のクラスを使用できます。このパラメーターは必須ではありませんが、使いやすさの向上に役立ちます。

最後の2つ（**set_form_component**と**set_default_options**）が必要になるのは、次の場合です。

### メタデータタイプのオプション

新しいメタデータタイプを登録すると、メタデータの設定画面の選択肢に自動的に追加されます。また、そのメタデータが_必須_か、_複数の値_を受け付けるか、といった項目を設定する標準のメタデータ設定フォームも用意されます。

ただし、独自のメタデータタイプには、利用者に提供したい固有のオプションがあるかもしれません。たとえば、選択型のメタデータタイプでは、選択肢を設定できます。数値型のメタデータタイプでは、値を増やす際の_刻み幅_を利用者が決められるようにしたいとします。

そのためには、メタデータタイプが持つオプションを宣言し、メタデータのフォーム内で描画する別のWebコンポーネントを用意します。

- **set_form_component(string \$component_name)** - メタデータ編集フォーム内で、このメタデータタイプに関する追加オプションを表示するVueコンポーネントの名前です。衝突を避けるため、_tainacan-metadata-form-type-_という接頭辞を付けることを勧めます。

- **set_default_options(string \$component_name)** - 独自のメタデータタイプのオプションを、`slug`と初期値で指定する配列です。これは、メタデータフォームのコンポーネント内に設ける入力項目に対応します。

メタデータフォームのコンポーネントには、翻訳が必要なラベルも含まれます。そのために、`get_form_labels`メソッドを使用できます。

```php
class Custom_Metadata_Type extends \Tainacan\Metadata_Types\Metadata_Type {

	// ... More above ...
	public function get_form_labels(){
        return [
            'step' => [
                'title' => __( 'Step', 'tainacan' ),
                'description' => __( 'The amount to be increased or decreased when clicking on filter control buttons.', 'tainacan' ),
            ]
        ];
    }
	// ... More below ...
}
```

この例では、titleをフォームのラベルとして使用し、descriptionは、利用者が**?**アイコンにポインターを合わせたときに表示されるツールチップで使用します。

必要に応じて`validate_options`メソッドを実装し、保存前にフォームを検証できます。

```php
class Custom_Metadata_Type extends \Tainacan\Metadata_Types\Metadata_Type {

	// ... More above ...
	public function validate_options( \Tainacan\Entities\Metadatum $metadatum ) {

		$option = $this->get_option('step');

		if (is_numeric($option)) { // Or any other validation condition
			return true; // validated!
		} else {
			return ['step' => __('The option "step" is invald. Must be a number!', 'custom-metadata-type')];
		}
	}
	// ... More below ...
}
```

`validate_options`は、有効な場合には`true`を返し、それ以外の場合には、オプションの`slug`をキー、エラーメッセージを値とする配列を返すことが想定されています。

### 追加のメソッド

ほかにも、メタデータタイプに応じて、アイテムがメタデータをどのように扱うかを変更できるメソッドがいくつかあります。

#### **validate( Item_Metadata_Entity \$item_metadata)**

このメソッドは、アイテムのメタデータエンティティの検証を上書きします。つまり、Tainacanがこのタイプのメタデータの値を保存するたびに、このメソッドを呼び出します。

たとえば、日付のメタデータタイプは[このメソッド](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/components/metadata-types/date/class-tainacan-date.php#L30 ":ignore")を上書きして、日付が正しい形式であることを確認します。値が文字列（単一の値）なのか、配列（複数の値）なのかも確認している点に注意してください。

#### **get_value_as_html( Item_Metadata_Entity \$item_metadata)**

このメソッドは、このメタデータタイプの値をHTMLに変換する方法を変更します。たとえば、タクソノミー型と関係型のメタデータタイプは、それぞれ[こちら](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php#L197 ":ignore")と[こちら](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php#L111 ":ignore")を使い、HTML出力に、関連するタームやアイテムへのリンクを追加しています。

## VueのWebコンポーネントの作成

Vueコンポーネントは、アイテムの編集フォーム内で描画される部分です。利用者は、これを使って独自のタイプのメタデータを編集します。

私たちの[Vue.js](https://vuejs.org/ ":ignore")コンポーネントはOptions APIを使っています。つまり、通常は次のようなオプションを持つオブジェクトとして定義します。

- `template` - データとイベントを結び付けるVueの記法を含んだHTMLの内容。
- `data` - データ、つまりローカル変数を含むオブジェクトを返す関数。
- `props` - 親コンポーネントである[Tainacan Form Item](https://github.com/tainacan/tainacan/blob/develop/src/views/admin/components/metadata-types/tainacan-form-item.vue ":ignore")から渡される変数。後ほど詳しく説明します。
- `methods` - コンポーネント内で呼び出す関数の配列。
- `computed` - ほかの変数を処理して得られるローカルデータを返す、関数の配列。
- `watch` - 変数の変更を監視し、更新処理を行う関数の配列。
- このほか、ライフサイクルフックなどもあります。[Vue.js](https://vuejs.org/ ":ignore")のドキュメントで確認できます。

このオブジェクトは、[登録処理](#メタデータタイプの登録)で指定したパスに配置します。今回のCustom Metadata Typeの例では、`metadata_type/metadata-type.js`です。数値型のメタデータタイプをコピーしたものを示します。

```javascript
window.tainacan_extra_components =
  typeof window.tainacan_extra_components != "undefined"
    ? window.tainacan_extra_components
    : {};

const TainacanMetadataTypeCustom = {
  name: "TainacanMetadataTypeCustom",
  props: {
    itemMetadatum: Object,
    value: [String, Number, Array],
    disabled: false,
  },
  computed: {
    getStep: function () {
      if (
        this.itemMetadatum &&
        this.itemMetadatum.metadatum.metadata_type_options &&
        this.itemMetadatum.metadatum.metadata_type_options.step
      )
        return this.itemMetadatum.metadatum.metadata_type_options.step;
      else return 0.01;
    },
  },
  methods: {
    onInput: function (value) {
      this.$emit("input", value);
    },
    onBlur: function () {
      this.$emit("blur");
    },
  },
  template: `
	<b-input
            :disabled="disabled"
            :id="itemMetadatum.metadatum.metadata_type_object.component + '-' + itemMetadatum.metadatum.slug"
            :value="value"
            @input="onInput($event)"
            @blur="onBlur"
            type="number"
            lang="en"
            :step="getStep"/>
	`,
};

window.tainacan_extra_components["tainacan-metadata-type-custom"] =
  TainacanMetadataTypeCustom;
```

最初と最後の行は、独自のコンポーネントをプラグインのJSバンドルに登録するための重要な手順です。

> [!WARNING]
> プラグインは`window.tainacan_extra_components`という名前で独自のコンポーネントを読み込むため、この名前を必ず維持してください。また、配列全体を上書きしないように注意してください。ほかのプラグインも、ここにコンポーネントを登録している可能性があります。

最後の行で配列に渡す`slug`は、前述の[登録処理](#メタデータタイプの登録)で_set_component_メソッドに指定したものと同じです。

### コンポーネントの処理の理解

#### Props：親コンポーネントから受け取るもの

最初に、コンポーネントの`props`に注目してください。これらは、すべてのメタデータに渡されます。

- `itemMetadatum`はアイテムのメタデータオブジェクトそのもので、`metadatum.id`や`metadatum.metadata_type_options`などの重要なデータを含みます。
- `value`は、このメタデータの内容の値をバインドするために使用する値です。
- `disabled`は、アイテムのフォームが管理する真偽値です。オプションがまだ読み込まれていない場合や、必要なほかの状況で、内部のコンポーネントを無効にするために使用できます。

コンポーネントからPropの値を変更するべきではありません。APIへ送信する前にローカルデータを変更したい場合は、`created()`ライフサイクルで入力値のコピーを受け取り、コンポーネントの`data`オプションを使う方法が適しているでしょう。

#### Methods：親コンポーネントに値を返す場所

この例の`methods`は、blurイベントとinputイベントを標準の親コンポーネントに委譲するだけです。親コンポーネントが、その値をアイテムのフォームに渡します。

> [!NOTE]
> 各メタデータのコンポーネントは、propsで受け取った値を更新して渡す形で、入力値を送出する必要があります。

#### Computed関数でのメタデータタイプのオプションの取得

すべての場合に必要とは限りませんが、追加オプションを持つメタデータフォームのコンポーネントを登録している場合、そのオプションには`this.itemMetadatum.metadatum.metadata_type_options`オブジェクトを通じてアクセスできます。前述のコードでは、Computed関数でこの値を取得しています。

最後に、この例では[Buefy](https://buefy.github.io/)のコンポーネント`b-input`を使用しています。このライブラリはTainacanにすでに読み込まれており、クラスの大部分も標準のスタイルに合うように調整されているため、確認することを勧めます。ほかのVue.jsライブラリやコンポーネントを使いたい場合は、[独自のVueコンポーネントの登録](/ja/dev/registering-custom-vue-components.md)を参照してください。その手順は、メタデータフォームのコンポーネントを登録した方法とよく似ています。

## メタデータフォーム用のVueのWebコンポーネントの作成

メタデータフォームのコンポーネントの登録も、似た手順で行います。先に登録したパス、この例では`metadata_type/metadata-form-type.js`を使い、登録時と同じスラッグ`tainacan-metadata-form-type-custom`を使うことに注意してください。ここで登録するのはメタデータタイプではなく、独立したVue.jsコンポーネントなので、`PHP`ファイルでは`register_vuejs_component`関数を呼び出しています。かなり長くなりますが、`.js`ファイルは次のとおりです。

```js
window.tainacan_extra_components =
  typeof window.tainacan_extra_components != "undefined"
    ? window.tainacan_extra_components
    : {};

const TainacanMetadataFormCustomType = {
  name: "TainacanMetadataFormTypeCustom",
  props: {
    value: [String, Number, Array],
  },
  data: function () {
    return {
      step: [Number, String],
      showEditStepOptions: false,
    };
  },
  created: function () {
    this.step = this.value && this.value.step ? this.value.step : 1;
  },
  methods: {
    onUpdateStep: function (value) {
      this.$emit("input", { step: value });
    },
  },
  template: `
	<div>
        <b-field :addons="false">
            <label class="label is-inline">
                {{ $i18n.getHelperTitle('tainacan-filter-numeric', 'step') }}<span>&nbsp;*&nbsp;</span>
                <help-button
                        :title="$i18n.getHelperTitle('tainacan-filter-numeric', 'step')"
                        :message="$i18n.getHelperMessage('tainacan-filter-numeric', 'step')"/>
            </label>
            <div
                    v-if="!showEditStepOptions"
                    class="is-flex">
                <b-select
                        name="step_options"
                        v-model="step"
                        @input="onUpdateStep">
                    <option value="0.001">0.001</option>
                    <option value="0.01">0.01</option>
                    <option value="0.1">0.1</option>
                    <option value="1">1</option>
                    <option value="2">2</option>
                    <option value="5">5</option>
                    <option value="10">10</option>
                    <option value="100">100</option>
                    <option value="1000">1000</option>
                    <option
                            v-if="step && ![0.001,0.01,0.1,1,2,5,10,100,1000].find( function(element) { return element == step })"
                            :value="step">
                        {{ step }}</option>
                </b-select>
                <button
                        class="button is-white is-pulled-right"
                        :aria-label="$i18n.get('edit')"
                        @click.prevent="showEditStepOptions = true">
                    <span
                            v-tooltip="{
                                content: $i18n.get('edit'),
                                autoHide: true,
                                placement: 'bottom'
                            }"
                            class="icon">
                        <i class="tainacan-icon tainacan-icon-18px tainacan-icon-edit has-text-secondary"/>
                    </span>
                </button>
            </div>
            <div
                    v-if="showEditStepOptions"
                    class="is-flex">
                <b-input
                        name="max_options"
                        v-model="step"
                        @input="onUpdateStep"
                        type="number"
                        step="1" />
                <button
                        @click.prevent="showEditStepOptions = false"
                        class="button is-white is-pulled-right">
                    <span
                            v-tooltip="{
                                content: $i18n.get('close'),
                                autoHide: true,
                                placement: 'bottom'
                            }"
                            class="icon">
                        <i class="tainacan-icon tainacan-icon-18px tainacan-icon-close has-text-secondary"/>
                    </span>
                </button>
            </div>
        </b-field>
    </div>
	`,
};
window.tainacan_extra_components["tainacan-metadata-form-type-custom"] =
  TainacanMetadataFormCustomType;
```

いくつかの点に注目してください。

- フォームのコンポーネントは、親から常に`value`というPropを受け取ります。これは、メタデータタイプのクラスに登録したオプションを含むオブジェクトです。
- 親コンポーネントが標準のメタデータ編集フォームになるため、テンプレートを`<form>`タグで囲む必要はありません。
- 前述の例では、`created()`ライフサイクルで取得した`value.step`のローカルコピーを保存しています。これは、内部で値を変更し、更新したものを親のフォームにも送出するためです。`emit()`を行う際に、親から受け取ったときと同じように、値をオブジェクトに入れて渡していることに注目してください。

## Vueコンポーネントの応用的な利用

ここまでの方法では十分でない場合もあります。特に、次の2つの場合です。

1. 複雑なコンポーネントの整理には適さないことがある`template`オプションを避け、`.vue`ファイルにコンポーネントを記述したい場合。
2. Tainacanのプラグインのバンドルに標準で読み込まれていない、外部のVueプラグインやコンポーネントが必要な場合。たとえば、Buefyの日付選択に満足できず、別の日付選択プラグインを使いたい場合です。

いずれの場合も、Vueファイルやインポート処理を、PHPクラスから参照する1つの`js`ファイルに変換するための_バンドラー_が必要です。使用できるバンドラーは複数ありますが、ここでは[Webpack](https://webpack.js.org/ ":ignore")を例とし、パッケージマネージャーには[NPM](https://www.npmjs.com/ ":ignore")を使います。`metadata_type`フォルダーに、次を用意してください。

- npmの依存関係とスクリプトの指示を記述する`package.json`ファイル。
- バンドラーの設定を記述する`webpack.config.js`ファイル。
- これまで`.js`ファイルに記述していた処理と、追加したい機能を含む、新しい`metadata-type.vue`ファイル。
- このチュートリアルで先に作成した、既存の`metadata-type.js`ファイルを変更したもの。

すべてを準備したら、[ビルド](#ビルド)します。設定は何を作るかによって大きく変わりますが、ここでは一例を示します。

### _package.json_の最小例

```json
{
  "name": "metadata-type",
  "version": "1.0.0",
  "description": "",
  "scripts": {
    "build": "npx webpack metadata-type.js"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "some-third-party-component": "^0.0.1"
  },
  "devDependencies": {
    "@babel/core": "^7.8.4",
    "babel-loader": "^8.0.6",
    "vue-loader": "^15.9.0",
    "vue-template-compiler": "^2.6.11",
    "webpack": "^4.41.6",
    "webpack-cli": "^3.3.12",
    "webpack-dev-server": "^3.10.3"
  }
}
```

ビルドのコマンドと、外部のコンポーネントを依存関係に含める例を、すでに用意していることに注目してください。_npm_リポジトリでパッケージが公開されている場合、通常は`npm install some-third-party-component`を実行して追加します。

### Webpackの基本設定

```js
let path = require("path");
let webpack = require("webpack");
const VueLoaderPlugin = require("vue-loader/lib/plugin");

module.exports = {
  output: {
    path: path.resolve(__dirname, "dist"),
    filename: "metadata-type.bundle.js",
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
  plugins: [new VueLoaderPlugin()],
};
```

> [!WARNING]
> [!NOTE] [Webpackの設定ファイル](#webpackの基本設定)で定義したとおり、生成されたバンドル（`metadata-type.bundle.js`）はソースファイル（`metadata-type.js`）とは名前が異なり、`build`フォルダー内に置かれることに注意してください。そのため、先ほどの[登録用PHP](#メタデータタイプの登録)ファイルを更新し、適切な`metadata_script_url`を指定する必要があります。

### .vueファイル

[Vueコンポーネントの作成](#メタデータフォーム用のvueのwebコンポーネントの作成)で使った「_オプションを持つオブジェクト_」の方法に代わり、Vueの「_単一ファイルコンポーネント_」の仕組みを活用できます。必要に応じて、外部のコンポーネントを_インポート_することもできます。

```vue
<template>
    <div v-if="itemMetadatum">
        <b-input
            :disabled="disabled"
            :id="
            itemMetadatum.metadatum.metadata_type_object.component +
            '-' +
            itemMetadatum.metadatum.slug
            "
            :value="value"
            @input="onInput($event)"
            @blur="onBlur"
            type="number"
            lang="en"
            :step="getStep"
        />
        <some-third-party-component />
  </did>
</template>

<script>
import SomeThirdPartyComponent from "some-third-party-component";

export default {
  name: "TainacanMetadataTypeCustom",
  components: {
    //SomeThirdPartyComponent,
  },
  props: {
    itemMetadatum: Object,
    value: [String, Number, Array],
    disabled: false,
  },
  computed: {
    getStep: function () {
      if (
        this.itemMetadatum &&
        this.itemMetadatum.metadatum.metadata_type_options &&
        this.itemMetadatum.metadatum.metadata_type_options.step
      )
        return this.itemMetadatum.metadatum.metadata_type_options.step;
      else return 0.01;
    },
  },
  methods: {
    onInput: function (value) {
      this.$emit("input", value);
    },
    onBlur: function () {
      this.$emit("blur");
    },
  },
};
</script>

<style>
/* How about some custom style here? */
</style>
```

### .jsファイルの更新

これまでの`.js`ファイルは、コンポーネントをインポートし、グローバル変数`window.tainacan_extra_components`に渡すだけになります。

```js
import TainacanMetadataTypeCustom from "./metadata-type.vue";

window.tainacan_extra_components =
  typeof window.tainacan_extra_components != "undefined"
    ? window.tainacan_extra_components
    : {};
window.tainacan_extra_components["tainacan-metadata-type-custom"] =
  TainacanMetadataTypeCustom;
```

### ビルド

これら4つのファイルを設定したら、小さなVue.jsプロジェクトをビルドできます。ターミナルを開き、`metadata_type`フォルダーに移動して、次を実行します。

```
npm install
npm run build
```

正常に進めば、フォルダー内に新しい`node_modules`フォルダーと、`package.lock.json`ファイルが生成されます。

## まとめ

Tainacan用の独自のメタデータタイプを作成するには、いくつかの_命名規則_に従い、プラグインのコードの既存の構造をある程度理解する必要があります。ここでは、[登録](#メタデータタイプの登録)、[クラスの作成](#phpクラスの作成)、関連する[独自のVueコンポーネントの作成](#vueのwebコンポーネントの作成)をまとめました。さらに複雑な例の[ソースコード](https://github.com/tainacan/tainacan/tree/develop/src/views/admin/components/metadata-types ":ignore")を調べれば、より多くのことを学べます。GitHubリポジトリや[コミュニティフォーラム](https://tainacan.discourse.group ":ignore")から、お気軽にご連絡ください。 :wink:

> ところで、新しいメタデータタイプに合わせた[独自のフィルタータイプ（原文未執筆）](/ja/dev/creating-filters-type.md)も作ってみませんか。
