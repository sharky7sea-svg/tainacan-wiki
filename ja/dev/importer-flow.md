# インポーターの処理の流れ

このページでは、Tainacanのインポーターの動作を説明します。独自のインポーターを作成する際のリファレンスです。

このドキュメントはまだ執筆途中です。インポーターの作り方を詳しく学ぶには、Tainacanパッケージに含まれるTest ImporterクラスとCSV Importerクラスのソースコードを読むのが効果的です。

## はじめに

インポーターは、コレクションにアイテムをインポートすることも、複数のコレクション、タクソノミー、アイテムを一度に作成することもできます。

インポーターを作成するには、`\Tainacan\Importer`クラスを継承し、グローバルな`Tainacan_Importer_Handler->register_importer()`メソッドを使って登録します。

このメソッドは、インポーターの定義を格納した配列を引数として受け取ります。想定される属性は次のとおりです。

```php
	@type string	$name					The name of the importer. e.g. 'Example Importer'
	@type string	$slug					A unique slug for the importer. e.g. 'example-importer'
	@type string	$description			The importer description. e.g. 'This is an example importer description'
	@type string	$class_name				The Importer Class. e.g. '\Tainacan\Importer\Test_Importer'
	@type bool		$manual_mapping			Wether Tainacan must present the user with an interface to manually map 
											the metadata from the source to the target collection.
											If set to true, Importer Class must implement the method 
											get_source_metadata() to return the metadata found in the source.
										
											Note that this will only work when importing items to one single collection.

	@type bool		$manual_collection		Wether Tainacan will let the user choose a destination collection.
											If set to true, Tainacan will handle Collection creation and will assign it to 
											the importer object using add_collection() method.
										
											Otherwise, the child importer class must create the collections and add them to the collections property also using add_collection()
```

`manual_mapping`と`manual_collection`の値によっては、インポータークラスにいくつかのメソッドを実装する必要があります。

## 新しいインポーターの初期化

ユーザーは、新しいインポート処理を開始すると、最初に使用するインポーターを選択します。

インポーターが選択されると、まず、選択されたインポーターの新しいインスタンスが作成されます。これにより、`__construct()`メソッドが呼び出されます。

## コレクションの選択（`manual_collection`がtrueの場合）

インポーターを選択すると、ユーザーはインポート先のコレクションを選択できます。

コレクション内から呼び出された場合は、この手順が省略され、現在のコレクションがインポート先に設定されます。

## オプションの設定

次に、インポーターのオプションを設定します。各インポーターは、インポート処理で使う独自のオプションを持つことができます。CSVインポーターの区切り文字から、APIからデータを取得するインポーターのAPIキーまで、さまざまな内容を設定できます。

インポータークラスは、`__construct()`メソッドで`set_default_options()`を呼び出し、オプションの既定値を宣言する必要があります。

```php
namespace Tainacan\Importer;

class MyImporter extends Importer {
	function __construct() {
		parent::construct();
		$this->set_default_options(['
			'foo' => 'bar'
		']);
	}
}
```

インポータークラスは、`options_form`メソッドも実装する必要があります。このメソッドで、ユーザーがオプションを設定するためのフォームを出力します。

```php
	function options_form() {
		$form = '<div class="field">';
        $form .= '<label class="label">' . __('My Importer Option 1', 'tainacan') . '</label>';
		$form .= '<div class="control">';
		$form .= '<input type="text" class="input" name="my_importer_option_1" value="' . $this->get_option('my_importer_option_1') . '" />';
		$form .= '</div>';
		$form .= '</div>';

		return $form;
	}
```

## ソースの取得

次に、ユーザーがソースを選択します。各インポーターは、URL、ファイル、またはその両方という、受け入れるソースの種類を宣言します。

インポーターは、コンストラクターで`add_import_method()`と`remove_import_method`を呼び出して、これを設定します。既定では、インポーターは`file`方式だけに対応します。URLだけを受け入れるインポーターの例を示します。

```php
	function __construct() {
		parent::construct();
		
		$this->add_import_method('url');
		$this->remove_import_method('file');
		
	}
```

インポーターが`file`方式を受け入れる場合、ユーザーには、ファイルをアップロードするための入力欄が表示されます。ファイルは保存され、`$this->get_tmp_file()`メソッドを通じてアクセスできます。

インポーターが`url`方式を受け入れる場合、ユーザーには、URLを入力するためのテキスト入力欄が表示されます。既定では、インポーターは指定されたURLから取得した内容を、ユーザーがアップロードした場合と同じ`file`属性に保存します。ただし、各インポーターは`fetch_from_remote()`メソッドをオーバーライドし、ファイルを作成するために任意の処理を行えます。たとえば、ページ分割された複数のリクエストを送ることもできます。

