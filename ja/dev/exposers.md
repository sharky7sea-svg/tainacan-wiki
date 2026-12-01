# エクスポーザーの作成方法

エクスポーザーは、TainacanがリポジトリのコンテンツをAPI経由で公開するために使える、新しい公開方法を実装するクラスです。

新しいエクスポーザーを作成するには、基本的にはエクスポーザーのクラスを作成し、登録します。

## エクスポーザークラスの作成

`\Tainacan\Exposers\Exposer`を継承するクラスを作成します。

```php 
<?php 

class MyExposer extends \Tainacan\Exposers\Exposer {
	
}

```

このクラスでは、いくつかの属性とメソッドを設定する必要があります。

### 属性

#### スラッグ

**String $slug**

エクスポーザーの名前をURLで使いやすい形式にしたものです。APIリクエストのパラメーターとして使い、このエクスポーザーでデータを取得することを指定します。

```php 
<?php 

class MyExposer extends \Tainacan\Exposers\Exposer {
	
	public $slug = 'my-exposer';
	
}

```

#### 対応するマッピング規格

**Array or true $mappers**

このエクスポーザーが対応するマッピング規格の一覧です。このエクスポーザーでデータを受け取るようリクエストする際に、コンテンツをどのマッピング規格で提供するかも選べることを意味します。`true`に設定すると、エクスポーザーはすべてのマッピング規格を受け付けます。

```php 
<?php 

class MyExposer extends \Tainacan\Exposers\Exposer {
	
	public $slug = 'my-exposer';
	public $mappers = true;
	
}

```

または、次のようにします。

```php 
<?php 

class MyExposer extends \Tainacan\Exposers\Exposer {
	
	public $slug = 'my-exposer';
	public $mappers = ['dublin-core']; // indicates that this exposer will only serve data mapped to dublin core mapper
	
}
```

#### マッピング規格を使わない公開の許可

**Bool $accept_no_mapper**

マッピング規格を使わずに、元の形式のままデータを提供することを、このエクスポーザーが許可するかどうかを示します。

```php 
<?php 

class MyExposer extends \Tainacan\Exposers\Exposer {
	
	public $slug = 'my-exposer';
	public $mappers = ['dublin-core']; // indicates that this exposer will only serve data mapped to dublin core mapper
	public $accept_no_mapper = true; 
}
```

### メソッド

エクスポーザーの基本的な属性を宣言したら、2つのメソッドを実装する必要があります。

#### __construct()

このメソッドでは、エクスポーザーを識別するために`set_name()`と`set_description()`を呼び出す必要があります。

```php 
<?php 

class MyExposer extends \Tainacan\Exposers\Exposer {
	
	public $slug = 'my-exposer';
	public $mappers = ['dublin-core']; // indicates that this exposer will only serve data mapped to dublin core mapper
	public $accept_no_mapper = true; 
	
	public function __construct() {
		$this->set_name( __('My Exposer', 'my-test-plugin-namespace') );
		$this->set_description( __('This exposer server the data in a very different way', 'my-test-plugin-namespace') );
	}
	
}
```

**注**：名前と説明を属性としてではなく、この方法で宣言するのは、文字列をさまざまな言語に翻訳できるようにするためです。プラグインの国際化の方法については、WordPressのドキュメントを参照してください。

#### rest_request_after_callbacks()

ここが、処理の中心となる部分です。

このメソッドは、APIがクライアントにデータを返す直前に呼び出されます。

既定のJSON形式で提供される直前の状態で、受け取ったすべてのアイテムが渡され、それらを変換できます。

次の3つのパラメーターを受け取ります。

* $response：`\WP_REST_Response`オブジェクトのインスタンス
* $handler：`\WP_REST_Server`オブジェクトのインスタンス
* $request：`\WP_REST_Request`オブジェクトのインスタンス

このメソッドは、変更後の`\WP_REST_Response`オブジェクトを返す必要があります。

```php 
<?php 

class MyExposer extends \Tainacan\Exposers\Exposer {
	
	public $slug = 'my-exposer';
	public $mappers = ['dublin-core']; // indicates that this exposer will only serve data mapped to dublin core mapper
	public $accept_no_mapper = true; 
	
	public function __construct() {
		$this->set_name( __('My Exposer', 'my-test-plugin-namespace') );
		$this->set_description( __('This exposer server the data in a very different way', 'my-test-plugin-namespace') );
	}
	
	public function rest_request_after_callbacks( $response, $handler, $request ) {
		
		// Set the headers to another content type, if applicable
		$response->set_headers( ['Content-Type: text/plain; charset=' . get_option( 'blog_charset' )] );
		
		$items = $response->get_data();
		
		// Transform the items somehow ...
		// ...
		
		$response->set_data($items);
		
		return $response;
	}
	
}
```

### 新しいエクスポーザーの登録

新しいエクスポーザーを登録するには、次のように`tainacan-register-exposers`フックにアクションを追加する必要があります。

```php 
<?php
	function registerMyExposer($exposers) {
		$exposers->register_exposer('MyExposer');
	}
	add_action('tainacan-register-exposers', 'registerMyExposer');
```

### 完全な例

シンプルなテキストエクスポーザーを実装するプラグインの、完全な例を示します。

```php 
<?php
/*
Plugin Name: Tainacan TXT Exposer
Description: This is a sample exposer class
*/

function myNewExposer($exposers) {
	
	class TxtExposer extends \Tainacan\Exposers\Exposer {
		
		public $slug = 'txt'; // type slug for url safe
		public $name = 'TXT';
		protected $mappers = true;
		public $accept_no_mapper = true;
		
		private $identation = '';
		
		function __construct() {
			$this->set_name( 'TXT' );
			$this->set_description( __('A simple TXT table', 'my-test-plugin-namespace') );
		}
		
		/**
		* 
		* {@inheritDoc}
		* @see \Tainacan\Exposers\Types\Type::rest_request_after_callbacks()
		*/
		public function rest_request_after_callbacks( $response, $handler, $request ) {
			$response->set_headers( ['Content-Type: text/plain; charset=' . get_option( 'blog_charset' )] );
			
			$txt = $this->array_to_txt($response->get_data(), false);
			
			$response->set_data($txt);
			return $response;
		}
		
		/**
		* Convert Array to Txt
		* @param array $data
		* @param string $txt
		* @return string
		*/
		protected function array_to_txt( $data, $addlevel = true ) {
			
			$return = '';
			
			if ($addlevel) {
				$this->identation .= '    ';
			}
			
			foreach( $data as $key => $value ) {
				
				
				$return .= $this->identation . $key . ': ';
				if (is_array($value)) {
					$return .= "\n" . $this->array_to_txt($value);
				} else {
					$return .= $value . "\n";
				}
				
			}
			
			if ($addlevel) {
				$this->identation = substr($this->identation, 0,  strlen($this->identation) - 4  );
			}
			
			return $return;
		}
	}
	
	$exposers->register_exposer('TxtExposer');
}
add_action('tainacan-register-exposers', 'myNewExposer');

```
