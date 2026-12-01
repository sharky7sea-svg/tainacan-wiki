# Tainacanのアクション

WordPressのアクションは、WordPressの処理の特定の時点で、独自のコードを実行するためのフックです。Tainacanでは、本体のファイルを変更せずに、動作を拡張・変更できます。アクションを使うには、次のように、独自の関数を対象のフックに登録します。使うのは`add_action()`関数です。

```php
add_action( 'tainacan-some-action', 'your_callback_function', 10, 2 );
function your_callback_function( $arg1, $arg2 ) {
    // Your custom code here
}
```

利用可能なTainacanのアクションと使い方は、以下の一覧を参照してください。


## `tainacan-dashboard-before-cards` <!-- {docsify-ignore} -->


ソース：[page.php](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php), [49行](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php#L49-L49)

---------------------------------
<br>

## `tainacan-dashboard-after-cards` <!-- {docsify-ignore} -->


ソース：[page.php](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php), [62行](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php#L62-L62)

---------------------------------
<br>

## `tainacan-register-vuejs-plugin` <!-- {docsify-ignore} -->

*クラス Plugins_Hooks*


引数 | 型 | 説明
-------- | ---- | -----------
`$this` |  |

ソース：[class-tainacan-plugin-hooks.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-plugin-hooks.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-plugin-hooks.php#L7-L24)

---------------------------------
<br>

## `tainacan-register-vuejs-component` <!-- {docsify-ignore} -->

*クラス Components_Hooks*


引数 | 型 | 説明
-------- | ---- | -----------
`$this` |  |

ソース：[class-tainacan-component-hooks.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-component-hooks.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-component-hooks.php#L7-L27)

---------------------------------
<br>

## `tainacan-register-admin-hooks` <!-- {docsify-ignore} -->


ソース：[class-tainacan-admin-hooks.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-admin-hooks.php), [17行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-admin-hooks.php#L17-L17)

---------------------------------
<br>

## `tainacan-enqueue-admin-scripts` <!-- {docsify-ignore} -->


ソース：[class-tainacan-admin.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/class-tainacan-admin.php), [338行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/class-tainacan-admin.php#L338-L338)

---------------------------------
<br>

## `tainacan-register-filter-type` <!-- {docsify-ignore} -->

*クラス FilterTypeHelper*


引数 | 型 | 説明
-------- | ---- | -----------
`$this` |  |

ソース：[class-tainacan-filter-type-helper.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/filter-type-helper/class-tainacan-filter-type-helper.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/filter-type-helper/class-tainacan-filter-type-helper.php#L7-L41)

---------------------------------
<br>

## `tainacan-register-metadata-type` <!-- {docsify-ignore} -->

*クラス MetadataTypeHelper*


引数 | 型 | 説明
-------- | ---- | -----------
`$this` |  |

ソース：[class-tainacan-metadata-type-helper.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/metadata-type-helper/class-tainacan-metadata-type-helper.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/metadata-type-helper/class-tainacan-metadata-type-helper.php#L7-L40)

---------------------------------
<br>

## `tainacan-enqueue-roles-scripts` <!-- {docsify-ignore} -->


ソース：[class-tainacan-roles.php](https://github.com/tainacan/tainacan/blob/master/src/views/roles/class-tainacan-roles.php), [88行](https://github.com/tainacan/tainacan/blob/master/src/views/roles/class-tainacan-roles.php#L88-L88)

---------------------------------
<br>

## `tainacan-pre-insert` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [24行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L24-L37)

---------------------------------
<br>

## `tainacan-pre-insert-Item_Metadata_Entity` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [24行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L24-L38)

---------------------------------
<br>

## `tainacan-insert` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [24行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L24-L116)

---------------------------------
<br>

## `tainacan-insert-Item_Metadata_Entity` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [24行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L24-L117)

---------------------------------
<br>

## `tainacan-pre-delete` <!-- {docsify-ignore} -->

*Tainacanのアイテムメタデータを管理するリポジトリです。*

適切な検証とログ記録を行い、アイテムメタデータの作成、更新、削除、検索を含む、すべてのデータベース操作を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` |  |
`true` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L9-L282)

---------------------------------
<br>

## `tainacan-pre-delete-Item_Metadata_Entity` <!-- {docsify-ignore} -->

*Tainacanのアイテムメタデータを管理するリポジトリです。*

適切な検証とログ記録を行い、アイテムメタデータの作成、更新、削除、検索を含む、すべてのデータベース操作を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` |  |
`true` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L9-L283)

---------------------------------
<br>

## `tainacan-deleted` <!-- {docsify-ignore} -->

*Tainacanのアイテムメタデータを管理するリポジトリです。*

適切な検証とログ記録を行い、アイテムメタデータの作成、更新、削除、検索を含む、すべてのデータベース操作を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` |  |
`true` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L9-L296)

---------------------------------
<br>

## `tainacan-deleted-Item_Metadata_Entity` <!-- {docsify-ignore} -->

*Tainacanのアイテムメタデータを管理するリポジトリです。*

適切な検証とログ記録を行い、アイテムメタデータの作成、更新、削除、検索を含む、すべてのデータベース操作を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`$item_metadata` |  |
`true` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-item-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-item-metadata.php#L9-L297)

---------------------------------
<br>

## `tainacan-pre-insert` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Entity` |

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [154行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L154-L173)

---------------------------------
<br>

## `tainacan-pre-insert-{$obj_post_type}` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Entity` |

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [154行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L154-L176)

---------------------------------
<br>

## `tainacan-pre-insert-{$obj_post_type}` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Entity` |

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [154行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L154-L209)

---------------------------------
<br>

## `tainacan-insert` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Entity` |
`$diffs` |  |
`$is_update` |  |

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [154行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L154-L238)

---------------------------------
<br>

## `tainacan-insert-{$obj_post_type}` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Entity` |

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [154行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L154-L240)

---------------------------------
<br>

## `tainacan-pre-delete` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$entity` | `\Tainacan\Entities\Entity` |
`$permanent` | `bool` | falseならごみ箱へ移動し、trueなら完全に削除します。既定値はtrueです。

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [677行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L677-L686)

---------------------------------
<br>

## `tainacan-pre-delete-{$post_type}` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$entity` | `\Tainacan\Entities\Entity` |
`$permanent` | `bool` | falseならごみ箱へ移動し、trueなら完全に削除します。既定値はtrueです。

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [677行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L677-L687)

---------------------------------
<br>

## `tainacan-deleted` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$entity` | `\Tainacan\Entities\Entity` |
`$permanent` | `bool` | falseならごみ箱へ移動し、trueなら完全に削除します。既定値はtrueです。

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [677行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L677-L702)

---------------------------------
<br>

## `tainacan-deleted-{$post_type}` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$entity` | `\Tainacan\Entities\Entity` |
`$permanent` | `bool` | falseならごみ箱へ移動し、trueなら完全に削除します。既定値はtrueです。

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [677行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L677-L703)

---------------------------------
<br>

## `tainacan-pre-insert` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$term` | `\Tainacan\Entities\Entity` |

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [112行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L112-L124)

---------------------------------
<br>

## `tainacan-pre-insert-term` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$term` | `\Tainacan\Entities\Entity` |

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [112行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L112-L125)

---------------------------------
<br>

## `tainacan-insert` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$new_entity` |  |

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [112行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L112-L172)

---------------------------------
<br>

## `tainacan-insert-term` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$new_entity` |  |

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [112行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L112-L173)

---------------------------------
<br>

## `tainacan-pre-delete` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$deleted` |  |
`$permanent` | `bool` | タームのリポジトリでは、このパラメーターを使いません。常に完全な削除になります。

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [284行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L284-L295)

---------------------------------
<br>

## `tainacan-pre-delete-term` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$deleted` |  |
`$permanent` | `bool` | タームのリポジトリでは、このパラメーターを使いません。常に完全な削除になります。

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [284行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L284-L296)

---------------------------------
<br>

## `tainacan-deleted` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$deleted` |  |
`$permanent` | `bool` | タームのリポジトリでは、このパラメーターを使いません。常に完全な削除になります。

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [284行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L284-L301)

---------------------------------
<br>

## `tainacan-deleted-term` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$deleted` |  |
`$permanent` | `bool` | タームのリポジトリでは、このパラメーターを使いません。常に完全な削除になります。

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [284行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L284-L302)

---------------------------------
<br>

## `tainacan-pre-insert` <!-- {docsify-ignore} -->

*Logエンティティを、専用のwp_tainacan_logsテーブルに保存します。*

明示的な書式指定付きの$wpdb->insert()を使い、すべての値をwpdb内部のprepare()に通して、SQLインジェクションを防ぎます。
シリアライズ可能なフィールド（old_value、new_value）は、保存前にmaybe_serialize()に通します。


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Log` |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [447行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L447-L466)

---------------------------------
<br>

## `tainacan-pre-insert-{$post_type}` <!-- {docsify-ignore} -->

*Logエンティティを、専用のwp_tainacan_logsテーブルに保存します。*

明示的な書式指定付きの$wpdb->insert()を使い、すべての値をwpdb内部のprepare()に通して、SQLインジェクションを防ぎます。
シリアライズ可能なフィールド（old_value、new_value）は、保存前にmaybe_serialize()に通します。


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Log` |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [447行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L447-L468)

---------------------------------
<br>

## `tainacan-insert` <!-- {docsify-ignore} -->

*Logエンティティを、専用のwp_tainacan_logsテーブルに保存します。*

明示的な書式指定付きの$wpdb->insert()を使い、すべての値をwpdb内部のprepare()に通して、SQLインジェクションを防ぎます。
シリアライズ可能なフィールド（old_value、new_value）は、保存前にmaybe_serialize()に通します。


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Log` |
`[]` |  |
`false` |  |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [447行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L447-L513)

---------------------------------
<br>

## `tainacan-insert-{$post_type}` <!-- {docsify-ignore} -->

*Logエンティティを、専用のwp_tainacan_logsテーブルに保存します。*

明示的な書式指定付きの$wpdb->insert()を使い、すべての値をwpdb内部のprepare()に通して、SQLインジェクションを防ぎます。
シリアライズ可能なフィールド（old_value、new_value）は、保存前にmaybe_serialize()に通します。


引数 | 型 | 説明
-------- | ---- | -----------
`$obj` | `\Tainacan\Entities\Log` |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [447行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L447-L514)

---------------------------------
<br>

## `register_metadata_types` <!-- {docsify-ignore} -->

*登録済みのすべてのメタデータタイプのクラスを取得します。*

戻り値として、次を指定できます。
CLASS（既定値）：登録済みメタデータタイプのクラス名を返します。
NAME：登録済みメタデータタイプの名前の配列を返します。


ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [793行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L793-L807)

---------------------------------
<br>

## `tainacan-taxonomy-removed-from-collection` <!-- {docsify-ignore} -->

*タクソノミー型メタデータの保存時に、コレクションで追加・削除したタクソノミーを示すフックを実行します。*

タクソノミーのリポジトリが、タクソノミー型メタデータの挿入・削除時に、タクソノミーのcollections_idsプロパティを更新するために使います。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->current_taxonomy` |  |
`$collection` |  |

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [1703行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L1703-L1725)

---------------------------------
<br>

## `tainacan-taxonomy-added-to-collection` <!-- {docsify-ignore} -->

*タクソノミー型メタデータの保存時に、コレクションで追加・削除したタクソノミーを示すフックを実行します。*

タクソノミーのリポジトリが、タクソノミー型メタデータの挿入・削除時に、タクソノミーのcollections_idsプロパティを更新するために使います。


引数 | 型 | 説明
-------- | ---- | -----------
`$new_tax` |  |
`$collection` |  |

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [1703行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L1703-L1729)

---------------------------------
<br>

## `tainacan-taxonomy-removed-from-collection` <!-- {docsify-ignore} -->

*Tainacanのメタデータ定義を管理するリポジトリです。*

メタデータの作成を含む、すべてのデータベース操作を扱います。
適切な検証とログ記録を行い、更新、削除、検索を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`$removed_tax` |  |
`$collection` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L10-L1780)

---------------------------------
<br>

## `register_filter_types` <!-- {docsify-ignore} -->

*登録済みのすべてのフィルタータイプのクラスを取得します。*

戻り値として、次を指定できます。
CLASS（既定値）：登録済みフィルタータイプのクラス名を返します。
NAME：登録済みフィルタータイプの名前の配列を返します。


ソース：[class-tainacan-filters.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-filters.php), [305行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-filters.php#L305-L319)

---------------------------------
<br>

## `tainacan-register-importers` <!-- {docsify-ignore} -->


ソース：[class-tainacan-importer-handler.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/importer/class-tainacan-importer-handler.php), [83行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/importer/class-tainacan-importer-handler.php#L83-L83)

---------------------------------
<br>

## `tainacan-register-generic_process` <!-- {docsify-ignore} -->


ソース：[class-tainacan-generic-handler.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/generic-process/class-tainacan-generic-handler.php), [41行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/generic-process/class-tainacan-generic-handler.php#L41-L41)

---------------------------------
<br>

## `tainacan-register-exporters` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$this` |  |

ソース：[class-tainacan-exporter-handler.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/exporter/class-tainacan-exporter-handler.php), [54行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/exporter/class-tainacan-exporter-handler.php#L54-L54)

---------------------------------
<br>

## `tainacan-register-exposers` <!-- {docsify-ignore} -->

*エクスポーザーのクラスを読み込みます。*


引数 | 型 | 説明
-------- | ---- | -----------
`$this` |  |

ソース：[class-tainacan-exposers-handler.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-exposers-handler.php), [8行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-exposers-handler.php#L8-L47)

---------------------------------
<br>

## `tainacan-oai-response` <!-- {docsify-ignore} -->

*OAI-PMHのXMLレスポンスを構築した後、送信する前に実行します。*

プラグインが本文をキャッシュしたり、動作の観測データを記録したりできます。


引数 | 型 | 説明
-------- | ---- | -----------
`$xml_string` | `string` | レスポンスの本文です。
`$verb` | `string` | リクエストされた動詞です。
`$params` | `array` | リクエストのパラメーターです。
`$from_cache` | `bool` | 本文が、通常の処理を省略するフィルターで生成されたかどうかです。

ソース：[class-tainacan-rest-oaipmh-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php), [509行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php#L509-L518)

---------------------------------
<br>

## `tainacan-api-collection-created` <!-- {docsify-ignore} -->

*コレクションの構造を持つJSONを受け取り、挿入に成功した場合は、コレクションのオブジェクトをJSONで返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$response` |  |
`$request` | `\WP_REST_Request` |

ソース：[class-tainacan-rest-collections-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-collections-controller.php), [475行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-collections-controller.php#L475-L510)

---------------------------------
<br>

## `tainacan-api-item-updated` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$updated_item` |  |
`$attributes` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [1002行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L1002-L1033)

---------------------------------
<br>

## `tainacan-api-item-duplicated` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$item` |  |
`$new_item` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [1142行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L1142-L1234)

---------------------------------
<br>

## `tainacan-submission-item-finish` <!-- {docsify-ignore} -->

*Tainacanのアイテムを管理するREST APIコントローラーです。*

コレクション内のアイテムの作成、更新、削除、検索を含む、アイテム操作のすべてのREST APIエンドポイントを扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`$item` |  |
`$request` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [11行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L11-L1564)

---------------------------------
<br>

## `tainacan-register-mappers` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$this` |  |

ソース：[class-tainacan-mappers-handler.php](https://github.com/tainacan/tainacan/blob/master/src/classes/mappers/class-tainacan-mappers-handler.php), [46行](https://github.com/tainacan/tainacan/blob/master/src/classes/mappers/class-tainacan-mappers-handler.php#L46-L46)

---------------------------------
<br>

## `tainacan-upload-folder-renamed` <!-- {docsify-ignore} -->

*アイテムやコレクションの保存時に、ステータスが変更されたか、非公開フォルダーのプレフィックスを追加・削除するために、アップロードディレクトリの名前を変更する必要があるかを確認します。*

TODO：アイテムやコレクションの削除時には、フォルダーも削除する必要があります。ただし、削除後には使えない可能性がある情報でパスを組み立てる必要があり、難しい課題です。


引数 | 型 | 説明
-------- | ---- | -----------
`$check_folder` |  |
`$folder` |  |

ソース：[class-tainacan-private-files.php](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-private-files.php), [397行](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-private-files.php#L397-L457)

---------------------------------
<br>

## `tainacan-upload-folder-renamed` <!-- {docsify-ignore} -->

*一括編集でアイテムのステータスを変更した後、そのフォルダーをすべて改名します。*

TODO：パフォーマンス上の問題があるため、今後の一括編集のリファクタリングで対応する必要があります。


引数 | 型 | 説明
-------- | ---- | -----------
`$found[0]` |  |
`$target` |  |

ソース：[class-tainacan-private-files.php](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-private-files.php), [478行](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-private-files.php#L478-L511)

---------------------------------
<br>

## `tainacan-pre-insert-attachment` <!-- {docsify-ignore} -->

*URLから添付ファイルを挿入します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$blob` | `\Tainacan\blob` | 添付ファイルのビットストリームです。
`$filename` | `string` | 作成するファイルの名前です。
`$post_id` | `int` | 任意：添付先の投稿です。添付先がなければ空にします。

ソース：[class-tainacan-media.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php), [422行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php#L422-L432)

---------------------------------
<br>

## `tainacan-post-insert-attachment` <!-- {docsify-ignore} -->

*URLから添付ファイルを挿入します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$attach_id` |  |
`$attach_data` |  |
`$post_id` | `int` | 任意：添付先の投稿です。添付先がなければ空にします。

ソース：[class-tainacan-media.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php), [422行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php#L422-L479)

---------------------------------
<br>

## `tainacan-bulk-edit-set-status` <!-- {docsify-ignore} -->

*現在のグループのすべてのアイテムに、ステータスを設定します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |
`$this->get_id()` |  |
`$select_q` |  |
`$query` |  |

ソース：[class-tainacan-bulk-edit.php](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-bulk-edit.php), [225行](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-bulk-edit.php#L225-L252)

---------------------------------
<br>

<p align="center"><a href="https://github.com/pronamic/wp-documentor"><img src="https://cdn.jsdelivr.net/gh/pronamic/wp-documentor@main/logos/pronamic-wp-documentor.svgo-min.svg" alt="Pronamic WordPress Documentor" width="32" height="32"></a><br><em>生成ツール：<a href="https://github.com/pronamic/wp-documentor">Pronamic WordPress Documentor</a> <code>1.2.0</code></em><p>