それ以降は、ファイル方式を使う場合と同じように動作します。

## マッピング

この時点で、インポーターの定義において`manual_mapping`が`true`に設定されている場合、ソースのメタデータを、選択したコレクション内のメタデータに対応付けるためのインターフェースが表示されます。

インポータークラスは、ソース内で見つかったメタデータの配列を返す、`get_source_metadata()`メソッドを実装する必要があります。固定の配列を返しても、ソースファイルから読み取った配列を返しても構いません。たとえば、APIからデータを取得するインポーターは、APIが返すメタデータをあらかじめ把握しています。一方、CSVを読み込むインポーターでは、配列の最初の行にある内容を返すことが考えられます。

```php
// Example 1: returns a hard coded set of metadata
function get_source_metadata() {
	return [
		'title',
		'description'
		'date',
	];
}

// Example 2: returns the columns of the first line of a CSV file
public function get_source_metadata(){
	$file = new \SplFileObject( $this->tmp_file, 'r' );
	$file->seek(0);
	return $file->fgetcsv( $this->get_option('delimiter') );
}
```

## インポーターのステップ

インポーターは、処理の異なる部分を担当する複数のステップを持つことができます。各ステップは、インポータークラス内の異なるコールバックで処理されます。

まず、ソースから、選択したコレクションにアイテムをインポートする、1つのステップだけを持つシンプルなCSVインポーターを見てみましょう。その後で、独自のステップを作成する方法を見ていきます。

### シンプルなインポーター：アイテムをインポートする1つのステップ

既定では、インポータークラスを動作させるために実装が必要なメソッドは、`process_item()`だけです。

このメソッドは、挿入するアイテムの`$index`と、インポート先のコレクションに関する情報を格納した`$collection_definition`の、2つのパラメーターを受け取ります。

このメソッド内では、ソースからアイテムを取得し、コレクションの`mapping`定義に従って整形する必要があります。

`mapping`は、ソースのアイテムのメタデータを、インポート先のコレクション内のメタデータにどのように対応付けるかを定義します。ユーザーが手動で作成するか、前のステップでインポーターがプログラムによって作成します（後述の高度なインポーターを参照）。これは、キーが`metadata IDs`で、値がソース内の`identifiers`である配列です。

このメソッドが行うことは、メタデータの`identifiers`をキー、保存する値を値とする連想配列として、アイテムを返すことだけです。

これで完了です。背後では、インポーターの親クラスがすべてを処理し、コレクションにすべてのアイテムをインポートするために、必要な回数だけ`process_item()`を呼び出します。

### 高度なインポーター：複数のステップ

既定では、Tainacanのインポーターの親クラスは、インポーターに次の1つのステップを登録します。

```php
[
	'name' => 'Import Items',
	'progress_label' => 'Importing Items',
	'callback' => 'process_collections'
]
```

このステップは、手動またはプログラムによってインポーターに追加されたすべてのコレクションを順に処理し、それぞれにアイテムを追加します。

インポーターには、必要な数のステップとコールバックを登録できます。ただし、アイテムの挿入を処理するために、どこかにこの既定のステップを残しておくことを検討してください。たとえば、Test Importerでは、その前後にほかのステップを追加しながら、中央に既定のステップを残しています。

```php
class Test_Importer extends Importer {
	
	protected $steps = [
		
		[
			'name' => 'Create Taxonomies',
			'progress_label' => 'Creating taxonomies',
			'callback' => 'create_taxonomies'
		],
		[
			'name' => 'Create Collections',
			'progress_label' => 'Creating Collections',
			'callback' => 'create_collections'
		],
		
		// we keep the default step
		[
			'name' => 'Import Items',
			'progress_label' => 'Importing items',
			'callback' => 'process_collections'
		],
		
		[
			'name' => 'Post-configure taxonomies',
			'progress_label' => 'post processing taxonomies',
			'callback' => 'close_taxonomies'
		],
		[
			'name' => 'Finalize',
			'progress_label' => 'Finalizing',
			'callback' => 'finish_processing',
			'total' => 5
		]
		
	];

	//...

```

#### ステップのコールバック

各ステップには、対応するコールバックがあります。コールバックでは必要な処理を自由に行えますが、非常に長い処理を、インポーターが複数のリクエストに分割できるようにする必要があります。

このため、ステップのコールバックは複数回呼び出されることがあり、呼び出されるたびに処理の一部を実行し、完了するまで現在の状態を返します。

インポーターを実行すると、Tainacanは自動的にステップを順に処理します。ステップのコールバックが`false`を返すと、そのステップは終了したと判断し、次の反復で次のステップに進みます。コールバックが整数を返すと、現在のステップにとどまり、次の反復で同じステップを再び呼び出します。前回のコールバック呼び出しで返された整数である現在位置は、`$this->get_in_step_count()`メソッドで取得できます。

