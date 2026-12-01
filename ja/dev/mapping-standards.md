# マッピング規格

マッピング規格は、メタデータの規格を宣言するものです。リポジトリで利用可能になり、有効化されると、コレクションのメタデータをその規格にマッピングできます。

## 構造

マッピング規格には、次の属性があります。

### 名前

```php
String $name
```

マッピング規格の名前です。

### メタデータ

```php
Array or false $metadata
```

このマッピングが持つメタデータ、ターム、属性の一覧です。コレクションのメタデータをマッピングできる要素を表します。

各メタデータには、次の属性があります。

- `slug` - 元の語彙やオントロジーの属性名を参照する、メタデータの名前です（例：title）。
- `label` - 人が読める表示名です。
- `URI` - 元のオントロジーや語彙における、このタームや属性のURIです。
- `metadata_type` - そのメタデータに推奨されるタイプです。

次の形式の配列です。

```php
['slug'] => [
	'URI' => 'http://...',
	'label' => 'Label',
	'metadata_type' => 'date',
]
```

### 追加のカスタムメタデータの許可

    Boolean $allow_extra_metadata

このマッピングが、追加のカスタムメタデータを許可するかどうかを示す真偽値です。

### コンテキストURL／語彙URL

    String $context_url

オントロジーや語彙のURLです。たとえば、`http://schema.org`や`http://dublincore.org/documents/dcmi-terms/`です。

### タイプ

    String $type

このマッピングが参照するオントロジーのクラスです。該当する場合は、たとえばSchema.orgのクラスである`CreativeWork`を指定します。

### ヘッダー

    String $header

APIレスポンスに追加するヘッダーです。たとえば、Dublin Coreをマッパーとして使う際にXMLヘッダーにRDFを追加する必要がある場合は、次のようになります。

```php
public $header = '<?xml version="1.0"?><!DOCTYPE rdf:RDF SYSTEM "http://dublincore.org/2000/12/01-dcmes-xml-dtd.dtd"><rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" ></rdf:RDF>';
```

### プレフィックス

    String $prefix

キーのラベルに付ける、任意のプレフィックスです。たとえば、XMLで公開する際のDublin Coreの`dc:`です。

### 新しいマッパーの登録

新しいマッパーを登録するには、次のように`tainacan-register-mappers`フックにアクションを追加する必要があります。

```php
	function myNewMapper($exposers) {
		$exposers->register_mapper('Tainacan\Exposers\Mappers\NewMapper');
	}
	add_action('tainacan-register-mappers', 'myNewMapper');
```

## 例

```php
namespace Tainacan\Exposers\Mappers;

/**
 * Support Dublin Core Mapping
 * http://purl.org/dc/elements/1.1/
 *
 */
class Dublin_Core extends Mapper {
	public $slug = 'dublin-core';
	public $name = 'Dublin Core';
	public $allow_extra_metadata = true;
	public $context_url = 'http://dublincore.org/documents/dcmi-terms/';
	public $header = '<?xml version="1.0"?><!DOCTYPE rdf:RDF SYSTEM "http://dublincore.org/2000/12/01-dcmes-xml-dtd.dtd"><rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" ></rdf:RDF>';
	public $prefix = 'dc:';
	public $metadata = [
		'contributor' => [
			'URI' => 'http://purl.org/dc/elements/1.1/contributor',
			'label' => 'Contributor'
		],
		'coverage' => [
			'URI' => 'http://purl.org/dc/elements/1.1/coverage',
			'label' => 'Coverage'
		],
		'creator' => [
			'URI' => 'http://purl.org/dc/elements/1.1/creator',
			'label' => 'Creator'
		],
	...
```

```php
namespace Tainacan\Exposers\Mappers;

class CreativeWorks extends Mapper {
	public $name = 'Schema.org Creative Works';
	public $slug = 'creative-works';
	public $metadata = [
		'name' => [
			'label': 'Name',
			'URI': 'http://schema.org/name'
		],
		'alternativeHeadline' => [
			'label': 'Alternative Headline',
			'URI': 'http://schema.org/alternativeHeadline'
		],
		... And so on...
	],
	public $allow_extra_fields = false;
	public $context_url = 'http://schema.org';
	public $type = 'CreativeWork';
}
```
