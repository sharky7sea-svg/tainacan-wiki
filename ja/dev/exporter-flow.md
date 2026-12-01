# エクスポーターの処理の流れ

このページでは、Tainacanのエクスポーターの動作を説明します。独自のエクスポーターを作成する際のリファレンスです。

このドキュメントはまだ執筆途中です。エクスポーターの作り方を詳しく学ぶには、Tainacanパッケージに含まれるCSV Exporterクラスのソースコードを読むのが効果的です。

## はじめに

エクスポーターは、単一のコレクションからアイテムをエクスポートすることも、複数のコレクション、タクソノミー、アイテムを一度に作成することもできます。

エクスポーターを作成するには、`\Tainacan\Exporter`クラスを継承し、グローバルな`Tainacan\Export_Handler->register_exporter()`メソッドを使って登録します。

このメソッドは、エクスポーターの定義を格納した配列を引数として受け取ります。想定される属性は次のとおりです。

```php
	@type string	$name					The name of the exporter. e.g. 'Example exporter'
	@type string	$slug					A unique slug for the exporter. e.g. 'example-exporter'
	@type string	$description			The exporter description. e.g. 'This is an example exporter description'
	@type string	$class_name				The Exporter Class. e.g. '\Tainacan\Exporter\Test_Exporter'
	@type bool		$manual_mapping			Wether Tainacan must present the user with an interface to manually choose 
											a mapping standard. This will allow them to export the items mapped to a
											chosen standard instead of in its original form.
											
											The exporter will also be able to inform what mappers it supports. See `set_accepted_mapping_methods`
											and `accept_no_mapping` below.
										
											Note that this will only work when exporting items from one single collection.

	@type bool		$manual_collection		Wether Tainacan will let the user choose the source collection.
											If set to true, Tainacan give the user a select box from where he/she will Choose
											one (and only one) Collection to export items from.
										
											Otherwise, the child exporter class must choose the collections somehow
											(it could be in its options form) and add them to the collections property using `add_collection()`
```

`manual_mapping`と`manual_collection`の値によっては、エクスポータークラスにいくつかのメソッドを実装する必要があります。

## 新しいエクスポーターの初期化

ユーザーは、新しいエクスポート処理を開始すると、最初に使用するエクスポーターを選択します。

エクスポーターが選択されると、まず、選択されたエクスポーターの新しいインスタンスが作成されます。これにより、`__construct()`メソッドが呼び出されます。

## コレクションの選択（`manual_collection`がtrueの場合）

エクスポーターを選択すると、ユーザーはエクスポート元のコレクションを選択できます。

コレクション内から呼び出された場合は、この手順が省略され、現在のコレクションがエクスポート元に設定されます。

## オプションの設定

次に、エクスポーターのオプションを設定します。各エクスポーターは、エクスポート処理で使う独自のオプションを持つことができます。CSVエクスポーターの区切り文字から、外部APIにデータを送るエクスポーターのAPIキーまで、さまざまな内容を設定できます。

エクスポータークラスは、`__construct()`メソッドで`set_default_options()`を呼び出し、オプションの既定値を宣言する必要があります。

```php
namespace Tainacan\exporter;

class Myexporter extends Exporter {
	function __construct() {
		parent::construct();
		$this->set_default_options(['
			'foo' => 'bar'
		']);
	}
}
```

エクスポータークラスは、`options_form`メソッドも実装する必要があります。このメソッドで、ユーザーがオプションを設定するためのフォームを出力します。

```php
	function options_form() {
		$form = '<div class="field">';
        $form .= '<label class="label">' . __('My exporter Option 1', 'tainacan') . '</label>';
		$form .= '<div class="control">';
		$form .= '<input type="text" class="input" name="my_exporter_option_1" value="' . $this->get_option('my_exporter_option_1') . '" />';
		$form .= '</div>';
		$form .= '</div>';

		return $form;
	}
```

## マッパーの受け入れ

