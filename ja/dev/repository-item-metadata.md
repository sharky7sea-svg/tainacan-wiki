# アイテムのメタデータ

アイテムのメタデータエンティティは、あるアイテムにおける、1つのメタデータの値です。投稿ではありません。値はメタデータタイプに応じて、投稿メタ、タームとの関連付け、またはアイテム自体に保存されます。リポジトリは`tainacan_item_metadata()`です。

メタデータの定義は別のエンティティです。[メタデータ](/ja/dev/repository-metadata.md)を参照してください。

## 値の保存

アイテムとメタデータを読み込んでから、値を構築します。コンストラクターと`set_value()`はメモリ内の状態だけを変更します。`insert()`が書き込みを行います。メタデータIDはフィールドの定義を指し、値を格納した行を指すものではありません。レコードが存在しない場合や読み取りできない場合、`fetch()`は空の配列を返します。`return`行は関数の中に記述します。レコードの作成とタクソノミーの割り当てについては、[使用例](/ja/dev/internal-api.md#使用例)で説明しています。

```php
// Load the item and the field definition. Nothing is written yet.
$item = tainacan_items()->fetch( $item_id );
$metadatum = tainacan_metadata()->fetch( $metadatum_id );

if ( ! $item instanceof \Tainacan\Entities\Item || ! $metadatum instanceof \Tainacan\Entities\Metadatum ) {
	return;
}

// insert() does not check capabilities.
if ( ! $item->can_edit() ) {
	return;
}

// Bind the two records and set the value in memory.
$item_metadata = new \Tainacan\Entities\Item_Metadata_Entity( $item, $metadatum );
$item_metadata->set_value( 'Oil' );

// validate() must pass before insert() stores the value.
if ( $item_metadata->validate() ) {
	$item_metadata = tainacan_item_metadata()->insert( $item_metadata );
}
```

コアのタイトルまたは説明のメタデータを保存すると、アイテムの投稿も更新されます。`get_value()`は、これらのコアプロパティを含め、保存された値を読み取ります。

`delete_metadata()`は、そのアイテムとメタデータに対応する保存済みの値を削除します。

## 値の読み取り

`fetch( $item )`は、そのアイテムのコレクションにある各メタデータについて、アイテムのメタデータエンティティを1つずつ、コレクション内の順序で返します。一覧には継承したメタデータも含まれます。空の値も含まれるため、呼び出し側はどのフィールドが存在するかを把握できます。

```php
$values = tainacan_item_metadata()->fetch( $item );

foreach ( $values as $item_metadata ) {
	$label = $item_metadata->get_metadatum()->get_name();
	$value = $item_metadata->get_value();
}
```

値を含めずに定義の一覧を取得するには、`tainacan_metadata()->fetch_by_collection()`を使用します。[メタデータ](/ja/dev/repository-metadata.md#読み取り)を参照してください。

## 複数値とターム

メタデータに`set_multiple('yes')`が設定されている場合、値は配列です。`insert()`は、それまでの値の集合を置き換えます。

```php
$item_metadata->set_value( array( 'Oil', 'Tempera' ) );
```

タクソノミー型のメタデータにはタームIDを保存します。IDを1つ渡すか、メタデータが複数値を受け付ける場合にはIDの配列を渡してください。タームは、そのメタデータに設定されたタクソノミーに属している必要があります。タームの作成と割り当てについては、[タクソノミーの値の設定](/ja/dev/internal-api.md#タクソノミーの値の設定)を参照してください。[ターム](/ja/dev/repository-terms.md)も参照してください。

## クラスリファレンス

[リポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Item_Metadata.md) · [エンティティ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Item_Metadata_Entity.md) · [内部API](/ja/dev/internal-api.md)
