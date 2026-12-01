# フィルター

フィルターは、`tainacan-filter`タイプの投稿です。コレクションのファセット検索で、1つのメタデータを絞り込みに使えるようにします。共通の手順は[内部API](/ja/dev/internal-api.md)で説明しています。リポジトリは`tainacan_filters()`です。

## 作成

`set_collection()`と`set_metadatum()`は、フィルターの関連付けを行います。`set_filter_type()`には、フィルタータイプのクラス名を渡します。そのタイプは、対象のメタデータのプリミティブ型に対応している必要があり、対応していなければ`validate()`は失敗します。テキスト型のメタデータには、`Tainacan\Filter_Types\Selectbox`を使用できます。

```php
$filter = new \Tainacan\Entities\Filter();
$filter->set_name( 'Technique' );
$filter->set_status( 'publish' );
$filter->set_collection( $collection );
$filter->set_metadatum( $metadatum );
$filter->set_filter_type( 'Tainacan\Filter_Types\Selectbox' );

if ( $filter->validate() ) {
	$filter = tainacan_filters()->insert( $filter );
}
```

`fetch_filter_types()`は、登録済みのフィルタータイプのクラスを一覧にします。`register_filter_type()`は、プラグインからフィルタータイプを追加します。

## 読み取り

`fetch_by_collection( $collection )`は、そのコレクションのフィルターをコレクション内の順序で返します。親コレクションとリポジトリから継承したフィルターも含みます。

```php
$filters = tainacan_filters()->fetch_by_collection( $collection );
```

コレクションを指定しない`fetch()`は、[内部API](/ja/dev/internal-api.md#読み取り)に従います。

## クラスリファレンス

[リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Filters.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Filter.md) · [内部API](/ja/dev/internal-api.md)