`manual_mapping`をtrueに設定し、ユーザーがコレクションをマッピングした形式でエクスポートできるようにする場合は、受け入れるマッパーも定義できます。

```php
public function __construct($attributes = array()) {
	parent::__construct($attributes);
	$this->set_accepted_mapping_methods('any'); // set all method to mapping
	$this->accept_no_mapping = true;
}
```

この設定には、`$this->set_accepted_mapping_methods()`を使います。「any」に設定すると、すべてのマッパーが利用可能になります。「list」に設定すると、第2引数に、ユーザーが利用できるマッパーの一覧を渡せます。

```php
public function __construct($attributes = array()) {
	parent::__construct($attributes);
	$this->set_accepted_mapping_methods('list', [ "dublin-core" ]); // set specific list of methods to mapping
}
```

最後に、`$this->accept_no_mapping = true;`は、マッピングを行わずに、元の形式のままアイテムをエクスポートすることも許可する設定です。つまり、trueに設定すると、マッパーの選択は必須ではなくなります。

## エクスポーターのステップ

エクスポーターは、処理の異なる部分を担当する複数のステップを持つことができます。各ステップは、エクスポータークラス内の異なるコールバックで処理されます。

まず、エクスポート元のコレクションからCSVファイルにアイテムをエクスポートする、1つのステップだけを持つシンプルなCSVエクスポーターを見てみましょう。その後で、独自のステップを作成する方法を見ていきます。

### シンプルなエクスポーター：アイテムをエクスポートする1つのステップ

既定では、エクスポーターは`output_header`、`output_footer`、`process_item`の3つのメソッドを実装する必要があります。

`output_header`と`output_footer`は、エクスポートする各コレクションの処理の開始時と終了時に呼び出されます。たとえば、CSVやXMLファイルのヘッダーやフッターを書き込む場合に役立ちます。

これらのメソッド内では、必要な処理を自由に行えます。APIにPOSTリクエストを送ることも、新しいファイルに書き込むこともできます（後述のファイルの扱いを参照）。

`process_item`メソッドは、エクスポートするアイテムごとに呼び出されます。Tainacanは、キュー内のコレクションを自動的に順に処理し、アイテムを取得・準備してから、このメソッドに1件ずつ渡します（後述のコレクションの追加を参照）。

このメソッドは、`$item`オブジェクト（\Tainacan\Entities\Itemのインスタンス）と、'\Tainacan\Entities\Item_Metadata_Entity'オブジェクトの配列を格納した`$metadata`の、2つのパラメーターを受け取ります。

このメソッドでは、マッピングを気にする必要はありません。ユーザーがマッパーを選択している場合、メタデータの配列はすでにマッピングされた状態で渡されます。つまり、マッパーで定義されたメタデータだけが含まれます。なお、コレクションのメタデータが、選択したマッパーで想定されるメタデータに対応付けられていない場合は、この配列内の要素が空になります。

あとは、メタデータを順に処理し、アイテムの必要なプロパティにアクセスして、目的の処理を行えます。CSVエクスポーターの場合は、CSVファイルに1行を追加します。

選択したマッピング規格に関する情報を持つMapperオブジェクトにアクセスするには、`$this->get_current_mapper()`を呼び出します。オブジェクトが返されない場合は、ユーザーがマッパーを選択していないことを意味します。

#### コレクションの追加

エクスポーターで`manual_collection`オプションを使わない場合は、エクスポートするコレクションをプログラムでキューに追加することがあります。

キューへのコレクションの追加や削除には、コレクション定義を渡して`add_collection()`メソッドと`remove_collection()`メソッドを使います。

コレクション定義は、IDとエクスポートするアイテムの総数を格納した配列です。

1つのコレクションについて、このプロパティの構造を示す例です。

```php
[
	'id' => 12,
	'total_items' => 1234,
]
```

#### ファイルの扱い

エクスポートでは、1つまたは複数のファイルを生成できます。ユーザーは、最後にそれらをパッケージとしてダウンロードします。

