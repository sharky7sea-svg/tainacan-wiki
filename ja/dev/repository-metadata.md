# メタデータ

メタデータ（metadatum）は、`tainacan-metadatum`タイプの投稿です。1つのフィールドについて、名前、メタデータタイプ、値が必須かどうか、複数の値を持てるかどうかを定義します。共通の手順は[内部API](/ja/dev/internal-api.md)で説明しています。リポジトリは`tainacan_metadata()`です。

アイテムに入力された値は、別のエンティティです。[アイテムのメタデータ](/ja/dev/repository-item-metadata.md)を参照してください。

## 作成

`set_collection()`は、メタデータをコレクションに結び付けます。`set_metadata_type()`には、メタデータタイプのクラス名を渡します。`set_status('publish')`で利用可能にします。

```php
$metadatum = new \Tainacan\Entities\Metadatum();
$metadatum->set_name( 'Technique' );
$metadatum->set_status( 'publish' );
$metadatum->set_collection( $collection );
$metadatum->set_metadata_type( 'Tainacan\Metadata_Types\Text' );

if ( $metadatum->validate() ) {
	$metadatum = tainacan_metadata()->insert( $metadatum );
}
```

`set_required('yes')`と`set_multiple('yes')`は、それぞれのオプションを有効にします。指定できる値は`yes`と`no`です。タクソノミー型のメタデータには、`Tainacan\Metadata_Types\Taxonomy`と、`taxonomy_id`を指定した`set_metadata_type_options()`を使用します。[タクソノミー](/ja/dev/repository-taxonomies.md)を参照してください。

コレクションを作成すると、コアのタイトル・説明メタデータも作成されます。`get_core_title_metadatum()`と`get_core_description_metadatum()`は、指定したコレクションのこれらのメタデータを返します。

## 読み取り

`fetch_by_collection( $collection )`は、そのコレクションのメタデータをコレクション内の順序で返します。親コレクションとリポジトリから継承したメタデータも含みます。`fetch()`と`fetch_one()`は[内部API](/ja/dev/internal-api.md#読み取り)に従い、この継承を適用しません。

```php
$metadata = tainacan_metadata()->fetch_by_collection( $collection );
```

`fetch_ids()`と`fetch_ids_by_collection()`は、IDを返します。`fetch_by_metadata_section()`は、一覧を1つのセクションに限定します。

## メタデータセクション

メタデータセクションは、`tainacan-metasection`タイプの投稿です。アイテムのフォーム上でメタデータをグループ化します。リポジトリは`tainacan_metadata_sections()`です。

どのコレクションにも既定のセクションがあります。これは投稿として保存されません。スラッグは`default_section`で、`get_default_section( $collection )`がオブジェクトを構築します。ほかのセクションが指定されていないメタデータは、このセクションに属します。

```php
$section = new \Tainacan\Entities\Metadata_Section();
$section->set_name( 'Physical description' );
$section->set_status( 'publish' );
$section->set_collection( $collection );

if ( $section->validate() ) {
	$section = tainacan_metadata_sections()->insert( $section );
	$metadatum->set_metadata_section_id( $section->get_id() );

	if ( $metadatum->validate() ) {
		$metadatum = tainacan_metadata()->insert( $metadatum );
	}
}
```

`fetch_by_collection( $collection )`は、そのコレクションのセクションを返します。親から継承したセクションも含みます。`add_metadata()`と`get_metadata_object_list()`は、保存済みセクションへのメタデータの追加と、その一覧の取得を行います。

## リポジトリのメタデータ

リポジトリのメタデータは、`tainacan_metadata()->get_default_metadata_attribute()`が返すコレクションID`default`を使用します。その値を`set_collection_id()`に渡してください。`fetch_by_collection()`は、これらのメタデータをすべてのコレクションに含めます。

## クラスリファレンス

[メタデータのリポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Metadata.md) · [メタデータ（英語）](/dev/phpdoc/classes/Tainacan/Entities/Metadatum.md)

[セクションのリポジトリ（英語）](/dev/phpdoc/classes/Tainacan/Repositories/Metadata_Sections.md) · [メタデータセクション（英語）](/dev/phpdoc/classes/Tainacan/Entities/Metadata_Section.md)

[内部API](/ja/dev/internal-api.md)