Test Importer内の、次の例を参照してください。

```php
public function finish_processing() {
		
	// Lets just pretend we are doing something really important
	$important_stuff = 5;
	$current = $this->get_in_step_count();
	if ($current <= $important_stuff) {
		// This is very important
		sleep(5);
		$current ++;
		return $current;
	} else {
		return false;
	}
	
}
```

#### コレクションの追加

インポーターで`manual_collection`オプションを使わない場合は、コレクションを自分で作成する必要がある場合があります。

これには、[Tainacanの内部API](/ja/dev/internal-api.md)を使います。

1つまたは複数のコレクションを作成したら、それらに関する情報を登録して、インポーターのキューに追加する必要があります。これは、コレクションへのアイテムの取り込みに、既定のステップを使う場合にのみ必要です。通常は、そのステップを使うことが推奨されます。

キューへのコレクションの追加や削除には、コレクション定義を渡して`add_collection()`メソッドと`remove_collection()`メソッドを使います。

コレクション定義は、ID、ソース内の識別子、インポートするアイテムの総数、ソースの構造をTainacanのメタデータIDに対応付けるマッピング配列を格納した配列です。

マッピングは、インポート先のコレクションのメタデータIDをキー、ソース内の識別子を値とする配列です。識別子には、ID、文字列、その他インポーターが扱うのに適した値を使えます。

source_idには、このコレクションをソースに関連付けるのに役立つ、任意の値を使えます。`process_item`メソッド内で、どこからアイテムを取得するかを判断するために使います。

1つのコレクションについて、このプロパティの構造を示す例です。

```php
[
	'id' => 12,
	'mapping' => [
	  30 => 'column1'
	  31 => 'column2'
	],
	'total_items' => 1234,
	'source_id' => 55
]
```

#### トランジェントの使用

インポーターはバックグラウンド処理として扱われるため、複数のリクエストにまたがって実行されます。そのため、クラスにプロパティを追加するだけでは、処理の実行中ずっと値が保持されるとは限りません。

値を保持し、インポーターのすべてのメソッドからいつでも使えるようにするには、`transients`を使ってデータベースに保存します。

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

Tainacanのインポーターは、処理の実行中に、その状態をユーザーに伝える2つの情報を提供します。`progress label`と`progress value`です。

`progress label`は、現在何が行われているかをユーザーに伝える任意の文字列です。既定ではステップ名ですが、ステップの登録時に専用の`progress_label`属性を指定できます。

`progress value`は、現在のステップまたはインポーター全体の進捗を示す、0から100までの数値です。どちらの進捗を示すかは、開発者が決めます。既定では、ステップの登録時に指定した`total`属性と、`$this->get_in_step_count()`の値を使って自動計算されます。既定のProcess Itemsコールバックでは、各コレクションで見つかったアイテムの数に基づいて計算されます。

Test Importerで見た、ダミーの`finish_processing`コールバックを思い出してください。ステップの登録時に、このステップの`total`属性として5を指定していることにも気付いたかもしれません。これにより、このステップが完了するまでの反復処理の総数が5であることをTainacanに伝え、進捗を計算できるようにします。

ステップの`total`が事前に分からない場合は、`set_current_step_total($value)`メソッドまたは`set_step_total($step, $value)`メソッドを使い、ステップのコールバック内を含めて、いつでも設定できます。

##### 最終出力

処理が完了すると、バックグラウンド処理は、何が行われたかをユーザーに伝える最終報告である「出力」を定義します。

これは、「すべて正常に完了しました」という単純なメッセージでも、作成したコレクションの名前とリンクを含む報告でも構いません。HTMLも使えます。

より詳細で技術的な報告には、ログを使ってください（後述のログを参照）。この出力は、簡潔でありながら内容が分かる、ユーザーにとって読みやすいメッセージを想定しています。

このために、インポーターは、文字列を返す`get_output()`というメソッドを実装する必要があります。

このメソッドは、インポーターの終了時に1回だけ呼び出されます。そのため、処理中に`transients`を使って情報を保存し、`get_output()`でそれを使ってメッセージを組み立てる必要がある場合があります。

#### ログ

ログに情報を書き込むために、`add_log()`と`add_error_log()`という2つの便利なメソッドがあります。情報は、インポーターのバックグラウンド処理に関連付けられたログファイルに書き込まれ、そのリンクがユーザーに提示されます。

## インポーターの実行

これですべての準備が整い、インポーターが実行されます。

バックグラウンド処理が開始され（この部分のドキュメントは未執筆）、必要な数だけバックグラウンドリクエストを繰り返して、インポーターが動作します。