ファイルを作成し、内容を書き込むには、`append_to_file()`メソッドを使います。

このメソッドは、`$key`と`$data`の2つの引数を受け取ります。`$key`はファイルの識別子であり、先頭に処理のIDを付けたものがファイル名になります。このキーのファイルがまだ存在しなければ、作成されます。`$data`は、ファイルに追記する内容です。

処理終了時の出力に、生成したファイルへのリンクを追加することを忘れないでください。これが、ユーザーがファイルを取得する唯一の方法になります。後述の「最終出力」を参照してください。

TODO：複数のファイルが作成された場合、最後にTainacanがZIPにまとめます。これは、まだ実装されていません。

#### トランジェントの使用

エクスポーターはバックグラウンド処理として扱われるため、複数のリクエストにまたがって実行されます。そのため、クラスにプロパティを追加するだけでは、処理の実行中ずっと値が保持されるとは限りません。

値を保持し、エクスポーターのすべてのメソッドからいつでも使えるようにするには、`transients`を使ってデータベースに保存します。

`set_transient()`と`get_transient()`を呼び出すだけで利用できます。次の例を参照してください。

```php
function callback_for_step_1() {
	
	$this->add_transient('time_step_1', time());
	
}
// ...

function callback_for_step_5() {
	
	$time_step_1 = get_transient('time_step_1');
	
}
```

#### ユーザーへの進捗表示

Tainacanのエクスポーターは、処理の実行中に、その状態をユーザーに伝える2つの情報を提供します。`progress label`と`progress value`です。

`progress label`は、現在何が行われているかをユーザーに伝える任意の文字列です。既定ではステップ名ですが、ステップの登録時に専用の`progress_label`属性を指定できます。

`progress value`は、現在のステップまたはエクスポーター全体の進捗を示す、0から100までの数値です。どちらの進捗を示すかは、開発者が決めます。既定では、ステップの登録時に指定した`total`属性と、`$this->get_in_step_count()`の値を使って自動計算されます。既定のProcess Itemsコールバックでは、各コレクションで見つかったアイテムの数に基づいて計算されます。

Test Importer内のダミーの`finish_processing`コールバックを参照してください。ステップの登録時に、このステップの`total`属性として5を指定していることが分かります。これにより、このステップが完了するまでの反復処理の総数が5であることをTainacanに伝え、進捗を計算できるようにします。

ステップの`total`が事前に分からない場合は、`set_current_step_total($value)`メソッドまたは`set_step_total($step, $value)`メソッドを使い、ステップのコールバック内を含めて、いつでも設定できます。

##### 最終出力

処理が完了すると、バックグラウンド処理は、何が行われたかをユーザーに伝える最終報告である「出力」を定義します。

これは、「すべて正常に完了しました」という単純なメッセージでも、作成したコレクションの名前とリンクを含む報告でも構いません。HTMLも使えます。

より詳細で技術的な報告には、ログを使ってください（後述のログを参照）。この出力は、簡潔でありながら内容が分かる、ユーザーにとって読みやすいメッセージを想定しています。

このために、エクスポーターは、文字列を返す`get_output()`というメソッドを実装する必要があります。

このメソッドは、エクスポーターの終了時に1回だけ呼び出されます。そのため、処理中に`transients`を使って情報を保存し、`get_output()`でそれを使ってメッセージを組み立てる必要がある場合があります。

生成したファイルの一覧を取得し、ユーザーに表示するには、`$this->get_output_files()`を使います。

#### ログ

ログに情報を書き込むために、`add_log()`と`add_error_log()`という2つの便利なメソッドがあります。情報は、エクスポーターのバックグラウンド処理に関連付けられたログファイルに書き込まれ、そのリンクがユーザーに提示されます。

## エクスポーターの実行

これですべての準備が整い、エクスポーターが実行されます。

バックグラウンド処理が開始され（この部分のドキュメントは未執筆）、必要な数だけバックグラウンドリクエストを繰り返して、エクスポーターが動作します。
