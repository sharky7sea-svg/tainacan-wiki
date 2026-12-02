# Tainacanのフィルター

WordPressのフィルターは、WordPressの処理の特定の時点で、データを変更するためのフックです。Tainacanでは、本体のファイルを変更せずに、動作を拡張・変更できます。フィルターを使うには、次のように、独自の関数を対象のフックに登録します。使うのは`add_filter()`関数です。

```php
add_filter( 'tainacan-some-filter', 'your_callback_function', 10, 2 );
function your_callback_function( $arg1, $arg2 ) {
    // Your custom code here
}
```

利用可能なTainacanのフィルターと使い方は、以下の一覧を参照してください。


## `tainacan-i18n` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`[
    // Comparators
    'is_equal_to' => __('Equal', 'tainacan'),
    'is_not_equal_to' => __('Not equal', 'tainacan'),
    'contains' => __('Contains', 'tainacan'),
    'not_contains' => __('Do not contain', 'tainacan'),
    'greater_than' => __('Greater than', 'tainacan'),
    'less_than' => __('Less than', 'tainacan'),
    'greater_than_or_equal_to' => __('Greater than or equal to', 'tainacan'),
    'less_than_or_equal_to' => __('Less than or equal to', 'tainacan'),
    'before' => __('Before', 'tainacan'),
    'after' => __('After', 'tainacan'),
    'before_or_on_day' => __('Before (inclusive)', 'tainacan'),
    'after_or_on_day' => __('After (inclusive)', 'tainacan'),
    'has_value' => __('Has value', 'tainacan'),
    'has_no_value' => __('Has no value', 'tainacan'),
    // Tainacan common terms
    'repository' => __('Repository', 'tainacan'),
    'collections' => __('Collections', 'tainacan'),
    'items' => __('Items', 'tainacan'),
    /* translators: Plural, a list of metadata */
    'metadata' => __('Metadata', 'tainacan'),
    'metadata_types' => __('Metadata types', 'tainacan'),
    'filters' => __('Filters', 'tainacan'),
    'taxonomies' => __('Taxonomies', 'tainacan'),
    'activities' => __('Activities', 'tainacan'),
    'collection' => __('Collection', 'tainacan'),
    'item' => __('Item', 'tainacan'),
    /* translators: The singular unit of metadata */
    'metadatum' => __('Metadatum', 'tainacan'),
    'filter' => __('Filter', 'tainacan'),
    'taxonomy' => __('Taxonomy', 'tainacan'),
    'activity' => __('Activity', 'tainacan'),
    'term' => __('Term', 'tainacan'),
    'terms' => __('Terms', 'tainacan'),
    'mapping' => __('Mapping', 'tainacan'),
    'importers' => __('Importers', 'tainacan'),
    'processes' => __('Processes', 'tainacan'),
    'sequence' => __('Sequence', 'tainacan'),
    'exporters' => __('Exporters', 'tainacan'),
    'capabilities' => __('Capabilities', 'tainacan'),
    // Actions
    'close' => __('Close', 'tainacan'),
    'edit' => __('Edit', 'tainacan'),
    'settings' => __('Settings', 'tainacan'),
    'new' => __('New', 'tainacan'),
    'add_value' => __('Add value', 'tainacan'),
    'import' => __('Import', 'tainacan'),
    'export' => __('Export', 'tainacan'),
    'cancel' => __('Cancel', 'tainacan'),
    'remove_point' => __('Remove point', 'tainacan'),
    'remove_value' => __('Remove value', 'tainacan'),
    'remove_a_value' => __('Remove a value', 'tainacan'),
    'clear_values' => __('Clear values', 'tainacan'),
    'remove_filter' => __('Remove filter', 'tainacan'),
    'save' => __('Save', 'tainacan'),
    'next' => __('Next', 'tainacan'),
    'previous' => __('Previous', 'tainacan'),
    'back' => __('Back', 'tainacan'),
    'exit' => __('Exit', 'tainacan'),
    'see' => __('View', 'tainacan'),
    'search' => __('Search', 'tainacan'),
    'advanced_search' => __('Advanced search', 'tainacan'),
    'continue' => __('Continue', 'tainacan'),
    'add_one_item' => __('Add one item', 'tainacan'),
    'add_items_bulk' => __('Bulk add items', 'tainacan'),
    'add_items_external_source' => __('Add items from an external source', 'tainacan'),
    'new_mapped_item' => __('New mapped collection', 'tainacan'),
    'new_blank_collection' => __('New blank collection', 'tainacan'),
    'split' => __('Split', 'tainacan'),
    'unified' => __('Unified', 'tainacan'),
    'add_another_search_criterion' => __('Add another search criterion', 'tainacan'),
    'add_one_search_criterion' => __('Add one search criterion', 'tainacan'),
    'remove_search_criterion' => __('Remove search criterion', 'tainacan'),
    'clear_search' => __('Clear search', 'tainacan'),
    'run' => __('Run', 'tainacan'),
    'edit_search' => __('Edit search', 'tainacan'),
    'apply' => __('Apply', 'tainacan'),
    'add_another_bulk_edit' => __('Add another bulk edit criterion', 'tainacan'),
    'add_one_bulk_edit' => __('Add one bulk edit criterion', 'tainacan'),
    'remove_bulk_edit' => __('Remove bulk edit criterion', 'tainacan'),
    'set_new_value' => __('Set new value', 'tainacan'),
    'replace_value' => __('Replace value', 'tainacan'),
    'copy_value' => __('Copy value from', 'tainacan'),
    'finish' => __('Finish', 'tainacan'),
    'select_to_create' => __('select to create', 'tainacan'),
    'new_bulk_edit_criterion' => __('New bulk edit criterion', 'tainacan'),
    'add_bulk_edit_criterion_to_process_queue' => __('Add bulk edit criterion to the queue', 'tainacan'),
    'undo' => __('Undo', 'tainacan'),
    'delete' => __('Delete', 'tainacan'),
    'skip' => __('Skip', 'tainacan'),
    'add' => __('Add', 'tainacan'),
    'show' => __('Show', 'tainacan'),
    // Wordpress Comments Status
    'comments_status_open' => __('Open', 'tainacan'),
    'comments_status_closed' => __('Closed', 'tainacan'),
    // Wordpress Status
    /* translators: The noun for the public/published status */
    'status_publish' => __('Publish', 'tainacan'),
    'status_publish_description' => __('Everyone can see it.', 'tainacan'),
    /* translators: Also the noun for the public/published status */
    'status_public' => __('Public', 'tainacan'),
    /* translators: The noun for the draft status, not the verb */
    'status_draft' => __('Draft', 'tainacan'),
    'status_draft_description' => __('Not ready to be published.', 'tainacan'),
    /* translators: The noun for the trash pending, not the verb */
    'status_pending' => __('Pending', 'tainacan'),
    'status_pending_description' => __('Pending review before publishing.', 'tainacan'),
    'status_private' => __('Private', 'tainacan'),
    'status_private_description' => __('Only you and those with permission can see it.', 'tainacan'),
    /* translators: The noun for the trash status, not the verb */
    'status_trash' => __('Trash', 'tainacan'),
    'status_trash_description' => __('Deleted, but not permanently.', 'tainacan'),
    'status_auto-draft' => __('Automatic draft', 'tainacan'),
    'label_open_access' => __('Open access', 'tainacan'),
    'label_restrict_access' => __('Restrict access', 'tainacan'),
    'label_open_advanced_search' => __('Open advanced search', 'tainacan'),
    'label_close_advanced_search' => __('Close advanced search', 'tainacan'),
    'label_show_more_options' => __('Show more options', 'tainacan'),
    // Page Titles (used mainly on Router)
    'title_repository_collections_page' => __('Collections', 'tainacan'),
    'title_items_page' => __('All items from all collections', 'tainacan'),
    'title_my_items_page' => __('My items', 'tainacan'),
    'title_repository_metadata_page' => __('Repository Metadata', 'tainacan'),
    'title_repository_filters_page' => __('Repository Filters', 'tainacan'),
    'title_taxonomies_page' => __('Taxonomies', 'tainacan'),
    'title_terms_page' => __('Terms', 'tainacan'),
    'title_repository_activities_page' => __('Repository Activities', 'tainacan'),
    'title_repository_reports_page' => __('Repository Reports', 'tainacan'),
    'title_reports' => __('Reports', 'tainacan'),
    'title_collection_page' => __('Items from Collection', 'tainacan'),
    'title_my_items_collection_page' => __('My items from', 'tainacan'),
    'title_item_page' => __('Item', 'tainacan'),
    'title_metadatum_page' => __('Metadata', 'tainacan'),
    'title_collection_activities' => __('Collection Activities', 'tainacan'),
    'title_filter_page' => __('Filter', 'tainacan'),
    'title_taxonomy_page' => __('Taxonomy', 'tainacan'),
    'title_term_edit' => __('Term edit', 'tainacan'),
    'title_term_creation' => __('Create a new term', 'tainacan'),
    'title_activity_page' => __('Activity', 'tainacan'),
    'title_create_collection' => __('Collection Creation', 'tainacan'),
    'title_create_taxonomy_page' => __('Taxonomy Creation', 'tainacan'),
    'title_create_item_collection' => __('Create Item on Collection', 'tainacan'),
    'title_create_filter' => __('Filter Creation', 'tainacan'),
    'title_collection_settings' => __('Settings of Collection', 'tainacan'),
    'title_edit_item' => __('Edit Item', 'tainacan'),
    'title_taxonomy_edit_page' => __('Edit Taxonomy', 'tainacan'),
    'title_filter_edit' => __('Edit Filter', 'tainacan'),
    'title_metadatum_edit' => __('Edit Metadata', 'tainacan'),
    'title_collection_metadata_edit' => __('Edit Metadata of', 'tainacan'),
    'title_collection_filters_edit' => __('Edit Filters of', 'tainacan'),
    'title_collection_reports' => __('Reports of', 'tainacan'),
    'title_importer_page' => __('Importer', 'tainacan'),
    'title_importer_mapping_page' => __("Metadata Mapping", 'tainacan'),
    'title_importers_page' => __('Importers', 'tainacan'),
    'title_export_collection_page' => __('Export Collection Page', 'tainacan'),
    'title_export_item_page' => __('Export Item', 'tainacan'),
    'title_exporters_page' => __('Exporters', 'tainacan'),
    'title_processes_page' => __('Processes', 'tainacan'),
    'title_item_bulk_add' => __('Bulk Add Items', 'tainacan'),
    'title_exporter_page' => __('Exporter', 'tainacan'),
    'title_collection_capabilities' => __('Capabilities Related to the Collection', 'tainacan'),
    'title_repository_capabilities' => __('Capabilities Related to the Repository', 'tainacan'),
    'title_slides-help-modal' => __('Welcome to the slides view mode', 'tainacan'),
    // Labels (used mainly on Aria Labels and Inputs)
    'label' => __('Label', 'tainacan'),
    /* translators: The verb to clear */
    'label_clean' => __('Clear', 'tainacan'),
    'label_none' => __('None', 'tainacan'),
    'label_clear_filters' => __('Clear filters', 'tainacan'),
    'label_and' => __('and', 'tainacan'),
    'label_or' => __('or', 'tainacan'),
    'label_selected' => __('Selected', 'tainacan'),
    'label_nothing_selected' => __('Nothing selected', 'tainacan'),
    'label_relationship_new_search' => __('New Search', 'tainacan'),
    'label_relationship_items_found' => __('Items found', 'tainacan'),
    'label_menu' => __('Menu', 'tainacan'),
    'label_main_menu' => __('Main Menu', 'tainacan'),
    'label_collection_menu' => __('Collection Menu', 'tainacan'),
    'label_title' => __('Title', 'tainacan'),
    'label_settings' => __('Settings', 'tainacan'),
    'label_actions' => __('Actions', 'tainacan'),
    'label_name' => __('Name', 'tainacan'),
    'label_description' => __('Description', 'tainacan'),
    'label_status' => __('Status', 'tainacan'),
    'label_slug' => __('Slug', 'tainacan'),
    'label_image' => __('Image', 'tainacan'),
    'label_thumbnail' => __('Thumbnail', 'tainacan'),
    'label_thumbnail_alt' => __('Alternative text', 'tainacan'),
    'label_generate_ai' => __('Generate with AI', 'tainacan'),
    'label_regenerate_ai' => __('Regenerate with AI', 'tainacan'),
    'label_empty_thumbnail' => __('Empty thumbnail', 'tainacan'),
    'label_empty_term_image' => __('Empty term image', 'tainacan'),
    'label_parent_collection' => __('Parent collection', 'tainacan'),
    'label_no_parent_collection' => __('No parent collection', 'tainacan'),
    'label_button_view' => __('Button View', 'tainacan'),
    'label_button_edit' => __('Button Edit', 'tainacan'),
    'label_button_delete' => __('Button Delete', 'tainacan'),
    'label_button_untrash' => __('Button Remove from Trash', 'tainacan'),
    'label_button_delete_header_image' => __('Button Delete Header Image', 'tainacan'),
    'label_button_edit_thumb' => __('Button Edit Thumbnail', 'tainacan'),
    'label_button_edit_header_image' => __('Button Edit Header Image', 'tainacan'),
    'label_button_edit_document' => __('Button Edit Document', 'tainacan'),
    'label_button_index_document' => __('Button View Document Content', 'tainacan'),
    'label_button_delete_document' => __('Button Delete Document', 'tainacan'),
    'label_choose_thumb' => __('Choose Thumbnail', 'tainacan'),
    'label_button_delete_thumb' => __('Button Delete Thumbnail', 'tainacan'),
    'label_collections_per_page' => __('Collections per Page:', 'tainacan'),
    'label_taxonomies_per_page' => __('Taxonomies per Page:', 'tainacan'),
    'label_terms_per_page' => __('Terms per Page:', 'tainacan'),
    'label_activities_per_page' => __('Activities per Page:', 'tainacan'),
    'label_items_per_page' => __('Items per Page:', 'tainacan'),
    'label_attachments_per_page' => __('Attachments per Page:', 'tainacan'),
    'label_processes_per_page' => __('Processes per Page:', 'tainacan'),
    'label_go_to_page' => __('Go to Page:', 'tainacan'),
    'label_go_to_collection' => __('Go to collection', 'tainacan'),
    'label_go_to_taxonomy' => __('Go to taxonomy', 'tainacan'),
    'label_go_to_metadatum' => __('Go to metadatum', 'tainacan'),
    'label_go_to_filter' => __('Go to filter', 'tainacan'),
    'label_go_to_term' => __('Go to term', 'tainacan'),
    'label_go_to_item' => __('Go to item', 'tainacan'),
    /* translators: 'Active' here refers to a mode that the metadata are, not a verb or action */
    'label_active_metadata' => __('Active Metadata', 'tainacan'),
    'label_available_metadata' => __('Available Metadata', 'tainacan'),
    'label_available_metadata_types' => __('Available Metadata Types', 'tainacan'),
    /* translators: 'Active' here refers to a mode that the filters are, not a verb or action */
    'label_active_filters' => __('Active Filters', 'tainacan'),
    'label_filter_type' => __('Filter Type', 'tainacan'),
    'label_available_filters' => __('Available Filters', 'tainacan'),
    'label_available_filter_types' => __('Available Filter Types', 'tainacan'),
    'label_per_page' => __('per Page', 'tainacan'),
    'label_displayed_metadata' => __('Displayed metadata', 'tainacan'),
    'label_required' => __('Required', 'tainacan'),
    'label_allow_multiple' => __('Allow multiple values', 'tainacan'),
    'label_default_value' => __('Default value', 'tainacan'),
    'label_unique_value' => __('Unique value across items', 'tainacan'),
    'label_yes' => __('Yes', 'tainacan'),
    'label_no' => __('No', 'tainacan'),
    'label_collection_related' => __('Collection related', 'tainacan'),
    'label_metadata_for_search' => __('Metadata for search', 'tainacan'),
    'label_select_taxonomy' => __('Select taxonomy', 'tainacan'),
    'label_input_type' => __('Input type', 'tainacan'),
    'label_input_type_selectbox' => __('Selectbox', 'tainacan'),
    'label_input_type_radio' => __('Radio', 'tainacan'),
    'label_input_type_checkbox' => __('Checkbox', 'tainacan'),
    'label_input_type_selection_buttons' => __('Selection buttons', 'tainacan'),
    'label_input_type_tag_input' => __('Tag Input', 'tainacan'),
    'label_taxonomy_allow_new_terms' => __('Allow new terms', 'tainacan'),
    'label_selectbox_init' => __('Select', 'tainacan'),
    'label_insert_options' => __('Insertion options', 'tainacan'),
    'label_insert_items' => __('Insert items', 'tainacan'),
    'label_available_terms' => __('Available terms', 'tainacan'),
    'label_some_available_terms' => __('Some available terms', 'tainacan'),
    'label_attachments' => __('Attachments', 'tainacan'),
    'label_attachment' => __('Attachment', 'tainacan'),
    'label_enabled' => __('Enabled', 'tainacan'),
    'label_disabled' => __('Disabled', 'tainacan'),
    'label_creation' => __('Creation', 'tainacan'),
    'label_creation_date' => __('Creation date', 'tainacan'),
    'label_relevance' => __('Relevance', 'tainacan'),
    'label_modification_date' => __('Modification date', 'tainacan'),
    'label_collection_items' => __('Collection Items', 'tainacan'),
    'label_collection_metadata' => __('Collection Metadata', 'tainacan'),
    'label_collection_filters' => __('Collection Filters', 'tainacan'),
    'label_parent_term' => __('Parent Term', 'tainacan'),
    'label_children_terms' => __('children terms', 'tainacan'),
    'label_new_term' => __('New Term', 'tainacan'),
    'label_create_new_term' => __('Create New Term', 'tainacan'),
    'label_create_and_select' => __('Create and Select', 'tainacan'),
    'label_new_child' => __('New Child', 'tainacan'),
    'label_taxonomy_terms' => __('Taxonomy Terms', 'tainacan'),
    'label_no_parent_term' => __('No parent term', 'tainacan'),
    'label_term_without_name' => __('Term without name', 'tainacan'),
    'label_inherited' => __('Inherited', 'tainacan'),
    /* translators: 'Core' as in 'main' - the most important and default title */
    'label_core_title' => __('Core Title', 'tainacan'),
    /* translators: 'Core' as in 'main' - the most important and default description */
    'label_core_description' => __('Core Description', 'tainacan'),
    /* translators: 'Core' as in 'main' - the most important and default section */
    'label_default_section' => __('Default Section', 'tainacan'),
    /* translators: noun, not the verb. This comes after options to be sorted by */
    'label_sorting' => __('Sorting', 'tainacan'),
    /* translators: shorter version of the 'sorting' noun label */
    'label_sort' => __('Sort', 'tainacan'),
    'label_activity_date' => __('Activity date', 'tainacan'),
    'label_activity_title' => __('Activity', 'tainacan'),
    'label_header_image' => __('Header Image', 'tainacan'),
    'label_empty_header_image' => __('Empty Header Image', 'tainacan'),
    'label_enable_cover_page' => __('Enable Cover Page', 'tainacan'),
    'label_cover_page' => __('Cover Page', 'tainacan'),
    'label_enable_term_cover_page' => __('Enable Term Cover Page', 'tainacan'),
    'label_term_cover_page' => __('Term Cover Page', 'tainacan'),
    'label_allow_comments' => __('Allow comments', 'tainacan'),
    'label_comments' => __('Comments', 'tainacan'),
    'label_default_displayed_metadata' => __('Default Displayed Metadata', 'tainacan'),
    'label_display' => __('Display on listing', 'tainacan'),
    'label_display_default' => __('By default', 'tainacan'),
    'label_display_never' => __('Never', 'tainacan'),
    'label_not_display' => __('Optional', 'tainacan'),
    'label_html_formatting_inline' => __('Inline', 'tainacan'),
    'label_html_formatting_list' => __('List', 'tainacan'),
    'label_no_terms_selected' => __('No terms selected', 'tainacan'),
    'label_attach_to_item' => __('Attach to item', 'tainacan'),
    /* translators: Document is the main content of the Item. It can be a file, a url link or a text */
    'label_document' => __('Document', 'tainacan'),
    'label_document_empty' => __('Empty document', 'tainacan'),
    'label_document_content' => __('Document content', 'tainacan'),
    /* translators: Description shown in the document content modal, explaining that extracted text is used in search */
    'info_document_content_index_description' => __('Text extracted from the document to be used in search results.', 'tainacan'),
    'info_document_content_index_empty' => __('No text has been extracted from this document yet.', 'tainacan'),
    'info_document_content_index_empty_pdf' => __('If this is a PDF file, it may not have been processed yet, or the extraction failed.', 'tainacan'),
    'info_document_content_index_empty_non_pdf' => __('Tainacan does not support automatic text extraction for this document type, but you can type content here to include it in textual searches. This is useful, for example, to add an image description.', 'tainacan'),
    'info_document_content_index_extracted' => __('Document content extracted.', 'tainacan'),
    'label_extract_document_content' => __('Extract content', 'tainacan'),
    'label_file' => __('File', 'tainacan'),
    'label_text' => __('Text', 'tainacan'),
    'label_url' => __('URL', 'tainacan'),
    'label_select_file' => __('Select file', 'tainacan'),
    'label_selected_file' => __('Selected file', 'tainacan'),
    /* translators: Label for collapsible, accordeon-like elements */
    'label_expand_all' => __('Expand all', 'tainacan'),
    /* translators: Label for collapsible, accordeon-like elements */
    'label_collapse_all' => __('Collapse all', 'tainacan'),
    /* translators: Label for collapsible, accordeon-like elements */
    'label_expand' => __('Expand', 'tainacan'),
    /* translators: Label for collapsible, accordeon-like elements */
    'label_collapse' => __('Collapse', 'tainacan'),
    'label_view_term' => __('View Term', 'tainacan'),
    /* translators: 'Published' here refers to the sum of public and private items, not including draft or trashed ones. The are visible to those with permission */
    'label_all_items' => __('All items', 'tainacan'),
    'label_all_collections' => __('All collections', 'tainacan'),
    'label_authored_by_me' => __('Authored by me', 'tainacan'),
    'label_show_only_created_by_me' => __('Show only created by me', 'tainacan'),
    'label_collections_that_i_can_edit' => __('Collections that I can edit', 'tainacan'),
    'label_all_taxonomies' => __('All taxonomies', 'tainacan'),
    'label_bulk_actions' => __('Bulk actions', 'tainacan'),
    'label_delete_selected_collections' => __('Delete selected collections', 'tainacan'),
    'label_edit_selected_collections' => __('Edit selected collections', 'tainacan'),
    'label_delete_permanently' => __('Delete permanently', 'tainacan'),
    'label_send_to_trash' => __('Send to trash', 'tainacan'),
    'label_keep_on_trash' => __('Keep on trash', 'tainacan'),
    'label_delete_selected_taxonomies' => __('Delete selected taxonomies', 'tainacan'),
    'label_view_only_selected_items' => __('View only selected items', 'tainacan'),
    'label_bulk_edit_selected_items' => __('Bulk edit selected items', 'tainacan'),
    'label_sequence_edit_selected_items' => __('Edit selected items in sequence', 'tainacan'),
    'label_edit_selected_taxonomies' => __('Edit selected taxonomies', 'tainacan'),
    'label_select_all_collections_page' => __('Select all collections on page', 'tainacan'),
    'label_select_all_items_page' => __('Select all items on page', 'tainacan'),
    'label_select_all_taxonomies_page' => __('Select all taxonomies on page', 'tainacan'),
    'label_select_all_processes_page' => __('Select all processes on page', 'tainacan'),
    'label_select_all_terms' => __('Select all taxonomy terms', 'tainacan'),
    'label_all_terms_selected' => __('All terms selected', 'tainacan'),
    /* translators: this refers to attachments */
    'label_add_or_update' => __('Add or update', 'tainacan'),
    'label_blank_collection' => __('Blank collection', 'tainacan'),
    /* translators: the metadata scheme https://dublincore.org/ */
    'label_dublin_core' => __('Dublin Core', 'tainacan'),
    'label_created_by' => __('Created by', 'tainacan'),
    'label_apply_changes' => __('Apply changes', 'tainacan'),
    /* translators: view here is the noun, not the verb */
    'label_view_mode' => __('View mode', 'tainacan'),
    'label_default_view_mode' => __('Default view mode', 'tainacan'),
    'label_enabled_view_modes' => __('Enabled view modes', 'tainacan'),
    'label_view_modes_available' => __('View modes available', 'tainacan'),
    'label_warning' => __('Warning', 'tainacan'),
    'label_error' => __('Error', 'tainacan'),
    'label_thumbnails' => __('Thumbnails', 'tainacan'),
    /* translators: The 'thumbnails' view mode type, previously named 'Grid' */
    'label_grid' => __('Thumbnails', 'tainacan'),
    'label_table' => __('Table', 'tainacan'),
    'label_cards' => __('Cards', 'tainacan'),
    'label_mosaic' => __('Mosaic', 'tainacan'),
    /* translators: The 'records' view mode, in the sense of a catalog file */
    'label_records' => __('Records', 'tainacan'),
    'label_masonry' => __('Masonry', 'tainacan'),
    /* translators: The 'list' view mode, an horizontal, full width version of the 'records' view mode */
    'label_list' => __('List', 'tainacan'),
    /* translators: label for the view modes dropdown, for example: Visualization - table */
    'label_visualization' => __('Visualization', 'tainacan'),
    /* translators: This should be a short term for 'visualization' such as 'View on - table' referring to the view modes dropdown */
    'label_view_on' => __('View on', 'tainacan'),
    'label_available_importers' => __('Available Importers', 'tainacan'),
    'label_target_collection' => __('Target Collection', 'tainacan'),
    /* translators: The collection into which the contents of a file will be imported */
    'label_source_file' => __('Source file', 'tainacan'),
    /* translators: The file from which the contents will be imported to a collection */
    'label_url_source_link' => __('URL Source link', 'tainacan'),
    /* translators: The link to the file from which the contents will be imported to a collection */
    'label_metadata_mapping' => __('Metadata mapping', 'tainacan'),
    'label_select_metadatum' => __('Select metadatum', 'tainacan'),
    'label_create_metadatum' => __('Create metadatum', 'tainacan'),
    'label_create_repository_metadata' => __('Create repository metadata', 'tainacan'),
    'label_select_metadatum_type' => __('Select a metadatum type', 'tainacan'),
    'label_add_more_metadata' => __('Add more metadata', 'tainacan'),
    'label_add_filters' => __('Add filters', 'tainacan'),
    /* translators: Header of the column where the metadata columns from file are in the Mapping Metadata Importer screen */
    'label_from_source_collection' => __('From source file', 'tainacan'),
    /* translators: Header of the column where the existing collection metadata are in the Mapping Metadata Importer screen */
    'label_to_target_collection' => __('To target collection', 'tainacan'),
    'label_from_source_mapper' => __('This collection metadata', 'tainacan'),
    'label_to_target_mapper' => __('Will be mapped as this metadata', 'tainacan'),
    'label_add_value' => __('Add value', 'tainacan'),
    'label_remove_value' => __('Remove value', 'tainacan'),
    'label_create_new_page' => __('Create new page', 'tainacan'),
    'label_total_items' => __('Total items', 'tainacan'),
    'label_total_terms' => __('Total terms', 'tainacan'),
    'label_view_all' => __('View all', 'tainacan'),
    'label_view_more' => __('View more', 'tainacan'),
    'label_until' => __('until', 'tainacan'),
    'label_visibility' => __('Visibility', 'tainacan'),
    'label_discard' => __('Discard', 'tainacan'),
    'label_save_as_draft' => __('Save as draft', 'tainacan'),
    'label_update_draft' => __('Update draft', 'tainacan'),
    'label_send_to_review' => __('Send to review', 'tainacan'),
    'label_update_pending' => __('Update as pending', 'tainacan'),
    'label_return_to_pending' => __('Return to pending', 'tainacan'),
    /* translators: The verb 'to publish' not the 'publish' status */
    'label_verb_publish' => _x('Publish', 'verb', 'tainacan'),
    'label_verb_publish_privately' => _x('Publish privately', 'verb', 'tainacan'),
    /* translators: The status 'publish' not the verb 'to publish' */
    'label_publish' => _x('Publish', 'noun', 'tainacan'),
    'label_update' => __('Update', 'tainacan'),
    'label_mapper_metadata' => __('Metadata Mapper', 'tainacan'),
    'label_add_more_mapper_metadata' => __('Add more metadata mappers', 'tainacan'),
    /* translators: 'Exposer' here is not the same as 'Exporter'. These are links where you can see the items in different file formats such as CSV, JSON, etc, but not a download of a zip file. */
    'label_exposer_urls' => __('Exposer URLs', 'tainacan'),
    'label_exposer_mapper_values' => __('values only, no metadata scheme', 'tainacan'),
    /* translators: 'Exposer' here is not the same as 'Exporter'. These are links where you can see the items in different file formats such as CSV, JSON, etc, but not a download of a zip file. */
    'label_exposer' => __('exposer', 'tainacan'),
    'label_mapper' => __('mapper', 'tainacan'),
    'label_no_details_of_process' => __('There are no details about this process', 'tainacan'),
    'label_queued_on' => __('Queued on:', 'tainacan'),
    'label_last_processed_on' => __('Last processed on:', 'tainacan'),
    'label_progress' => __('Progress', 'tainacan'),
    'label_process_completed' => __('Process completed', 'tainacan'),
    'label_process_completed_with_errors' => __('Process completed with errors', 'tainacan'),
    'label_process_cancelled' => __('Process cancelled by user', 'tainacan'),
    'label_process_paused' => __('Process paused', 'tainacan'),
    'label_process_waiting' => __('Process waiting', 'tainacan'),
    'label_stop_process' => __('Stop process', 'tainacan'),
    'label_delete_process' => __('Delete process', 'tainacan'),
    'label_process_failed' => __('Process failed', 'tainacan'),
    'label_process_running' => __('Process running', 'tainacan'),
    'label_process_type' => __('Process type', 'tainacan'),
    'label_view_details' => __('View details', 'tainacan'),
    'label_logs' => __('Logs', 'tainacan'),
    'label_max_options_to_show' => __('Max options to show', 'tainacan'),
    'label_unnamed_process' => __('Unnamed process', 'tainacan'),
    'loading_processes' => __('Loading processes', 'tainacan'),
    'label_semantic_uri' => __('Semantic Uri', 'tainacan'),
    'label_view_collection_on_website' => __('View collection on website', 'tainacan'),
    'label_view_collections_on_website' => __('View collections on website', 'tainacan'),
    'label_view_items_on_website' => __('View items on website', 'tainacan'),
    'label_view_taxonomies_on_website' => __('View taxonomies on website', 'tainacan'),
    'label_view_more' => __('View more', 'tainacan'),
    'label_log_file' => __('Log file', 'tainacan'),
    'label_error_log_file' => __('Error Log file', 'tainacan'),
    'label_import_items' => __('Import items', 'tainacan'),
    'label_hide_filters' => __('Hide filters panel', 'tainacan'),
    'label_show_filters' => __('Show filters panel', 'tainacan'),
    'label_select_all_items' => __('Select all items', 'tainacan'),
    'label_select_all' => __('Select all', 'tainacan'),
    'label_select_item' => __('Select item', 'tainacan'),
    'label_untrash_selected_items' => __('Restore from trash', 'tainacan'),
    'label_value_not_provided' => __('No value provided.', 'tainacan'),
    'label_description_not_provided' => __('No description provided.', 'tainacan'),
    'label_save_goto_metadata' => __('Save and Go to Metadata', 'tainacan'),
    'label_save_goto_filter' => __('Save and Go to Filters', 'tainacan'),
    'label_view_all_collections' => __('View all Collections', 'tainacan'),
    'label_view_on_theme' => __('View on Theme', 'tainacan'),
    'label_view_items_on_theme' => __('View all Items on Theme', 'tainacan'),
    'label_view_collections_on_theme' => __('View all Collections on Theme', 'tainacan'),
    'label_create_collection' => __('Create Collection', 'tainacan'),
    'label_hide_metadata' => __('Hide metadata', 'tainacan'),
    'label_show_metadata' => __('Show metadata', 'tainacan'),
    'label_all_terms' => __('All terms', 'tainacan'),
    'label_selected_terms' => __('Selected terms', 'tainacan'),
    'label_selected_term' => __('Selected term', 'tainacan'),
    /* translators: %s is the number of items selected */
    'label_%s_selected_items' => __('%s selected items', 'tainacan'),
    'label_selected_item' => __('Selected item', 'tainacan'),
    'label_selected_items' => __('Selected items', 'tainacan'),
    'label_one_selected_item' => __('One selected item', 'tainacan'),
    'label_all_items_selected' => __('All items selected', 'tainacan'),
    /* translators: Here there is a number of items that are selected in this listing */
    'label_%s_on_this_page' => __('%s on this page', 'tainacan'),
    'label_all_metadatum_values' => __('All metadatum values', 'tainacan'),
    'label_selected_metadatum_values' => __('Selected metadatum values', 'tainacan'),
    /* translators: 'n.' here comes from 'number' */
    'label_editing_item_number' => __('Editing item n.', 'tainacan'),
    'label_sequence_editing_item' => __('Sequence editing: Item', 'tainacan'),
    /* translators: The amount of files remaining to be processed */
    'label_%s_files_remaining' => __('%s files remaining.', 'tainacan'),
    'label_one_file_remaining' => __('One file remaining.', 'tainacan'),
    'label_upload_file_prepare_items' => __('Uploading files and preparing items', 'tainacan'),
    'label_bulk_edit_items' => __('Bulk edit items', 'tainacan'),
    'label_sequence_edit_items' => __('Sequence edit items', 'tainacan'),
    'label_documents_upload' => __('Documents upload', 'tainacan'),
    'label_added_items' => __('Added items', 'tainacan'),
    'label_filters_from' => __('Filters from', 'tainacan'),
    'label_available_exporters' => __('Available Exporters', 'tainacan'),
    'label_source_collection' => __('Origin collection', 'tainacan'),
    'label_send_email' => __('Send me an email when done.', 'tainacan'),
    'label_urls' => __('URLs', 'tainacan'),
    'label_page' => __('Page', 'tainacan'),
    'label_item_page' => __('Item page', 'tainacan'),
    'label_activity_description' => __('Activity description', 'tainacan'),
    'label_activity_creation_date' => __('Activity creation date', 'tainacan'),
    'label_activity_author' => __('Activity author', 'tainacan'),
    'label_urls_for_items_list' => __('URLs for Items List', 'tainacan'),
    'label_urls_for_item_page' => __('URLs for Item Page', 'tainacan'),
    'label_item_page_on_website' => __('Item page on website', 'tainacan'),
    'label_items_list_on_website' => __('Items list on website', 'tainacan'),
    'label_taxonomy_page_on_website' => __('Taxonomy page on website', 'tainacan'),
    'label_term_page_on_website' => __('Term page on website', 'tainacan'),
    'label_copy_link_url' => __('Copy link URL', 'tainacan'),
    'label_open_externally' => __('Open externally', 'tainacan'),
    'label_no_log_info' => __('No log file', 'tainacan'),
    'label_process_log_files' => __('Log files', 'tainacan'),
    'label_process_summary' => __('Summary', 'tainacan'),
    'label_no_process_summary' => __('No process summary yet', 'tainacan'),
    'label_no_output_info' => __('No output info', 'tainacan'),
    'label_output' => __('Output', 'tainacan'),
    'label_no_mapping' => __('No mapping', 'tainacan'),
    /* translators: The sorting/order option 'desc'. A noun, not a verb */
    'label_descending' => __('Descending', 'tainacan'),
    /* translators: The sorting/order option 'asc'. A noun, not a verb */
    'label_ascending' => __('Ascending', 'tainacan'),
    /* translators: The slides/slideshow fullscreen view mode */
    'label_slides' => __('Slides', 'tainacan'),
    'label_items_list' => __('Items List', 'tainacan'),
    'label_items_list_results' => __('Items list results', 'tainacan'),
    'label_list_pagination' => __('List pagination', 'tainacan'),
    'label_sort_visualization' => __('Sorting and visualization control', 'tainacan'),
    'label_tainacan_api' => __('Tainacan API', 'tainacan'),
    'label_filter_type_preview' => __('Filter type preview', 'tainacan'),
    'label_metadatum_type_preview' => __('Metadatum type preview', 'tainacan'),
    'label_open_item_new_tab' => __('Open item in a new tab', 'tainacan'),
    'label_open_collection_new_tab' => __('Open collection in a new tab', 'tainacan'),
    'label_select_item' => __('Select item', 'tainacan'),
    'label_unselect_item' => __('Unselect item', 'tainacan'),
    'label_select_collection' => __('Select collection', 'tainacan'),
    'label_unselect_collection' => __('Unselect collection', 'tainacan'),
    'label_delete_item' => __('Delete item', 'tainacan'),
    'label_delete_collection' => __('Delete collection', 'tainacan'),
    'label_no_collections_using_taxonomy' => __('There is no collection using this taxonomy', 'tainacan'),
    'label_collections_using' => __('Collections using', 'tainacan'),
    /* translators: The amount of items selected */
    'label_select_all_%s_items' => __('Select all %s items', 'tainacan'),
    'label_next_page' => __('Next page', 'tainacan'),
    'label_previous_page' => __('Previous page', 'tainacan'),
    'label_page' => __('Page', 'tainacan'),
    'label_pagination' => __('Pagination', 'tainacan'),
    'label_current_page' => __('Current page', 'tainacan'),
    'label_shrink_menu' => __('Shrink menu', 'tainacan'),
    'label_expand_menu' => __('Expand menu', 'tainacan'),
    'label_document_uploaded' => __('Document uploaded', 'tainacan'),
    /* translators: Filter of the repository, not a repository of filter! */
    'label_repository_filter' => __('Filter inherited from the repository', 'tainacan'),
    /* translators: Metadatum of the repository, not a repository of metadatum! */
    'label_repository_metadatum' => __('Metadatum inherited from the repository', 'tainacan'),
    /* translators: Metadata of the repository, not a repository of metadata! */
    'label_repository_metadata' => __('Repository metadata', 'tainacan'),
    /* translators: Filters of the repository, not a repository of filters! */
    'label_collection_filter' => __('Collection filter', 'tainacan'),
    'label_collection_metadatum' => __('Collection metadatum', 'tainacan'),
    'label_collection_capabilities' => __('Collection capabilities', 'tainacan'),
    'label_recover_from_trash' => __('Recover from trash', 'tainacan'),
    'label_show_children_terms' => __('Show children terms', 'tainacan'),
    'label_begin_slide_transition' => __('Begin slide transition', 'tainacan'),
    'label_pause_slide_transition' => __('Pause slide transition', 'tainacan'),
    'label_next_group_slides' => __('Next group of slides', 'tainacan'),
    'label_previous_group_slides' => __('Previous group of slides', 'tainacan'),
    'label_plugin_home_page' => __('Plugin home page', 'tainacan'),
    'label_wordpress_admin_page' => __('WordPress Admin Page', 'tainacan'),
    /* translators: Number of collections */
    'label_view_all_%s_collections' => __('View all %s collections', 'tainacan'),
    'label_view_collections_list' => __('View collections list', 'tainacan'),
    'label_comparator' => __('Comparator', 'tainacan'),
    'label_comparators' => __('Comparators', 'tainacan'),
    'label_table_of_items' => __('Table of Items', 'tainacan'),
    'label_create_another_item' => __('Create another item', 'tainacan'),
    'label_recent_collections' => __('Recent Collections', 'tainacan'),
    /* translators: %s is the number of items copied */
    'label_%s_items_copy_success' => __('%s item copies were created with success!', 'tainacan'),
    'label_one_item_copy_success' => __('The item copy was created with success!', 'tainacan'),
    'label_item_copy_failure' => __('Something wrong happened... Item copy failed!', 'tainacan'),
    'label_preset_success' => __('The preset was applied with success!', 'tainacan'),
    'label_create_another_taxonomy' => __('Create another Taxonomy', 'tainacan'),
    'label_make_copies_of_item' => __('Make copies of item', 'tainacan'),
    'label_number_of_copies' => __('Number of copies', 'tainacan'),
    'label_return_to_list' => __('Return to list', 'tainacan'),
    'label_expose_only_displayed_metadata' => __('Expose only displayed metadata', 'tainacan'),
    'label_allowed' => __('Allowed', 'tainacan'),
    'label_not_allowed' => __('Not allowed', 'tainacan'),
    /* translators: Label for the button that opens the Exposers modal */
    'label_view_as' => __('View as...', 'tainacan'),
    'label_day' => __('Day', 'tainacan'),
    'label_month' => __('Month', 'tainacan'),
    'label_year' => __('Year', 'tainacan'),
    'label_related_to' => __('Related to', 'tainacan'),
    'label_user_roles' => __('User roles', 'tainacan'),
    'label_associated_roles' => __('Associated roles', 'tainacan'),
    'label_inherited_roles' => __('Inherited roles', 'tainacan'),
    'label_editing_capability' => __('Editing capability', 'tainacan'),
    'label_default_author_user' => __('Set the item author as default value', 'tainacan'),
    'label_create_new_item' => __('Create new item', 'tainacan'),
    'label_submit' => __('Submit', 'tainacan'),
    'label_know_more' => __('Know more', 'tainacan'),
    'label_request_details' => __('Request details', 'tainacan'),
    'label_root_terms' => __('Root terms', 'tainacan'),
    'label_see_on_fullscreen' => __('See on fullscreen slides', 'tainacan'),
    'label_slides_help' => __('Help with the slides view mode', 'tainacan'),
    /* translators: The 'SPACE' key on keyboard */
    'label_space_key' => __('SPACE', 'tainacan'),
    /* translators: The 'ESC' key on keyboard */
    'label_esc_key' => __('ESC', 'tainacan'),
    'label_view_selected_items_as' => __('View selected items as...', 'tainacan'),
    'label_actions_for_the_selection' => __('Actions for the selection', 'tainacan'),
    'label_upload_custom_thumbnail' => __('Upload custom thumbnail', 'tainacan'),
    'label_switch_document_type' => __('Switch document type', 'tainacan'),
    'label_sending_form' => __('Sending form...', 'tainacan'),
    'label_form_not_loaded' => __('This form could not be loaded', 'tainacan'),
    'label_terms_not_used' => __('Terms not used', 'tainacan'),
    'label_terms_used' => __('Terms used', 'tainacan'),
    'label_number_of_terms' => __('Number of terms', 'tainacan'),
    'label_number_of_items' => __('Number of items', 'tainacan'),
    'label_number_of_metadata' => __('Number of metadata', 'tainacan'),
    'label_usage_of_terms_per_taxonomy' => __('Usage of terms per taxonomy', 'tainacan'),
    'label_items_per_term' => __('Items per term', 'tainacan'),
    'label_items_per_term_from_taxonomy' => __('Items per term from taxonomy:', 'tainacan'),
    'label_items_per_term_from_taxonomy_metadatum' => __('Items per term from taxonomy metadatum:', 'tainacan'),
    'label_items_per_child_terms_of' => __('Items per child terms of:', 'tainacan'),
    'label_items_per_collection' => __('Items per collection', 'tainacan'),
    'label_loading_report' => __('Loading report...', 'tainacan'),
    'label_fill_distribution' => __('Filling distribution', 'tainacan'),
    'label_not_filled' => __('Not filled yet', 'tainacan'),
    'label_filled' => __('Already filled', 'tainacan'),
    /* translators: To be displayed with the number of Taxonomies not used in the collection */
    'label_not_used' => __('Not used', 'tainacan'),
    /* translators: To be displayed with the number of Taxonomies used in the collection */
    'label_select_a_taxonomy' => __('Select a taxonomy', 'tainacan'),
    'label_used' => __('Used', 'tainacan'),
    'label_select_a_taxonomy_metadatum' => __('Select a taxonomy metadatum', 'tainacan'),
    'label_items_with_this_metadatum_value' => __('Items with this metadatum value', 'tainacan'),
    'label_amount_of_items_per_metadatum_value' => __('Amount of items per metadatum value', 'tainacan'),
    'label_activities_during_year' => __('Activities during the year', 'tainacan'),
    'label_compact_list' => __('Compact list', 'tainacan'),
    'label_detailed_list' => __('Detailed list', 'tainacan'),
    'label_view_metadata_details' => __('View metadata details', 'tainacan'),
    'label_filter_by_metadata_type' => __('Filter by metadatum type', 'tainacan'),
    'label_filter_by_type' => __('Filter by type', 'tainacan'),
    'label_pie_chart' => __('Pie chart', 'tainacan'),
    'label_bar_chart' => __('Bar chart', 'tainacan'),
    'label_terms_per_page' => __('Terms per page', 'tainacan'),
    'label_anonymous_user' => __('Anonymous User', 'tainacan'),
    'label_select_a_year' => __('Select a year', 'tainacan'),
    'label_all_users' => __('All users', 'tainacan'),
    'label_activity_per_user' => __('Activities per user', 'tainacan'),
    'label_report_generated_on' => __('Report generated on', 'tainacan'),
    'label_get_latest_report' => __('Get latest report', 'tainacan'),
    'label_decrease' => __('Decrease', 'tainacan'),
    'label_increase' => __('Increase', 'tainacan'),
    /* translators: %1$s is an action label (e.g. Comparator, Increase, Decrease), %2$s is the filter name */
    'label_%s_for_%s' => __('%1$s for %2$s', 'tainacan'),
    'label_set_all_create_metadata' => __('Set every metadata to be created', 'tainacan'),
    'label_manage_collection' => __('Manage collection', 'tainacan'),
    'label_chart_controls' => __('Chart controls', 'tainacan'),
    'label_increase_zoom' => __('Increase zoom', 'tainacan'),
    'label_decrease_zoom' => __('Decrease zoom', 'tainacan'),
    'label_zoom_by_selection' => __('Zoom by selection', 'tainacan'),
    'label_pan_selection' => __('Pan selection', 'tainacan'),
    'label_reset_zoom' => __('Reset zoom', 'tainacan'),
    'label_chart_export_options' => __('Export options', 'tainacan'),
    'label_related_items' => __('Items related to this', 'tainacan'),
    /* translators: %s is the number of related items */
    'label_view_all_%s_related_items' => __('View all %s related items', 'tainacan'),
    'label_back_to_related_item' => __('Back to related item', 'tainacan'),
    /* translators: %s is the metadata type */
    'label_options_of_the_%s_metadata_type' => __('Options of the %s metadata type', 'tainacan'),
    'label_advanced_metadata_options' => __('Advanced metadata options', 'tainacan'),
    /* translators: %s is the number of values */
    'label_maximum_of_%s_values' => __('maximum of %s values', 'tainacan'),
    'label_document_option_forced_iframe' => __('Render content in iframe', 'tainacan'),
    'label_amount_of_metadata_of_type' => __('Amount of metadata of this type', 'tainacan'),
    'label_document_option_iframe_height' => __('Iframe height (px)', 'tainacan'),
    'label_document_option_iframe_width' => __('Iframe width (px)', 'tainacan'),
    'label_document_option_iframe_allowfullscreen' => __('Allow fullscreen on forced iframe', 'tainacan'),
    'label_document_option_is_image' => __('Is link to external image', 'tainacan'),
    'label_limit_max_values' => __('Limit the amount of multiple values', 'tainacan'),
    'label_items_selection' => __('Items selection', 'tainacan'),
    'label_default_orderby' => __('Initial default sorting', 'tainacan'),
    'label_default_per_page' => __('Default items per page', 'tainacan'),
    'label_focus_mode' => __('Focus mode', 'tainacan'),
    'label_start_focus_mode' => __('Start focus mode', 'tainacan'),
    'label_close_search' => __('Close search', 'tainacan'),
    'label_remove_all_criteria' => __('Remove all criteria', 'tainacan'),
    'label_string_to_search_for' => __('String to search for', 'tainacan'),
    'label_number_to_search_for' => __('Number to search for', 'tainacan'),
    'label_date_to_search_for' => __('Date to search for', 'tainacan'),
    'label_criterion_to_compare' => __('Criterion to compare', 'tainacan'),
    'label_metadata_and_sections' => __('Metadata and Sections', 'tainacan'),
    /* translators: %1$s is the number of metadata, %2$s is the number of sections */
    'label_metadata_%s_and_sections_%s' => __('Metadata (%1$s) and Sections (%2$s)', 'tainacan'),
    'label_view_activity_logs' => __('View activity logs', 'tainacan'),
    'label_view_changes' => __('View changes', 'tainacan'),
    /* translators: %s is the date */
    'label_changes_on_%s' => __('Changes on %s', 'tainacan'),
    'label_item_activities' => __('Item activities', 'tainacan'),
    /* translators: %s is the metadatum name */
    'label_item_activities_in_%s' => __('Item activities in %s', 'tainacan'),
    'label_add_new_section' => __('Add new section', 'tainacan'),
    'label_new_metadata_section' => __('New metadata section', 'tainacan'),
    'label_show_details' => __('Show details', 'tainacan'),
    'label_hide_details' => __('Hide details', 'tainacan'),
    'label_move_up' => __('Move up', 'tainacan'),
    'label_move_down' => __('Move down', 'tainacan'),
    'label_view_modes_public_list' => __('Items view modes in the public list', 'tainacan'),
    'label_default' => __('Default', 'tainacan'),
    'label_collapsed' => __('Collapsed', 'tainacan'),
    'label_hidden' => __('Hidden', 'tainacan'),
    'label_tainacan_mobile_panel' => __('Tainacan Mobile Panel', 'tainacan'),
    'label_close_panel' => __('Close panel', 'tainacan'),
    'label_shortcuts' => __('Shortcuts', 'tainacan'),
    'label_all_metadata' => __('All metadata', 'tainacan'),
    'label_document_and_thumbnail' => __('Document and thumbnail', 'tainacan'),
    'label_all_attachments' => __('All attachments', 'tainacan'),
    'label_only_required_metadata' => __('Only required metadata', 'tainacan'),
    'label_update_as_public' => __('Update as public', 'tainacan'),
    'label_update_as_private' => __('Update as private', 'tainacan'),
    'label_change_to_private' => __('Change to private', 'tainacan'),
    'label_change_to_draft' => __('Change to draft', 'tainacan'),
    'label_create_item' => __('Create item', 'tainacan'),
    'label_ready_to_create_item' => __('Ready to create this item?', 'tainacan'),
    'label_only_required' => __('Only required', 'tainacan'),
    'label_create_collection_from_mapper' => __('Create a new collection from a mapper', 'tainacan'),
    'label_create_collection_from_preset' => __('Create a preset collection', 'tainacan'),
    'label_preset_collections' => __('Preset collections', 'tainacan'),
    'label_from_a_mapper' => __('From a metadata mapper', 'tainacan'),
    'label_using_a_preset' => __('Using a preset', 'tainacan'),
    'label_use_search_separated_words' => __('Search each word separately', 'tainacan'),
    'label_map' => __('Map', 'tainacan'),
    'label_show_item_location_on_map' => __('Show item location on map', 'tainacan'),
    /* translators: This appears before a select where you choose possible geocoordinate metadata */
    'label_showing_locations_for' => __('Showing locations for:', 'tainacan'),
    'label_one_selected_location' => __('One location selected', 'tainacan'),
    /* translators: %s is the number of locations selected */
    'label_%s_selected_locations' => __('%s locations selected', 'tainacan'),
    'label_update_parent' => __('Change parent term', 'tainacan'),
    'label_select_child_terms_long' => __('Select all child terms', 'tainacan'),
    /* translators: This relates to taxonomy terms selections. It is a shorter version of "select all child terms" */
    'label_select_child_terms_short' => __('All children', 'tainacan'),
    'label_select_root_terms_long' => __('Select all root terms', 'tainacan'),
    /* translators: This relates to taxonomy terms selections. It is a shorter version of "select all root terms" */
    'label_select_root_terms_short' => __('All root terms', 'tainacan'),
    'label_all_root_terms_selected' => __('All root terms selected', 'tainacan'),
    /* translators: %s is the parent term name */
    'label_terms_child_of_%s_selected' => __('Terms child of %s selected', 'tainacan'),
    'label_remove_selected_term' => __('Remove only the selected term', 'tainacan'),
    'label_remove_term_and_descendants' => __('Remove term and its descendants', 'tainacan'),
    'label_remove_selected_terms' => __('Remove only selected terms', 'tainacan'),
    'label_remove_terms_and_descendants' => __('Remove terms and their descendants', 'tainacan'),
    /* translators: %s is the number of terms selected */
    'label_%s_selected_terms' => __('%s terms selected', 'tainacan'),
    'label_one_selected_term' => __('One term selected', 'tainacan'),
    'label_no_parent_root_term' => __('No parent (set as root term)', 'tainacan'),
    /* translators: This relates to terms that are in use by some item via a taxonomy. */
    'label_used_by_items' => __('In use by some item', 'tainacan'),
    'label_multiple_terms_insertion' => __('Multiple terms insertion', 'tainacan'),
    'label_multiple_terms' => __('Multiple terms', 'tainacan'),
    'label_multiple' => __('Multiple', 'tainacan'),
    'label_separator' => __('Separator', 'tainacan'),
    'label_loading_items' => __('Loading items...', 'tainacan'),
    'label_items_list_options' => __('Items list options', 'tainacan'),
    'label_item_edition_form_options' => __('Item edition form options', 'tainacan'),
    'label_item_submission_options' => __('Item submission options', 'tainacan'),
    'label_metadata_related_features' => __('Metadata related features', 'tainacan'),
    'label_preview' => __('Preview', 'tainacan'),
    'label_go_to_permalinks' => __('Go to permalinks', 'tainacan'),
    'label_publication_data' => __('Publication data', 'tainacan'),
    'label_authorship' => __('Authorship', 'tainacan'),
    'label_editing_publication_authorship' => __('Publication authorship editing', 'tainacan'),
    'label_range_of_dates' => __('Range of dates', 'tainacan'),
    'label_view_processes' => __('View processes', 'tainacan'),
    'label_collections_taxonomies' => __('Collection taxonomies', 'tainacan'),
    /* translators: %s is the number of selected items */
    'label_apply_to_%s_items' => __('Apply to %s items', 'tainacan'),
    // Instructions. More complex sentences to guide user and placeholders
    'instruction_delete_selected_collections' => __('Delete selected collections', 'tainacan'),
    'instruction_delete_selected_items' => __('Delete selected items', 'tainacan'),
    'instruction_delete_selected_taxonomies' => __('Delete selected taxonomies', 'tainacan'),
    'instruction_image_upload_box' => __('Drop an image here or click to upload.', 'tainacan'),
    'instruction_select_a_status' => __('Select a status:', 'tainacan'),
    'instruction_select_a_status2' => __('Select a status', 'tainacan'),
    'instruction_select_a_comments_status' => __('Select a comments status', 'tainacan'),
    'instruction_click_to_select_a_filter_type' => __('Click to select a filter type:', 'tainacan'),
    'instruction_select_a_parent_term' => __('Select a parent term:', 'tainacan'),
    'instruction_select_a_metadatum' => __('Select a metadatum', 'tainacan'),
    'instruction_cover_page' => __('Search a Page to choose.', 'tainacan'),
    'instruction_term_cover_page' => __('Search a Page to choose.', 'tainacan'),
    'instruction_type_search_users' => __('Search users...', 'tainacan'),
    'instruction_type_search_users_filter' => __('Search users to filter...', 'tainacan'),
    'instruction_type_search_metadata_filter' => __('Search metadata to filter...', 'tainacan'),
    'instruction_type_search_filter_filter' => __('Search filters to filter...', 'tainacan'),
    'instruction_type_search_roles_filter' => __('Search roles to filter...', 'tainacan'),
    'instruction_select_a_parent_collection' => __('Select a parent collection.', 'tainacan'),
    'instruction_select_collection_thumbnail' => __('Select a thumbnail image for collection', 'tainacan'),
    'instruction_select_item_thumbnail' => __('Select a thumbnail image for item', 'tainacan'),
    'instruction_select_collection_header_image' => __('Select a header image for collection', 'tainacan'),
    'instruction_select_term_header_image' => __('Select a header image for term', 'tainacan'),
    'instruction_select_files_to_attach_to_item' => __('Select files to attach to item', 'tainacan'),
    'instruction_select_document_file_for_item' => __('Select a document file for item', 'tainacan'),
    'instruction_insert_url' => __('Insert URL', 'tainacan'),
    'instruction_write_text' => __('Write Text', 'tainacan'),
    /* translators: The verb to search, used in search box placeholder */
    'instruction_search' => __('Search', 'tainacan'),
    /* translators: Search box placeholder when results update on Enter key */
    'instruction_search_and_press_enter' => __('Type and press Enter...', 'tainacan'),
    'instruction_select_a_target_collection' => __('Select a target collection.', 'tainacan'),
    'instruction_select_a_mapper' => __('Select a mapper', 'tainacan'),
    'instruction_select_an_importer_type' => __('Select an importer from the options below:', 'tainacan'),
    'instruction_drop_file_or_click_to_upload' => __('Drop your source file or click here to upload.', 'tainacan'),
    'instruction_select_metadatum_type' => __('Select a metadatum type', 'tainacan'),
    'instruction_configure_new_metadatum' => __('Configure new metadatum', 'tainacan'),
    'instruction_configure_the_metadatum' => __('Configure the metadatum', 'tainacan'),
    'instruction_configure_new_metadata_section' => __('Configure new metadata section', 'tainacan'),
    'instruction_configure_the_metadata_section' => __('Configure the metadata section', 'tainacan'),
    'instruction_insert_mapper_metadatum_info' => __('Insert the new mapper\'s metadatum info', 'tainacan'),
    'instruction_select_max_options_to_show' => __('Select maximum options to show', 'tainacan'),
    'instruction_select_collection_fetch_items' => __('Select a collection to fetch items', 'tainacan'),
    'instruction_select_a_action' => __('Select an action', 'tainacan'),
    'instruction_parent_term' => __('Type to search a Parent Term to choose.', 'tainacan'),
    'instruction_type_existing_item' => __('Type to add an existing item...', 'tainacan'),
    'instruction_type_existing_term' => __('Type to add an existing term...', 'tainacan'),
    'instruction_select_an_exporter_type' => __('Select an exporter from the options below:', 'tainacan'),
    'instruction_select_a_collection' => __('Select a collection', 'tainacan'),
    'instruction_hover_a_filter_type_to_preview' => __('Hover a filter type to preview', 'tainacan'),
    'instruction_never_show_message_again' => __('Never show me this message again', 'tainacan'),
    'instruction_click_or_drag_filter_create' => __('Click or drag and drop to create a new filter', 'tainacan'),
    'instruction_click_or_drag_metadatum_create' => __('Click or drag and drop to create a new metadatum', 'tainacan'),
    'instruction_drag_and_drop_filter_sort' => __('Drag and drop to change filter order', 'tainacan'),
    'instruction_drag_and_drop_metadatum_sort' => __('Drag and drop to change metadatum order', 'tainacan'),
    'instruction_drag_and_drop_metadata_sections_sort' => __('Drag and drop to change metadata sections order', 'tainacan'),
    'instruction_select_a_date' => __('Select a date', 'tainacan'),
    'instruction_select_a_month' => __('Select a month', 'tainacan'),
    'label_next_month' => __('Next month', 'tainacan'),
    'label_previous_month' => __('Previous month', 'tainacan'),
    'instruction_type_value_year' => __('Type year value', 'tainacan'),
    'instruction_select_the_amount_of_copies' => __('Select the amount of copies of the item that you want to create', 'tainacan'),
    'instruction_select_a_interval' => __('Select an interval', 'tainacan'),
    'instruction_select_title_mapping' => __('Before running import, consider selecting the title source metadata', 'tainacan'),
    'instruction_click_error_to_go_to_metadata' => __('Click on the error to go to the metadata:', 'tainacan'),
    'instruction_click_to_see_or_search' => __('Click to see options or type to search...', 'tainacan'),
    'instruction_select_one_or_more_collections' => __('Select one or more collections', 'tainacan'),
    'instruction_thumbnail_alt' => __('Type here a descriptive text for the image thumbnail...', 'tainacan'),
    /* translators: %s is the number of child terms */
    'instruction_click_to_see_%s_child_terms' => __('Click to see %s child terms', 'tainacan'),
    /* translators: %s is the number of child term */
    'instruction_click_to_see_%s_child_term' => __('Click to see %s child term', 'tainacan'),
    'instruction_click_to_load_filter' => __('Click to load the filter', 'tainacan'),
    'instruction_collection_description' => __('Enter the collection description here...', 'tainacan'),
    'instruction_rich_text_editor_toolbar_shortcut' => __('Keyboard: press Alt+F10 (Option+F10) to access the editor toolbar.', 'tainacan'),
    'instruction_rich_text_editor_toolbar_shortcut_screen_reader' => __('Formatted text editor keyboard instructions: press Alt+F10 (Option+F10) to access the toolbar. Use arrow keys to move between toolbar controls and Tab to move between toolbar groups.', 'tainacan'),
    'instruction_collection_name' => __('Enter the collection name here...', 'tainacan'),
    'instruction_click_to_easily_see' => __('Click to easily see', 'tainacan'),
    'instruction_create_item_select_status' => __('Select a status for the item visiblity on the site. Remember, whichever you select will still be restricted by the collection status as well.', 'tainacan'),
    'instruction_edit_item_status' => __('To alter the item status, select a different update strategy in the footer below.', 'tainacan'),
    /* translators: At the end of this sentence there will be a search query typed by the user wrapped in quotes. */
    'instruction_press_enter_to_search_for' => __('Press <kbd class="tainacan-kbd">ENTER</kbd> to search for', 'tainacan'),
    'instruction_type_geocoordinate' => __('Type a geo coordinate in the form of lat,lng', 'tainacan'),
    'instruction_click_to_add_a_point' => __('Drag to reposition or click to insert a marker', 'tainacan'),
    'instruction_select_geocoordinate_metadatum' => __('Select a geocoordinate metadatum', 'tainacan'),
    'instruction_multiple_terms_insertion' => __('Type or paste here a list of names using a separator to create multiple terms at once.', 'tainacan'),
    'instruction_select_second_date_to_compare' => __('Select the second date metadatum', 'tainacan'),
    'instruction_select_second_numeric_to_compare' => __('Select the second numeric metadatum', 'tainacan'),
    'instruction_create_item_before_change_author' => __('Please create the item first before changing its author.', 'tainacan'),
    'instruction_create_item_before_change_slug' => __('Please create the item first before changing its slug.', 'tainacan'),
    'instruction_create_item_before_change_status' => __('Please create the item first to define its status.', 'tainacan'),
    'instruction_filter_processes_date' => __('Select the date range for the processes', 'tainacan'),
    /* translators: %s is the link to the collection metadata mapping screen */
    'instruction_go_to_metadata_mapping_%s' => __('To use a mapping standard, you must first configure it in the <a href="%s" target="_blank">collection metadata mapping screen</a>.', 'tainacan'),
    'instruction_2_or_more' => __('2 or more', 'tainacan'),
    /* translators: %s is the filter name */
    'instruction_click_to_load_filter_%s' => __('Click to load the filter "%s"', 'tainacan'),
    // Info. Other feedback to user.
    'info_items_tab_all' => __('Every item, except by those sent to trash.', 'tainacan'),
    'info_items_tab_publish' => __('Only items that are visible to everyone.', 'tainacan'),
    'info_items_tab_private' => __('Items visible only to editors.', 'tainacan'),
    'info_items_tab_draft' => __('Draft items, not published.', 'tainacan'),
    'info_items_tab_pending' => __('Pending items, not published.', 'tainacan'),
    'info_items_tab_trash' => __('Items that were sent to trash.', 'tainacan'),
    'info_collections_tab_all' => __('Every published collection, including those visible only to editors.', 'tainacan'),
    'info_collections_tab_publish' => __('Only collections that are visible to everyone.', 'tainacan'),
    'info_collections_tab_private' => __('Collections visible only to editors.', 'tainacan'),
    'info_collections_tab_draft' => __('Draft collections, not published.', 'tainacan'),
    'info_collections_tab_pending' => __('Pending collections, not published.', 'tainacan'),
    'info_collections_tab_trash' => __('Collections that were sent to trash.', 'tainacan'),
    'info_taxonomies_tab_all' => __('Every taxonomy, except by those sent to trash.', 'tainacan'),
    'info_taxonomies_tab_publish' => __('Only taxonomies that are visible to everyone.', 'tainacan'),
    'info_taxonomies_tab_private' => __('Taxonomies visible only to editors.', 'tainacan'),
    'info_taxonomies_tab_draft' => __('Draft taxonomies, not published.', 'tainacan'),
    'info_taxonomies_tab_pending' => __('Pending taxonomies, not published.', 'tainacan'),
    'info_taxonomies_tab_trash' => __('Taxonomies that were sent to trash.', 'tainacan'),
    'info_error_invalid_date' => __('Invalid date', 'tainacan'),
    'info_search_results' => __('Advanced Search Results', 'tainacan'),
    'info_search_criteria' => __('Advanced Search Criteria', 'tainacan'),
    'info_name_is_required' => __('Name is required.', 'tainacan'),
    'info_no_collection_created' => __('No collection was created in this repository.', 'tainacan'),
    'info_no_items_publish' => __('No public items found.', 'tainacan'),
    'info_no_items_private' => __('No private items found.', 'tainacan'),
    'info_no_items_draft' => __('No draft items found.', 'tainacan'),
    'info_no_items_trash' => __('No items found on trash.', 'tainacan'),
    'info_no_items_pending' => __('No pending items found.', 'tainacan'),
    'info_no_items_found_with_status' => __('No items found with this status.', 'tainacan'),
    'info_no_collections_publish' => __('No public collections found.', 'tainacan'),
    'info_no_collections_private' => __('No private collections found.', 'tainacan'),
    'info_no_collections_draft' => __('No draft collections found.', 'tainacan'),
    'info_no_collections_pending' => __('No pending collections found.', 'tainacan'),
    'info_no_collections_trash' => __('No collections found on trash.', 'tainacan'),
    'info_no_collections_found_with_status' => __('No collections found with this status.', 'tainacan'),
    'info_no_taxonomies_publish' => __('No public taxonomies found.', 'tainacan'),
    'info_no_taxonomies_private' => __('No private taxonomies found.', 'tainacan'),
    'info_no_taxonomies_draft' => __('No draft taxonomies found.', 'tainacan'),
    'info_no_taxonomies_pending' => __('No pending taxonomies found.', 'tainacan'),
    'info_no_taxonomies_trash' => __('No taxonomies found on trash.', 'tainacan'),
    'info_no_taxonomies_found_with_status' => __('No taxonomies found with this status.', 'tainacan'),
    'info_item_publish' => __('This item is published as public and will be visible to any visitor on the website, as long as its collection is also public.', 'tainacan'),
    'info_item_private' => __('This item is published as private and will be visible only for editors with the required capabilities.', 'tainacan'),
    'info_item_pending' => __('This item is pending review and will be published only for editors with the required capabilities.', 'tainacan'),
    'info_item_draft' => __('This item is a draft and will be visible only for editors with the required capabilities. Also, in this state, no validation for required metadata is performed.', 'tainacan'),
    'info_item_trash' => __('This item is on trash and will not be visible outside of the admin panel.', 'tainacan'),
    'info_no_taxonomy_created' => __('No taxonomy was created in this repository.', 'tainacan'),
    'info_no_terms_created_on_taxonomy' => __('No term was created for this taxonomy.', 'tainacan'),
    'info_no_terms_found' => __('No term was found here', 'tainacan'),
    'info_no_more_terms_found' => __('No more terms found', 'tainacan'),
    'info_no_item_created' => __('No item was created so far.', 'tainacan'),
    'info_no_item_found_by_you' => __('No items authored by you were found.', 'tainacan'),
    'info_no_page_found' => __('No page was found with this name.', 'tainacan'),
    'info_no_user_found' => __('No user was found with this name.', 'tainacan'),
    'info_no_item_found_filter' => __('No item was found here with these filters.', 'tainacan'),
    'info_no_item_found' => __('No item was found.', 'tainacan'),
    'info_no_item_authored_by_you_found' => __('No item authored by you was found.', 'tainacan'),
    'info_item_not_saved' => __('Warning: Item not saved.', 'tainacan'),
    'info_no_associated_role' => __('No associated role.', 'tainacan'),
    'info_error_deleting_collection' => __('Error on deleting collection.', 'tainacan'),
    'info_error_deleting_taxonomy' => __('Error on deleting taxonomy', 'tainacan'),
    'info_error_first_value_greater' => __('First value should be lower than second value', 'tainacan'),
    'info_error_value_must_be_number' => __('Value should be a number', 'tainacan'),
    'info_error_upload' => __('Error while uploading files.', 'tainacan'),
    'info_collection_deleted' => __('Collection deleted.', 'tainacan'),
    'info_item_deleted' => __('Item deleted.', 'tainacan'),
    'info_taxonomy_deleted' => __('Taxonomy deleted', 'tainacan'),
    'info_warning_attachment_delete' => __('Do you really want to delete this attachment?', 'tainacan'),
    /* translators: %s is the collection name */
    'info_warning_collection_delete_%s' => __('Do you really want to permanently delete the collection "%s"?', 'tainacan'),
    /* translators: %s is the collection name */
    'info_warning_collection_trash_%s' => __('Do you really want to trash the collection "%s"?', 'tainacan'),
    /* translators: %s is the filter name */
    'info_warning_filter_delete_%s' => __('Do you really want to delete the filter "%s"?', 'tainacan'),
    'info_warning_item_delete' => __('Do you really want to permanently delete this item? The attachments will also be deleted.', 'tainacan'),
    /* translators: %s is the item name */
    'info_warning_item_delete_%s' => __('Do you really want to permanently delete the item "%s"? The attachments will also be deleted.', 'tainacan'),
    'info_warning_remove_item_from_trash' => __('Do you really want to remove this item from trash?', 'tainacan'),
    'info_warning_item_trash' => __('Do you really want to trash this item?', 'tainacan'),
    /* translators: %s is the item name */
    'info_warning_item_trash_%s' => __('Do you really want to trash the item "%s"?', 'tainacan'),
    /* translators: %s is the metadata name */
    'info_warning_metadatum_delete_%s' => __('Do you really want to permanently delete the metadatum "%s"?', 'tainacan'),
    /* translators: %s is the metadata section name */
    'info_warning_metadata_section_delete_%s' => __('Do you really want to permanently delete the metadata section "%s"?', 'tainacan'),
    /* translators: %s is the taxonomy name */
    'info_warning_taxonomy_delete_%s' => __('Do you really want to delete the taxonomy "%s"?', 'tainacan'),
    /* translators: %s is the number of collections selected */
    'info_warning_selected_collections_delete' => __('Do you really want to permanently delete the selected collections?', 'tainacan'),
    'info_warning_selected_collections_trash' => __('Do you really want to trash the selected collections?', 'tainacan'),
    'info_warning_selected_items_delete' => __('Do you really want to permanently delete the selected items?', 'tainacan'),
    'info_warning_selected_items_trash' => __('Do you really want to trash the selected items?', 'tainacan'),
    'info_warning_selected_taxonomies_delete' => __('Do you really want to delete the selected taxonomies?', 'tainacan'),
    'info_warning_collection_related' => __('The metadata Collection related is required', 'tainacan'),
    'info_warning_no_metadata_found' => __('No metadata found in this collection', 'tainacan'),
    'info_no_capabilities_found' => __('No capabilities found.', 'tainacan'),
    'info_no_role_associated_capability' => __('No role associated to this capability', 'tainacan'),
    'info_associated_roles' => __('These are the roles that have this capability set. You may add or remove the capability to customize the role.', 'tainacan'),
    'info_inherited_roles' => __('These are the roles that have greater capabilities, which inherit this one. You cannot edit this as it will not have precedence over the greater capability.', 'tainacan'),
    /* translators: %1$s is the first item number, %2$s is the last item number, %3$s is the total count. The period is included for proper internationalization. */
    'info_showing_items_range' => __('Showing items %1$s to %2$s of %3$s.', 'tainacan'),
    /* translators: %1$s is the first attachment number, %2$s is the last attachment number, %3$s is the total count. The period is included for proper internationalization. */
    'info_showing_attachments_range' => __('Showing attachments %1$s to %2$s of %3$s.', 'tainacan'),
    /* translators: %1$s is the entity name (e.g., "attachments"), %2$s is the first item number, %3$s is the last item number, %4$s is the total count. The period is included for proper internationalization. */
    'info_showing_%s_range' => __('Showing %1$s %2$s to %3$s of %4$s.', 'tainacan'),
    /* translators: %1$s is the first collection number, %2$s is the last collection number, %3$s is the total count. The period is included for proper internationalization. */
    'info_showing_collections_range' => __('Showing collections %1$s to %2$s of %3$s.', 'tainacan'),
    /* translators: %1$s is the first taxonomy number, %2$s is the last taxonomy number, %3$s is the total count. The period is included for proper internationalization. */
    'info_showing_taxonomies_range' => __('Showing taxonomies %1$s to %2$s of %3$s.', 'tainacan'),
    /* translators: %1$s is the first activity number, %2$s is the last activity number, %3$s is the total count. The period is included for proper internationalization. */
    'info_showing_activities_range' => __('Showing activities %1$s to %2$s of %3$s.', 'tainacan'),
    /* translators: %1$s is the first process number, %2$s is the last process number, %3$s is the total count. The period is included for proper internationalization. */
    'info_showing_processes_range' => __('Showing processes %1$s to %2$s of %3$s.', 'tainacan'),
    /* translators: %1$s is the first capability number, %2$s is the last capability number, %3$s is the total count. The period is included for proper internationalization. */
    'info_showing_capabilities_range' => __('Showing capabilities %1$s to %2$s of %3$s.', 'tainacan'),
    /* translators: %1$s is the page number, %2$s is the first item number, %3$s is the last item number, %4$s is the total count. Used in exposer modal labels. */
    'info_page_items_range' => __('Page %1$s (items %2$s to %3$s of %4$s)', 'tainacan'),
    'info_warning_remove_from_trash_first' => __('Remove this item from trash first', 'tainacan'),
    'info_warning_remove_from_collection_trash_first' => __('Remove the collection from trash first', 'tainacan'),
    /* translators: This is displayed before sentences like "Showing items 2 to 8 of 12 */
    'info_of' => __(' of ', 'tainacan'),
    'info_created_by' => __('Created by: ', 'tainacan'),
    'info_by' => __('By: ', 'tainacan'),
    'info_date' => __('Date: ', 'tainacan'),
    'info_modification_date' => __('Last modification date: ', 'tainacan'),
    'info_not_saved' => __('Not saved ', 'tainacan'),
    'info_warning_item_not_saved' => __('Are you sure? The item is not saved, changes will be lost.', 'tainacan'),
    'info_warning_metadata_not_saved' => __('Are you sure? There are metadata not saved, changes will be lost.', 'tainacan'),
    'info_warning_filters_not_saved' => __('Are you sure? There are filters not saved, changes will be lost.', 'tainacan'),
    'info_no_description_provided' => __('No description provided.', 'tainacan'),
    'info_warning_taxonomy_not_saved' => __('Are you sure? The taxonomy is not saved, changes will be lost.', 'tainacan'),
    'info_warning_terms_not_saved' => __('Are you sure? There are terms not saved, changes will be lost.', 'tainacan'),
    'info_no_activities' => __('No activities found.', 'tainacan'),
    'info_no_activities_found_with_filter' => __('No activities found with the current filters.', 'tainacan'),
    'info_logs_before' => __('Before', 'tainacan'),
    'info_logs_after' => __('After', 'tainacan'),
    'info_there_is_no_metadatum' => __('There is no metadata here yet.', 'tainacan'),
    'info_there_is_no_metadata_section' => __('There is no metadata section here yet.', 'tainacan'),
    'info_there_is_no_filter' => __('There is no filter here yet.', 'tainacan'),
    'info_collection_filter_on_repository_level' => __('If there are filters set in the collections, you can also set them to be displayed at repository level.', 'tainacan'),
    'info_changes' => __('Changes', 'tainacan'),
    'info_possible_external_sources' => __('Possible external sources: CSV, Instagram, YouTube, etc.', 'tainacan'),
    'info_help_term_name' => __('The term name', 'tainacan'),
    'info_help_term_description' => __('The description of the Term.', 'tainacan'),
    'info_help_parent_term' => __('The parent term', 'tainacan'),
    'info_no_attachments_on_item_yet' => __('The are no attachments on this item so far.', 'tainacan'),
    /* translators: This is displayed to indicate that there are no attachments yet. The attachments label can be tweked by user. */
    'info_no_%s_on_item_yet' => __('The are no %s on this item so far.', 'tainacan'),
    'info_repository_metadata_inheritance' => __('Repository Metadata will be inherited by all collections.', 'tainacan'),
    'info_repository_filters_inheritance' => __('Repository Filters will be inherited by all collections.', 'tainacan'),
    'info_create_filters' => __('Click or Drag and Drop Metadata here for creating a new Filter.', 'tainacan'),
    'info_create_metadata' => __('Click or Drag and Drop Metadata Types here for creating a new Metadata.', 'tainacan'),
    'info_create_section' => __('Click or Drag and Drop to create a new section for organizing your metadata list.', 'tainacan'),
    'info_create_child_metadata' => __('Drag and Drop Metadata Types here for creating a child Metadata.', 'tainacan'),
    'info_choose_your_metadata' => __('Choose your metadata.', 'tainacan'),
    'info_target_collection_helper' => __('The collection where imported item will be added. Only those that you have permission are listed.', 'tainacan'),
    'info_source_file_upload' => __('The file containing the data to be imported.', 'tainacan'),
    'info_no_metadata_source_file' => __('No metadata was found from the source file.', 'tainacan'),
    'info_no_special_fields_available' => __('No special field was found.', 'tainacan'),
    'info_special_fields_mapped_default' => __('Mapped to default field on collection.', 'tainacan'),
    'info_metadata_mapping_helper' => __('Map each file metadata with the corresponding one in selected collection.', 'tainacan'),
    'info_upload_a_source_to_see_metadata' => __('Upload a source file to load metadata.', 'tainacan'),
    'info_select_collection_to_list_metadata' => __('Select a target collection to list metadata.', 'tainacan'),
    'info_url_source_link_helper' => __('Link to file containing the data to be imported.', 'tainacan'),
    'info_updated_at' => __('Updated at', 'tainacan'),
    'info_editing_metadata_values' => __('Editing metadata values...', 'tainacan'),
    'info_updating_metadata_values' => __('Updating metadata values...', 'tainacan'),
    'info_type_to_add_users' => __('Add users to filter...', 'tainacan'),
    'info_type_to_add_items' => __('Add items to filter...', 'tainacan'),
    'info_type_to_search_items' => __('Search items...', 'tainacan'),
    'info_type_to_add_terms' => __('Add terms to filter...', 'tainacan'),
    'info_type_to_search_metadata' => __('Search metadata...', 'tainacan'),
    'info_type_to_add_metadata' => __('Add metadata to filter...', 'tainacan'),
    'info_visibility_helper' => __('How the item will be available to visualization.', 'tainacan'),
    'info_errors_in_form' => __('There are errors in the form', 'tainacan'),
    'info_no_document_to_item' => __('No document was uploaded to this item.', 'tainacan'),
    'info_unfinished_processes' => __('unfinished processes', 'tainacan'),
    'info_no_process' => __('There are no processes executing.', 'tainacan'),
    'info_unknown_date' => __('Unknown date.', 'tainacan'),
    'info_not_processed_yet' => __('Not processed yet.', 'tainacan'),
    'info_there_are_no_metadata_to_search' => __('There are no metadata to search', 'tainacan'),
    'info_there_are_no_metadata_in_repository_level' => __('There are no metadata in repository level', 'tainacan'),
    'info_import_collection' => __('Import from external sources.', 'tainacan'),
    'info_import_items' => __('Import items from external sources.', 'tainacan'),
    'info_bulk_add_items' => __('Bulk add documents from your computer as items.', 'tainacan'),
    'info_editing_items_in_bulk' => __('Bulk edit items', 'tainacan'),
    'info_by_inner' => __('by', 'tainacan'),
    'info_bulk_edit_process_added' => __('Bulk edit added to process queue.', 'tainacan'),
    /* translators: %s is the unrecognized status, for example `empty` */
    'info_unmanaged_item_status_one_%s' => __('1 item in this collection is in a status Tainacan does not recognize (%s).', 'tainacan'),
    /* translators: 1: number of items, 2: unrecognized statuses, for example `empty` */
    'info_unmanaged_item_status_%1$s_%2$s' => __('%1$s items in this collection are in a status Tainacan does not recognize (%2$s).', 'tainacan'),
    'label_move_unmanaged_items_to_draft' => __('Move to draft', 'tainacan'),
    'info_confirm_move_unmanaged_items_to_draft' => __('These items will be moved to draft so you can review them.', 'tainacan'),
    'info_no_parent_term_found' => __('No valid parent term was found with this name.', 'tainacan'),
    'info_warning_changing_parent_term' => __('Warning! Changing parent term will reload the terms list, thus unchecking any selection.', 'tainacan'),
    'info_warning_selected_items_remove_from_trash' => __('Do you really want to remove from trash the selected items?', 'tainacan'),
    'info_no_options_available_filtering' => __('No options for this filtering.', 'tainacan'),
    /* translators: %s is the number of filter options loaded */
    'info_%s_filter_options_loaded' => __('%s more filter options loaded.', 'tainacan'),
    'info_no_options_found' => __('No options found.', 'tainacan'),
    'info_all_files_uploaded' => __('All files uploaded.', 'tainacan'),
    /* translators: %s is the number of items being edited */
    'info_there_are_%s_items_being_edited' => __('There are %s items being edited.', 'tainacan'),
    'info_there_is_one_item_being_edited' => __('There is one item being edited.', 'tainacan'),
    'info_no_preview_found' => __('No preview was found.', 'tainacan'),
    'info_leaving_bulk_edit' => __('You are leaving the bulk edit now.', 'tainacan'),
    'info_current_view_mode_metadata_not_allowed' => __('Current view mode does not allow displayed metadata selection.', 'tainacan'),
    'info_cant_select_metadata_without_items' => __('Can not select displayed metadata without items on list.', 'tainacan'),
    'info_process_status_finished' => __('Finished', 'tainacan'),
    'info_process_status_finished_errors' => __('Finished with errors', 'tainacan'),
    'info_process_status_errored' => __('Failed', 'tainacan'),
    'info_process_status_cancelled' => __('Cancelled', 'tainacan'),
    'info_process_status_paused' => __('Paused', 'tainacan'),
    'info_process_status_running' => __('Running', 'tainacan'),
    'info_warning_process_delete' => __('Are you sure? This process will be deleted.', 'tainacan'),
    'info_warning_process_cancelled' => __('Are you sure? This process will be cancelled.', 'tainacan'),
    'info_empty' => __('empty', 'tainacan'),
    'info_url_copied' => __('URL link copied', 'tainacan'),
    'info_copy_to_clipboard_failed' => __('Copy to clipboard failed.', 'tainacan'),
    'info_other_options' => __('Other options: ', 'tainacan'),
    'info_other_item_listing_options' => __('Other items listing options: ', 'tainacan'),
    'info_send_email' => __('The exporter may take a while. Check this option to receive an e-mail when the process is done. You can also check the process status visiting the', 'tainacan'),
    'info_tainacan_api' => __('Tainacan API on JSON format.', 'tainacan'),
    'info_items_hidden_due_sorting' => __('When ordering by metadata value, items that have no value for the chosen metadata will not be listed. This list may have fewer elements than the total existing for current search criteria.', 'tainacan'),
    /* translators: %s is the metadata name */
    'info_sorting_by_metadata_value_%s' => __('Showing only items that have value for metadata %s.', 'tainacan'),
    /* translators: %s is the metadata name */
    'info_sorting_by_metadata_value_%s_empty_list' => __('No item found, but only items with values for metadata %s are shown. Try sorting by other metadata.', 'tainacan'),
    'info_await_while_item_copy' => __('Please wait while copy is being created...', 'tainacan'),
    'info_await_while_item_copies' => __('Please wait while copies are being created. This may take a while...', 'tainacan'),
    'info_expose_only_displayed_metadata' => __('By checking this option, only metadata that are displayed on the current list will be exposed', 'tainacan'),
    'info_initial_value' => __('Initial value', 'tainacan'),
    'info_final_value' => __('Final value', 'tainacan'),
    'info_show_interval_on_tag' => __('Show applied interval on tags', 'tainacan'),
    'info_title_mapping' => __('The title is the most relevant metadata, that shall identify your item on lists for different view modes. Select the title source metadata first, or skip to run importer as it is.', 'tainacan'),
    'info_can_not_edit_collection' => __('You are not allowed to edit this collection.', 'tainacan'),
    'info_can_not_edit_taxonomy' => __('You are not allowed to edit this taxonomy.', 'tainacan'),
    'info_can_not_edit_filters' => __('You are not allowed to edit filters.', 'tainacan'),
    'info_can_not_edit_metadata' => __('You are not allowed to edit metadata.', 'tainacan'),
    'info_can_not_edit_capabilities' => __('You are not allowed to edit capabilities.', 'tainacan'),
    'info_can_not_read_activities' => __('You are not allowed to read activities.', 'tainacan'),
    'info_can_not_edit_item' => __('You are not allowed to edit this item.', 'tainacan'),
    'info_can_not_bulk_edit_items_collection' => __('You are not allowed to bulk edit items from this collection.', 'tainacan'),
    'info_not_allowed_change_order_metadata' => __('Cannot change metadata order here.', 'tainacan'),
    'info_not_allowed_change_order_metadata_sections' => __('Cannot change metadata sections order here.', 'tainacan'),
    'info_not_allowed_change_order_filters' => __('Cannot change filters order here.', 'tainacan'),
    'info_no_value_compound_metadata' => __('No value has been added to this compound metadata.', 'tainacan'),
    /* translators: Refers to the hierarchy of compound metadata. Like in 'Metadata X (child of Metadata Y) */
    'info_child_of' => __('child of', 'tainacan'),
    /* translators: Refers to the hierarchy of taxonomy terms. Like in 'Macro (child of Photography) */
    'info_children_of_%s' => __('Children of %s', 'tainacan'),
    'info_slides_help_introduction' => __('Use the following commands to navigate through the items', 'tainacan'),
    'info_slides_previous_item' => __('to go to the previous item', 'tainacan'),
    'info_slides_next_item' => __('to go to the next item', 'tainacan'),
    'info_slides_hide_controls' => __('to hide the controls and focus on the document', 'tainacan'),
    'info_slides_start_transition' => __('to start or pause automatic transition every 3s', 'tainacan'),
    'info_slides_exit' => __('to leave the fullscreen slides view mode', 'tainacan'),
    /* translators: %1$s is the metadata icon, %2$s is the eye icon */
    'info_slides_help_end' => __('At any moment, you can also check the item metadata list by clicking on the metadata icon (%1$s) or go directly to the item page, where you will have all its details, by clicking on the eye icon (%2$s).', 'tainacan'),
    'info_thumbnail_custom' => __('Upload the desired image for the thumbnail', 'tainacan'),
    'info_thumbnail_default_from_document' => __('A thumbnail will be automatically generated from the submitted document file', 'tainacan'),
    'info_submission_processing' => __('Please wait while the submission is being processed', 'tainacan'),
    'info_submission_uploading' => __('Please wait while files are uploaded', 'tainacan'),
    'info_thumbnail_alt' => __('The alternative text of the thumbnail is visible only by screen readers and should be useful for users with visual impairments.', 'tainacan'),
    'info_edit_attachments' => __('Order, title or alternative text of the attachments, are edited via the WordPress media modal.', 'tainacan'),
    /* translators: %s is the link to the plugin\'s settings page */
    'info_recaptcha_link_%s' => __('Remember to configure your website reCAPTCHA keys on <a href="%s" target="_blank">the plugin\'s settings page, at the item submission section.</a>.', 'tainacan'),
    'info_form_not_loaded' => __('There are probably not enough permissions to display it here.', 'tainacan'),
    'info_validating_slug' => __('Validating slug...', 'tainacan'),
    'info_no_taxonomy_metadata_created' => __('No taxonomy metadata created yet', 'tainacan'),
    'info_child_terms_chart' => __('Click on the term bar on the chart aside to see its child terms (if any) in this panel', 'tainacan'),
    'info_nothing_like_this_so_far' => __('Nothing like this so far.', 'tainacan'),
    'info_metadata_autocomplete_suggestions' => __('Some values already used on this metadatum:', 'tainacan'),
    'info_related_items' => __('These are items that are related to this item via their own relationship type metadata. You can edit such relation on their pages.', 'tainacan'),
    'info_document_option_forced_iframe' => __('Attempt to use an iframe to embed url content on the item page. You may use this option if the autoembed does not work.', 'tainacan'),
    'info_document_option_iframe_allowfullscreen' => __('If forcing the use of an iframe, allows it to request fullscreen to the browser.', 'tainacan'),
    'info_document_option_is_image' => __('If you are linking directly to an external image, use this option so it can be properly embedded.', 'tainacan'),
    /* translators: %s is the number of filters applied */
    'info_%s_applied_filters' => __('<strong>%s</strong> filters applied', 'tainacan'),
    /* translators: %s is the number of items found */
    'info_items_%s_found' => __('<strong>%s</strong> items found', 'tainacan'),
    'info_one_applied_filter' => __('<strong>One</strong> filter applied', 'tainacan'),
    'info_item_one_found' => __('<strong>One</strong> item found', 'tainacan'),
    'info_iframe_dimensions' => __('The dimension values will be passed to the iframe, but it\'s rendering may change according to the theme display settings. It is still important to keep an approximate aspect ratio to the inner content.', 'tainacan'),
    'info_metadata_mapper_helper' => __('Select the corresponding metadata so they can be exposed according to the mapper', 'tainacan'),
    'info_default_orderby' => __('These settings only affect the initial state of the items sorting. After changed, the value used will be the latest selected by the user.', 'tainacan'),
    'info_default_per_page' => __('Initial number of items shown per page in the public listing. Cannot be greater than the maximum items per page.', 'tainacan'),
    'info_collection_thumbnail_and_header' => __('The thumbnail is a squared image that will represent the collection in listings. The header image is a complementary, decorative image that may or not be displayed by your theme in the items list. Keep in mind that it might be cropped.', 'tainacan'),
    'info_preset_collections' => __('Use mappers or standards as pre configuration', 'tainacan'),
    'info_create_collection_from_mapper' => __('Have the metadata preset by an installed mapper, such as Dublin core, then set the rest manually.', 'tainacan'),
    'info_create_collection_from_preset' => __('Have metadata, taxonomies, terms and related collections preset according to a standard.', 'tainacan'),
    'info_use_search_separated_words' => __('You may wrap words in quotes to search for an exact phrase.', 'tainacan'),
    /* translators: At the end of this sentence there will be a link for the advanced search */
    'info_for_more_metadata_search_options_use' => __('For more options of metadata search, use the', 'tainacan'),
    /* translators: %s is the search query */
    'info_you_searched_for_%s' => __('You searched for %s', 'tainacan'),
    'info_try_enabling_search_by_word' => __('Try searching each word separately.', 'tainacan'),
    'info_try_disabling_search_by_word' => __('Try searching for the exact phrase.', 'tainacan'),
    'info_try_empting_the_textual_search' => __('Try empting the textual search.', 'tainacan'),
    'info_try_selecting_all_collections_in_filter' => __('Try selecting All Collections in the filter above.', 'tainacan'),
    'info_details_about_search_by_word' => __('Words may appear in different metadata or in a different order. You can still wrap words in quotes to group them.', 'tainacan'),
    'info_item_submission_draft_status' => __('Warning: draft items may be submitted even without filling all required metadata.', 'tainacan'),
    'info_empty_geocoordinate_metadata_list' => __('No geocoordinate metadata was found. Try enabling it in the "displayed metadata" dropdown.', 'tainacan'),
    'info_non_located_item' => __('This item does not have any location based on this metadata.', 'tainacan'),
    'info_metadata_section_hidden_conditional' => __('Section disabled due to a conditional metadatum value.', 'tainacan'),
    'info_create_select_metadatum_for_conditional_section' => __('For configuring conditional sections, first create one select type metadatum to use its values as rules for displaying this section. The metadatum should be inside another metadatum section.', 'tainacan'),
    'info_taxonomy_terms_list' => __('The list of terms that are managed by this taxonomy. They will be used as values for the taxonomy metadata.', 'tainacan'),
    /* translators: %s is the parent term name */
    'info_no_child_term_of_%s_found' => __('No child term of %s was found.', 'tainacan'),
    'info_warning_term_with_child' => __('This term has child terms. Per default, if you remove a parent term, its child terms will be moved one level up in the hierarchy.', 'tainacan'),
    'info_warning_selected_term_delete' => __('Do you really want to permanently delete the selected term?', 'tainacan'),
    'info_warning_some_terms_with_child' => __('When removing multiple terms at once, it is possible that some of the terms contain child terms. Per default, if you remove a parent term, its child terms will be moved one level up in the hierarchy.', 'tainacan'),
    /* translators: %s is the number of terms created */
    'info_%s_terms_created' => __('%s terms created with success.', 'tainacan'),
    /* translators: %s is the value */
    'info_terms_creation_failed_due_to_value_%s' => __('Terms creation failed due to value: %s.', 'tainacan'),
    /* translators: %s are the values */
    'info_terms_creation_failed_due_to_values_%s' => __('Terms creation failed due to values: %s.', 'tainacan'),
    'info_autodraft_updated' => __('Autodraft updated. Please create the item to keep your changes.', 'tainacan'),
    'info_intersection_explainer' => __('Will show items if the selected value is:', 'tainacan'),
    'info_intersection_rules' => __('The value must match both rules to appear in the filter.', 'tainacan'),
    'info_editing_publication_authorship' => __('Warning! By changing the item author, you may loose access to editing it. Certain types of users can only edit items that are authored by theirselves.', 'tainacan'),
    /* translators: The first string is the current author name and the second is the future author name */
    'info_change_author_from_%s_to_%s' => __('Are you sure you want to change the authorship of this item from <em>%1$s</em> to <em>%2$s</em>?', 'tainacan'),
    'info_authorship' => __('The user who is credited as creator of this item and who generally have capabilities to edit it, besides administrators.', 'tainacan'),
    'info_comment_status' => __('Allow or disallow users to write comments in the item public page.', 'tainacan'),
    'info_publication_data' => __('This section gathers information related to the item publication on the website.', 'tainacan'),
    'info_publication_data_editing' => __('You may tweak some of the options available here in the collection settings.', 'tainacan'),
    /* translators: The first string is the sorting direction (order) and will be an noun such as 'ascending'. The second one will be the metadata name (orderby). */
    'info_sorting_%s_by_%s' => __('Sorting <em>%1$s</em> by <em>%2$s</em>.', 'tainacan'),
    /* translators: %s is the link to the collections list page */
    'info_manage_collections' => __('Manage which are available in the <a href="%s" target="_blank">collections list</a> page.', 'tainacan'),
    /* translators: %s is the link to the taxonomies list page */
    'info_manage_taxonomies' => __('Manage which are available in the <a href="%s" target="_blank">taxonomies list</a> page.', 'tainacan'),
    /* translators: %s is the date */
    'info_error_date_smaller_than_min_%s' => __('Date should be after %s.', 'tainacan'),
    /* translators: %s is the date */
    'info_error_date_greater_than_max_%s' => __('Date should be before %s.', 'tainacan'),
    /* translators: %s is the number of selected items */
    'info_%s_selected_items_for_bulk_edition' => __('<strong>%s items selected</strong> for bulk edition.', 'tainacan'),
    'info_define_bulk_edit_criteria' => __('Define the criteria below:', 'tainacan'),
    'info_error_empty_value' => __('If you want to leave this field empty, please remove the value.', 'tainacan'),
    'info_thumbnail_alt_ai_generating' => __('Generating alternative text…', 'tainacan'),
    'info_thumbnail_alt_ai_success' => __('Alternative text was generated.', 'tainacan'),
    'info_thumbnail_alt_ai_decorative' => __('The image was identified as decorative. Alternative text was cleared.', 'tainacan'),
    /* translators: %s: maximum document content size in kilobytes */
    'info_document_content_index_truncated_%s' => __('The document content exceeded the maximum size (%s characters) and was truncated.', 'tainacan'),
    'info_collection_key_disabled_by_multiple' => __('Cannot be enabled when multiple values are allowed.', 'tainacan'),
    'info_multiple_disabled_by_collection_key' => __('Cannot be enabled when unique value across items is enabled.', 'tainacan'),
    'info_collection_key_and_multiple_error' => __('Metadata cannot have unique value and allow multiple values at the same time', 'tainacan'),
    /* Activity actions */
    'action_update-metadata-value' => __('Item Metadata Value Updates', 'tainacan'),
    'action_update' => __('General Updates', 'tainacan'),
    'action_create' => __('General Creations', 'tainacan'),
    'action_update-metadata-order' => __('Metadata Order Updates', 'tainacan'),
    'action_trash' => __('Trashing', 'tainacan'),
    'action_new-attachment' => __('Addition of Attachments', 'tainacan'),
    'action_update-filters-order' => __('Filter Order Updates', 'tainacan'),
    'action_update-document' => __('Document Updates', 'tainacan'),
    'action_delete' => __('General Deletions', 'tainacan'),
    'action_delete-attachment' => __('Deletion of Attachments', 'tainacan'),
    'action_update-thumbnail' => __('Thumbnail Updates', 'tainacan'),
    'action_others' => __('Other Actions', 'tainacan'),
    // Datepicker months
    'datepicker_month_january' => __('January', 'tainacan'),
    'datepicker_month_february' => __('February', 'tainacan'),
    'datepicker_month_march' => __('March', 'tainacan'),
    'datepicker_month_april' => __('April', 'tainacan'),
    'datepicker_month_may' => __('May', 'tainacan'),
    'datepicker_month_june' => __('June', 'tainacan'),
    'datepicker_month_july' => __('July', 'tainacan'),
    'datepicker_month_august' => __('August', 'tainacan'),
    'datepicker_month_september' => __('September', 'tainacan'),
    'datepicker_month_october' => __('October', 'tainacan'),
    'datepicker_month_november' => __('November', 'tainacan'),
    'datepicker_month_december' => __('December', 'tainacan'),
    // Datepicker week days
    /* translators: This refers to the short label that will appear on datepickers for Sunday */
    'datepicker_short_sunday' => __('Su', 'tainacan'),
    /* translators: This refers to the short label that will appear on datepickers for Monday */
    'datepicker_short_monday' => __('M', 'tainacan'),
    /* translators: This refers to the short label that will appear on datepickers for Tuesday */
    'datepicker_short_tuesday' => __('Tu', 'tainacan'),
    /* translators: This refers to the short label that will appear on datepickers for Wednesday */
    'datepicker_short_wednesday' => __('W', 'tainacan'),
    /* translators: This refers to the short label that will appear on datepickers for Thursday */
    'datepicker_short_thursday' => __('Th', 'tainacan'),
    /* translators: This refers to the short label that will appear on datepickers for Friday */
    'datepicker_short_friday' => __('F', 'tainacan'),
    /* translators: This refers to the short label that will appear on datepickers for Saturday */
    'datepicker_short_saturday' => __('Sa', 'tainacan'),
    /* Errors related to document content index extraction and saving */
    'error_document_content_index_extraction_failed' => __('Could not extract usable text from this PDF. It may use fonts or encoding that are not supported for automatic extraction.', 'tainacan'),
    'error_document_content_index_save_failed' => __('Failed to save document content.', 'tainacan'),
    /* Errors displayed on the interface bottom notifications */
    'error_connectivity_label' => __('Connectivity issue', 'tainacan'),
    'error_connectivity' => __('It is possible that you are disconnected or the server is not working properly.', 'tainacan'),
    'error_permalinks_label' => __('Permalinks issue', 'tainacan'),
    'error_400' => __('The server refused this request.', 'tainacan'),
    'error_401' => __('You must authenticate to access this information. Try logging in again on the WordPress Admin panel.', 'tainacan'),
    'error_403' => __('It seems that you are not allowed to access this content.', 'tainacan'),
    'error_404' => __('This information was not found.', 'tainacan'),
    'error_408' => __('This request exceeded the server expected timeout.', 'tainacan'),
    'error_413' => __('This request size exceeded the server size limit.', 'tainacan'),
    'error_500' => __('An internal server error occurred. Try contacting the administrator.', 'tainacan'),
    'error_502' => __('A communication between servers went wrong. Try contacting the administrator.', 'tainacan'),
    'error_503' => __('Some service is not available now. Try again later and if it persists, contact the administrator.', 'tainacan'),
    'error_504' => __('The server communication exceeded the expected timeout. Try contacting the administrator.', 'tainacan'),
    'error_511' => __('A network login is required to reach the server.', 'tainacan'),
    'error_other' => __('Something went wrong here. You may want to try again or contact the Administrator.', 'tainacan'),
    'error_connectivity_detail' => __('The WordPress Heartbeat API sends requests periodically to the server to update some information. The latest request failed for some reason. It can be the case of a lost connection or bad communication between the browser and the server.', 'tainacan'),
    'error_connectivity_request_detail' => __('The request did not reach the server, so the last change may not have been saved. Try again once the connection is back.', 'tainacan'),
    /* translators: %s is the link to the permalink settings page */
    'error_permalinks_detail' => __('Tainacan requires your Permalink settings to be configured. Please visit <a href="%s" target="_blank">Permalink settings</a> and define it to an option such as "postname".', 'tainacan'),
    'error_400_detail' => __('The server refused this request because the information sent was not accepted. The address of the request is shown below.', 'tainacan'),
    'error_401_detail' => __('You must authenticate to get access to this information. Even if you have access to the Tainacan admin panel, it may be the case that your session cookies were lost. Try reloading the page or logging again on the WordPress Admin panel.', 'tainacan'),
    'error_403_detail' => __('It seems that you are not allowed to access this content. Your user might have a role with insufficient capabilities. If that is not the case, check if you are correctly logged in on the WordPress Admin panel.', 'tainacan'),
    'error_404_detail' => __('This was not found. It may have been deleted, or the request asked for something that is not there.', 'tainacan'),
    'error_408_detail' => __('This request exceeded the server expected timeout. This can be caused by a slow connection or connectivity issues. If it is not something noticeable in other pages, try contacting the administrator.', 'tainacan'),
    'error_413_detail' => __('This request exceeded the server size limit. This can be caused by lack of configurations in the server side. Try contacting the administrator.', 'tainacan'),
    'error_500_detail' => __('An internal server error occurred. This error can occur for a variety of reasons, and a more detailed description can be found on the server logs. Try contacting the administrator and provide information of the moment when the error occurred.', 'tainacan'),
    'error_502_detail' => __('This error response means that the server, while working as a gateway to get a response needed to handle the request, got an invalid response. Try contacting the administrator.', 'tainacan'),
    'error_503_detail' => __('The server might be unavailable due to multiple access, some instability or connection issues. Try again later and if it persists, contact the administrator.', 'tainacan'),
    'error_504_detail' => __('This error response is given when the server is acting as a gateway and cannot get a response in time. Try contacting the administrator.', 'tainacan'),
    'error_511_detail' => __('A network login is required before the server can be reached. This usually comes from a proxy or a captive portal, rather than from the WordPress session. Connect to the network and try again.', 'tainacan'),
    'error_other_detail' => __('Something went wrong here. Please try again or contact the administrator.', 'tainacan'),
    'error_thumbnail_alt_ai_failed' => __('Could not generate alternative text. You can try again or enter it manually.', 'tainacan'),
    'error_thumbnail_alt_ai_empty_response' => __('The generator did not return alternative text. Please try again or enter it manually.', 'tainacan'),
    'error_thumbnail_alt_ai_unavailable' => __('Alt text generation is not available on this site.', 'tainacan'),
    'error_thumbnail_alt_ai_failed_detail' => __('Could not generate alternative text. You can try again or enter it manually.', 'tainacan'),
    'help_tabs' => ['default' => ['title' => __('Tainacan Help', 'tainacan'), 'content' => '<p>' . __('This screen has no specific guidance yet. The documentation link lists the available guides.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/'], 'collections' => ['title' => __('Collections', 'tainacan'), 'content' => '<p>' . __('A collection is a group of items that share one set of metadata. Each item belongs to a single collection. From this list you create a collection and open it to configure its items, metadata and filters.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/collections'], 'collection-settings' => ['title' => __('Collection settings', 'tainacan'), 'content' => '<p>' . __('Here you set this collection\'s name, description, slug and status, its thumbnail and header image, and an optional cover page. The same screen sets how the item list is shown, how the item form behaves, and whether visitors can submit items. A published collection is visible to everyone; a private one is visible only to you and to people with permission.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/collections'], 'taxonomies' => ['title' => __('Taxonomies', 'tainacan'), 'content' => '<p>' . __('A taxonomy is a vocabulary shared by several collections, such as countries or genres. It is made of terms, which can be nested. A collection uses it through a taxonomy metadata field, so the same term can describe items in different collections.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/taxonomies'], 'metadata' => ['title' => __('Metadata', 'tainacan'), 'content' => '<p>' . __('Metadata are the fields used to describe items, like the fields of a catalog card. Fields created for the whole repository are inherited by every collection; the others belong only to this collection. The type of a field, such as text, date or taxonomy, cannot be changed after you create it.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/metadata'], 'filters' => ['title' => __('Filters', 'tainacan'), 'content' => '<p>' . __('A filter lets people narrow the item list by the values of one metadata field. Any metadata field can become a filter, and the filter control depends on that field\'s type. Removing a filter removes the browsing option only; the field and its values remain.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/filters'], 'items' => ['title' => __('Items', 'tainacan'), 'content' => '<p>' . __('An item is one record: a document (file, URL or text), the metadata that describes it, and any attachments. Here you browse, create and edit items. An item cannot be moved to another collection.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/items'], 'my-items' => ['title' => __('My items', 'tainacan'), 'content' => '<p>' . __('These are the items you created, in this collection or across the repository.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/items'], 'activities' => ['title' => __('Activities', 'tainacan'), 'content' => '<p>' . __('Activities are the log of creations, edits and deletions, for the repository, for one collection, or for one item. Open an entry to compare the values before and after the change.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/activities'], 'capabilities' => ['title' => __('Capabilities', 'tainacan'), 'content' => '<p>' . __('Capabilities decide what each WordPress role can do in the whole repository, or in this collection only. A change made for one collection does not apply to the others. Editing which capabilities a role has, for every collection, is done on the User roles page.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/capabilities'], 'reports' => ['title' => __('Reports', 'tainacan'), 'content' => '<p>' . __('Reports chart how the repository or one collection is filled in: totals by status, how complete the metadata is, how terms are used, and who has been editing. The figures are kept for about a week; reload a chart to recalculate it. Each chart can be exported as an image or a CSV file.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/reports'], 'importers' => ['title' => __('Importers', 'tainacan'), 'content' => '<p>' . __('Importers bring items or taxonomy terms in from an external file, such as a CSV. You map the file columns to metadata, then run the import as a background process and follow it under Processes. The mapping step can also create metadata that does not exist yet.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/importers'], 'exporters' => ['title' => __('Exporters', 'tainacan'), 'content' => '<p>' . __('Exporters build a file from a collection or from the whole repository. Choose an exporter, set its options, and follow the file creation under Processes.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/exporters'], 'processes' => ['title' => __('Processes', 'tainacan'), 'content' => '<p>' . __('Imports, exports and bulk edits run here in the background. Each process stays in the list so you can follow its progress and open its log when it finishes.', 'tainacan') . '</p>', 'link' => 'https://tainacan.github.io/tainacan-wiki/#/activities']],
]` |  |

ソース：[tainacan-i18n.php](https://github.com/tainacan/tainacan/blob/master/src/views/tainacan-i18n.php), [5行](https://github.com/tainacan/tainacan/blob/master/src/views/tainacan-i18n.php#L5-L1416)

---------------------------------
<br>

## `tainacan-dashboard-cards` <!-- {docsify-ignore} -->

*ダッシュボードのカードの追加・削除に、このフィルターを使います。*

id、title、description、content（コールバック）、icon（svgまたはimgのHTMLタグ）、color（gray、blue、turquoiseのいずれか）、position（normal、side、column3、column4）を持つカードオブジェクトの配列を、必ず返してください。

配列からカードを取り除くと、ユーザーはそのカードを追加できなくなります。
WordPressオプションの'tainacan_dashboard_disabled_cards'からIDだけを取り除けば、ユーザーは再び追加できます。


引数 | 型 | 説明
-------- | ---- | -----------
`$tainacan_dashboard_cards` |  |

ソース：[class-tainacan-dashboard.php](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/class-tainacan-dashboard.php), [264行](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/class-tainacan-dashboard.php#L264-L275)

---------------------------------
<br>

## `tainacan_dashboard_news_feed` <!-- {docsify-ignore} -->

*TainacanのWebサイトのRSSフィードを表示する、ニュースカードのコードを作成します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_default_news_feed_options()` |  |

ソース：[class-tainacan-dashboard.php](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/class-tainacan-dashboard.php), [598行](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/class-tainacan-dashboard.php#L598-L606)

---------------------------------
<br>

## `tainacan-dashboard-logo-use-white` <!-- {docsify-ignore} -->

*ダッシュボードのロゴを、白い単色版に変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`false` |  |

ソース：[page.php](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php), [11行](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php#L11-L18)

---------------------------------
<br>

## `tainacan-dashboard-logo` <!-- {docsify-ignore} -->

*ダッシュボードのロゴを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`plugin_dir_url(dirname(__FILE__, 2)) . '/assets/images/' . ($tainacan_dashboard_logo_use_white ? 'tainacan_logo_dashboard_white.svg' : 'tainacan_logo_dashboard.svg')` |  |

ソース：[page.php](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php), [20行](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php#L20-L30)

---------------------------------
<br>

## `tainacan-dashboard-welcome-message` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$tainacan_dashboard_welcome_message` |  |

ソース：[page.php](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php), [41行](https://github.com/tainacan/tainacan/blob/master/src/views/dashboard/page.php#L41-L41)

---------------------------------
<br>

## `tainacan-admin-extra-request-options` <!-- {docsify-ignore} -->

*get_admin_js_localization_paramsは、PHPとJavaScriptをつなぐ、JavaScriptのグローバルオブジェクトtainacan_pluginを作成します。すべてのページで必要なわけではありませんが、呼び出して独自のデータを追加できます。*


引数 | 型 | 説明
-------- | ---- | -----------
`$admin_request_options` |  |

ソース：[class-tainacan-pages.php](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php), [282行](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php#L282-L430)

---------------------------------
<br>

## `tainacan-navigation-logo-use-white` <!-- {docsify-ignore} -->

*ナビゲーションのロゴを、白い単色版に変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`false` |  |

ソース：[class-tainacan-pages.php](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php), [587行](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php#L587-L594)

---------------------------------
<br>

## `tainacan-navigation-logo` <!-- {docsify-ignore} -->

*ナビゲーションのロゴを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`plugin_dir_url(__DIR__) . '/assets/images/' . ($navigation_logo_use_white ? 'tainacan_logo_header_white.svg' : 'tainacan_logo_header.svg')` |  |

ソース：[class-tainacan-pages.php](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php), [596行](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php#L596-L606)

---------------------------------
<br>

## `tainacan-navigation-logo-icon` <!-- {docsify-ignore} -->

*ナビゲーションのロゴアイコンを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`plugin_dir_url(__DIR__) . '/assets/images/' . ($navigation_logo_use_white ? 'tainacan_logo_symbol.svg' : 'tainacan_logo_icon.svg')` |  |

ソース：[class-tainacan-pages.php](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php), [608行](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php#L608-L618)

---------------------------------
<br>

## `tainacan_admin_breadcrumbs` <!-- {docsify-ignore} -->

*外部のプラグインが、Tainacanの管理画面にパンくずリストを追加できます。*


引数 | 型 | 説明
-------- | ---- | -----------
`$breadcrumbs` |  |

ソース：[class-tainacan-pages.php](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php), [737行](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php#L737-L740)

---------------------------------
<br>

## `tainacan-admin-ui-options` <!-- {docsify-ignore} -->

*admin_init_ui_optionsは、現在のユーザーのロールに基づき、管理画面のUIオプションを設定するフィルターです。*


引数 | 型 | 説明
-------- | ---- | -----------
`array_merge(self::$admin_ui_options, $sanitized_get)` |  |

ソース：[class-tainacan-pages.php](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php), [819行](https://github.com/tainacan/tainacan/blob/master/src/views/class-tainacan-pages.php#L819-L870)

---------------------------------
<br>

## `tainacan-admin-hooks-positions` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['begin-left', 'begin-right', 'end-left', 'end-right']` |  |

ソース：[class-tainacan-admin-hooks.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-admin-hooks.php), [21行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-admin-hooks.php#L21-L21)

---------------------------------
<br>

## `tainacan-admin-hooks-contexts` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['collection', 'metadatum', 'item', 'taxonomy', 'term', 'filter', 'role', 'metadataSection']` |  |

ソース：[class-tainacan-admin-hooks.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-admin-hooks.php), [25行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/classes/hooks/class-tainacan-admin-hooks.php#L25-L25)

---------------------------------
<br>

## `editable_slug` <!-- {docsify-ignore} -->

*このフィルターの説明は、wp-admin/edit-tag-form.phpにあります。*


引数 | 型 | 説明
-------- | ---- | -----------
`$uri` |  |
`$post` |  |

ソース：[class-tainacan-admin.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/class-tainacan-admin.php), [421行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/class-tainacan-admin.php#L421-L422)

---------------------------------
<br>

## `editable_slug` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$post->post_name` |  |
`$post` |  |

ソース：[class-tainacan-admin.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/class-tainacan-admin.php), [429行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/class-tainacan-admin.php#L429-L429)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-numeric.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/numeric/class-tainacan-numeric.php), [94行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/numeric/class-tainacan-numeric.php#L94-L94)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-taxonomycheckbox.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/taxonomy/class-tainacan-taxonomycheckbox.php), [87行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/taxonomy/class-tainacan-taxonomycheckbox.php#L87-L87)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-numerics-intersection.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/numerics-intersection/class-tainacan-numerics-intersection.php), [87行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/numerics-intersection/class-tainacan-numerics-intersection.php#L87-L87)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-date.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/date/class-tainacan-date.php), [82行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/date/class-tainacan-date.php#L82-L82)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-checkbox.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/checkbox/class-tainacan-checkbox.php), [87行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/checkbox/class-tainacan-checkbox.php#L87-L87)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-dates-intersection.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/dates-intersection/class-tainacan-dates-intersection.php), [76行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/filter-types/dates-intersection/class-tainacan-dates-intersection.php#L76-L76)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-selectbox.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/selectbox/class-tainacan-selectbox.php), [120行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/selectbox/class-tainacan-selectbox.php#L120-L120)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-user.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php), [142行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php#L142-L142)

---------------------------------
<br>

## `tainacan-item-get-author-name` <!-- {docsify-ignore} -->

*値をHTML文字列として取得します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$name` |  |
`$this` |  |

ソース：[class-tainacan-user.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php), [152行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php#L152-L166)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-user` <!-- {docsify-ignore} -->

*ユーザー型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-user.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php), [186行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php#L186-L194)

---------------------------------
<br>

## `tainacan-item-get-author-name` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$name` |  |
`$this` |  |

ソース：[class-tainacan-user.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php), [213行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php#L213-L213)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string` <!-- {docsify-ignore} -->

*表示名を、プレーンテキストの複数値区切り文字で連結します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-user.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php), [197行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/user/class-tainacan-user.php#L197-L223)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-textarea` <!-- {docsify-ignore} -->

*テキストエリア型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`force_balance_tags($return)` |  |
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-textarea.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/textarea/class-tainacan-textarea.php), [107行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/textarea/class-tainacan-textarea.php#L107-L115)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-text` <!-- {docsify-ignore} -->

*テキスト型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`force_balance_tags($return)` |  |
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-text.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/text/class-tainacan-text.php), [96行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/text/class-tainacan-text.php#L96-L104)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-core-description.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/core-description/class-tainacan-core-description.php), [89行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/core-description/class-tainacan-core-description.php#L89-L89)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-description` <!-- {docsify-ignore} -->

*基本説明型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-core-description.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/core-description/class-tainacan-core-description.php), [143行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/core-description/class-tainacan-core-description.php#L143-L151)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-core-title.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/core-title/class-tainacan-core-title.php), [74行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/core-title/class-tainacan-core-title.php#L74-L74)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-taxonomy.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php), [233行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php#L233-L233)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-taxonomy` <!-- {docsify-ignore} -->

*タクソノミー型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-taxonomy.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php), [421行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php#L421-L429)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string` <!-- {docsify-ignore} -->

*表示対象なら階層のパスを含むターム名を、プレーンテキストの複数値区切り文字で連結します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-taxonomy.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php), [432行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php#L432-L452)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`' > '` |  |

ソース：[class-tainacan-taxonomy.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php), [466行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php#L466-L496)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->

*クラス TainacanMetadatumType*


引数 | 型 | 説明
-------- | ---- | -----------
`'<span class="hierarchy-separator"> > </span>'` |  |

ソース：[class-tainacan-taxonomy.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php), [11行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/taxonomy/class-tainacan-taxonomy.php#L11-L645)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-date` <!-- {docsify-ignore} -->

*日付型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-date.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/date/class-tainacan-date.php), [121行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/date/class-tainacan-date.php#L121-L129)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string` <!-- {docsify-ignore} -->

*整形済みの日付を、プレーンテキストの複数値区切り文字で連結します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-date.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/date/class-tainacan-date.php), [132行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/date/class-tainacan-date.php#L132-L156)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string--type-geocoordinate` <!-- {docsify-ignore} -->

*地理座標型メタデータの値の文字列表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値の文字列表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-geocoordinate.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/geocoordinate/class-tainacan-geocoordinate.php), [133行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/geocoordinate/class-tainacan-geocoordinate.php#L133-L141)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-geocoordinate` <!-- {docsify-ignore} -->

*地理座標型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-geocoordinate.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/geocoordinate/class-tainacan-geocoordinate.php), [238行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/geocoordinate/class-tainacan-geocoordinate.php#L238-L246)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-geocoordinate.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/geocoordinate/class-tainacan-geocoordinate.php), [258行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/geocoordinate/class-tainacan-geocoordinate.php#L258-L258)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-url` <!-- {docsify-ignore} -->

*URL型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-url.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/url/class-tainacan-url.php), [119行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/url/class-tainacan-url.php#L119-L127)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string--type-url` <!-- {docsify-ignore} -->

*URL型メタデータの値の文字列表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`wp_strip_all_tags($return)` |  |
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-url.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/url/class-tainacan-url.php), [230行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/url/class-tainacan-url.php#L230-L238)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-control.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php), [100行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php#L100-L100)

---------------------------------
<br>

## `tainacan-control-metadatum-search-sql` <!-- {docsify-ignore} -->

*制御メタデータのファセット値をラベルで検索するための、SQL断片を変更します。*

独自のcontrol_metadatumの種類を登録するプラグインで役立ちます。
コールバックは、完全に準備・エスケープ済みのSQL断片を返す必要があります。


引数 | 型 | 説明
-------- | ---- | -----------
`$search_q` | `string` | 「AND ...」で始まるSQL断片です。
`$search` | `string` | 検索する文字列です。
`$control_metadatum` | `string` | control_metadatumオプションです。
`$this` |  |

ソース：[class-tainacan-control.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php), [240行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php#L240-L251)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-control` <!-- {docsify-ignore} -->

*制御型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-control.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php), [306行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php#L306-L314)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string--type-control` <!-- {docsify-ignore} -->

*制御型メタデータの値の文字列表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値の文字列表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-control.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php), [354行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/control/class-tainacan-control.php#L354-L362)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private']` |  |

ソース：[class-tainacan-relationship.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php), [165行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php#L165-L165)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-relationship` <!-- {docsify-ignore} -->

*関係型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-relationship.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php), [282行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php#L282-L290)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string` <!-- {docsify-ignore} -->

*関連アイテムのラベルを、プレーンテキストの複数値区切り文字で連結します。*

ラベルには、検索対象メタデータのプレーンテキスト、またはアイテムのタイトルを使います。


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` |

ソース：[class-tainacan-relationship.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php), [293行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php#L293-L335)

---------------------------------
<br>

## `tainacan-item-metadata-relationship-get-item-thumbnail` <!-- {docsify-ignore} -->

*表示するサムネイルの画像サイズを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`'tainacan-small'` |  |

ソース：[class-tainacan-relationship.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php), [418行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/relationship/class-tainacan-relationship.php#L418-L425)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html--type-compound` <!-- {docsify-ignore} -->

*複合型メタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値のHTML表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-compound.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php), [261行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php#L261-L269)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string--type-compound` <!-- {docsify-ignore} -->

*複合型メタデータの値の文字列表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | 値の文字列表現です。
`$item_metadata` | `\Tainacan\Entities\Item_Metadata_Entity` | Item_Metadata_Entityオブジェクトです。

ソース：[class-tainacan-compound.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php), [304行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php#L304-L312)

---------------------------------
<br>

## `tainacan-get-child-item-metadatum-as-html-before-label` <!-- {docsify-ignore} -->

*クラス TainacanMetadatumType*


引数 | 型 | 説明
-------- | ---- | -----------
`'<h4 class="label child-metadatum-label">'` |  |
`$meta` |  |

ソース：[class-tainacan-compound.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php#L10-L324)

---------------------------------
<br>

## `tainacan-get-child-item-metadatum-as-html-after-label` <!-- {docsify-ignore} -->

*クラス TainacanMetadatumType*


引数 | 型 | 説明
-------- | ---- | -----------
`'</h4>'` |  |
`$meta` |  |

ソース：[class-tainacan-compound.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php#L10-L325)

---------------------------------
<br>

## `tainacan-get-child-item-metadatum-as-html-before-value` <!-- {docsify-ignore} -->

*クラス TainacanMetadatumType*


引数 | 型 | 説明
-------- | ---- | -----------
`'<div class="child-metadatum-value">'` |  |
`$meta` |  |

ソース：[class-tainacan-compound.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php#L10-L329)

---------------------------------
<br>

## `tainacan-get-child-item-metadatum-as-html-after-value` <!-- {docsify-ignore} -->

*クラス TainacanMetadatumType*


引数 | 型 | 説明
-------- | ---- | -----------
`'</div>'` |  |
`$meta` |  |

ソース：[class-tainacan-compound.php](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/views/admin/components/metadata-types/compound/class-tainacan-compound.php#L10-L330)

---------------------------------
<br>

## `tainacan-blocks-available-blocks` <!-- {docsify-ignore} -->

*プラグインがブロックを完全に取り除けるように、ブロック一覧を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`self::$blocks` |  |

ソース：[class-tainacan-gutenberg-blocks.php](https://github.com/tainacan/tainacan/blob/master/src/views/gutenberg-blocks/class-tainacan-gutenberg-blocks.php), [251行](https://github.com/tainacan/tainacan/blob/master/src/views/gutenberg-blocks/class-tainacan-gutenberg-blocks.php#L251-L260)

---------------------------------
<br>

## `tainacan-svg-icons-folder-path` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$icons_folder_path` |  |

ソース：[class-tainacan-svg-icon.php](https://github.com/tainacan/tainacan/blob/master/src/classes/traits/class-tainacan-svg-icon.php), [13行](https://github.com/tainacan/tainacan/blob/master/src/classes/traits/class-tainacan-svg-icon.php#L13-L22)

---------------------------------
<br>

## `tainacan-available-admin-ui-options` <!-- {docsify-ignore} -->

*利用可能な管理画面のUIオプションを、翻訳可能でグループ化した一覧として示します。*


引数 | 型 | 説明
-------- | ---- | -----------
`array('navigation' => array('label' => __('Navigation', 'tainacan'), 'description' => __('Options related to the overall plugin navigation such as sidemenu and fullscreen mode.', 'tainacan'), 'items' => array('forceFullscreenAdminMode' => __('Force Tainacan to always overlap WordPress admin menu and sidebar', 'tainacan'), 'hideBreadcrumbs' => __('Hide breadcrumbs', 'tainacan'), 'hideWordPressShorcutButton' => __('Hide WordPress shortcut button', 'tainacan'), 'hideSiteShorcutButton' => __('Hide site shortcut button', 'tainacan'), 'hideFullscreenTogglerButton' => __('Hide fullscreen toggler button', 'tainacan'), 'hideMenuCollapserButton' => __('Hide menu collapser button', 'tainacan'), 'hideNavigationSidebar' => __('Hide entire navigation side menu', 'tainacan'), 'hideNavigationHomeButton' => __('Hide home button in side menu', 'tainacan'), 'hideNavigationRepositoryMenu' => __('Hide "Repository" menu button in side menu', 'tainacan'), 'hideNavigationTaxonomiesButton' => __('Hide taxonomies button in repository submenu', 'tainacan'), 'hideNavigationMetadataButton' => __('Hide metadata button in repository submenu', 'tainacan'), 'hideNavigationFiltersButton' => __('Hide filters button in repository submenu', 'tainacan'), 'hideNavigationImportersButton' => __('Hide importers button in repository submenu', 'tainacan'), 'hideNavigationExportersButton' => __('Hide exporters button in repository submenu', 'tainacan'), 'hideNavigationActivitiesButton' => __('Hide activities button in repository submenu', 'tainacan'), 'hideNavigationCapabilitiesButton' => __('Hide permissions button in repository submenu', 'tainacan'), 'hideNavigationProcessesButton' => __('Hide processes button in repository submenu', 'tainacan'), 'hideNavigationReportsButton' => __('Hide reports button in repository submenu', 'tainacan'), 'hideNavigationCollectionsMenu' => __('Hide "Collections" menu button in side menu', 'tainacan'), 'hideNavigationCollectionsButton' => __('Hide collections list button in collections submenu', 'tainacan'), 'hideNavigationItemsButton' => __('Hide "All items" button in collections submenu', 'tainacan'), 'hideNavigationMyItemsButton' => __('Hide "My items" button in collections submenu', 'tainacan'), 'hideNavigationCollectionName' => __('Hide collection name in current collection submenu', 'tainacan'), 'hideNavigationCollectionItemsButton' => __('Hide "All items" button in current collection submenu', 'tainacan'), 'hideNavigationCollectionMyItemsButton' => __('Hide "My items" button in current collection submenu', 'tainacan'), 'hideNavigationCollectionSettingsButton' => __('Hide settings button in current collection submenu', 'tainacan'), 'hideNavigationCollectionMetadataButton' => __('Hide metadata button in current collection submenu', 'tainacan'), 'hideNavigationCollectionFiltersButton' => __('Hide filters button in current collection submenu', 'tainacan'), 'hideNavigationCollectionExportersButton' => __('Hide exporters button in current collection submenu', 'tainacan'), 'hideNavigationCollectionActivitiesButton' => __('Hide activities button in current collection submenu', 'tainacan'), 'hideNavigationCollectionCapabilitiesButton' => __('Hide permissions button in current collection submenu', 'tainacan'), 'hideNavigationCollectionReportsButton' => __('Hide reports button in current collection submenu', 'tainacan'), 'hideExternalEntityLinks' => __('Hide external site links for item, collection, taxonomies and other public pages', 'tainacan'), 'hideNavigationOtherMenu' => __('Hide "Other" menu button in side menu', 'tainacan'), 'hideNavigationSettingsButton' => __('Hide "Settings" button in side menu', 'tainacan'), 'hideNavigationRolesButton' => __('Hide "Roles" button in side menu', 'tainacan'), 'hideNavigationSystemCheckButton' => __('Hide "System Check" button in side menu', 'tainacan'), 'hideNavigationManagementToolsButton' => __('Hide "Management Tools" button in side menu', 'tainacan'))), 'dashboard' => array('label' => __('Dashboard', 'tainacan'), 'description' => __('Options related to the Dashboard page and its cards. Notice that each user may still hide the cards that remain in the screen.', 'tainacan'), 'items' => array('disableDashboardCardsSorting' => __('Disable dashboard cards sorting', 'tainacan'), 'hideDashboardRepositoryCard' => __('Hide repository card', 'tainacan'), 'hideDashboardRepositoryCardTaxonomiesButton' => __('Hide repository card taxonomies button', 'tainacan'), 'hideDashboardRepositoryCardMetadataButton' => __('Hide repository card metadata button', 'tainacan'), 'hideDashboardRepositoryCardFiltersButton' => __('Hide repository card filters button', 'tainacan'), 'hideDashboardRepositoryCardImportersButton' => __('Hide repository card importers button', 'tainacan'), 'showDashboardRepositoryCardExportersButton' => __('Show repository card exporters button', 'tainacan'), 'showDashboardRepositoryCardProcessesButton' => __('Show repository card processes button', 'tainacan'), 'showDashboardRepositoryCardActivitiesButton' => __('Show repository card activities button', 'tainacan'), 'showDashboardRepositoryCardCapabilitiesButton' => __('Show repository card capabilities button', 'tainacan'), 'showDashboardRepositoryCardReportsButton' => __('Show repository card reports button', 'tainacan'), 'hideDashboardCollectionsCard' => __('Hide collections card', 'tainacan'), 'hideDashboardCollectionsCardCollectionsListButton' => __('Hide collections card collections list button', 'tainacan'), 'hideDashboardCollectionsCardNewCollectionButton' => __('Hide collections card new collection button', 'tainacan'), 'hideDashboardCollectionsCardItemsListButton' => __('Hide collections card items list button', 'tainacan'), 'hideDashboardCollectionsCardMyItemsListButton' => __('Hide collections card "My items list" button', 'tainacan'), 'hideDashboardCollectionCards' => __('Hide collection cards', 'tainacan'), 'showOnlyCollectionCardsThatUserCanEdit' => __('Show only collections that user can edit items', 'tainacan'), 'showOnlyCollectionCardsAuthoredByUser' => __('Show only collections authored by the user', 'tainacan'), 'hideDashboardCollectionCardsItemsButton' => __('Hide collection cards items button', 'tainacan'), 'hideDashboardCollectionCardsExternalLinkButton' => __('Hide collection cards external link button', 'tainacan'), 'showDashboardCollectionCardsMyItemsButton' => __('Show collection cards "My items" button', 'tainacan'), 'hideDashboardCollectionCardsMetadataButton' => __('Hide collection cards metadata button', 'tainacan'), 'showDashboardCollectionCardsFiltersButton' => __('Show collection cards filters button', 'tainacan'), 'showDashboardCollectionCardsImportersButton' => __('Show collection cards importers button', 'tainacan'), 'showDashboardCollectionCardsExportersButton' => __('Show collection cards exporters button', 'tainacan'), 'showDashboardCollectionCardsActivitiesButton' => __('Show collection cards activities button', 'tainacan'), 'showDashboardCollectionCardsCapabilitiesButton' => __('Show collection cards capabilities button', 'tainacan'), 'showDashboardCollectionCardsReportsButton' => __('Show collection cards reports button', 'tainacan'), 'hideDashboardInfoCard' => __('Hide info card', 'tainacan'), 'hideDashboardInfoCardForumButton' => __('Hide info card user\'s forum button', 'tainacan'), 'hideDashboardInfoCardFAQButton' => __('Hide info card FAQ button', 'tainacan'), 'hideDashboardInfoCardWikiButton' => __('Hide info card wiki button', 'tainacan'), 'hideDashboardInfoCardSourceCodeButton' => __('Hide info card source code button', 'tainacan'), 'showDashboardInfoCardVideosButton' => __('Show info card videos button', 'tainacan'), 'hideDashboardNewsCard' => __('Hide news card', 'tainacan'))), 'items-list' => array('label' => __('Items list', 'tainacan'), 'description' => __('Options related to the admin pages that display the faceted search with items list.', 'tainacan'), 'items' => array('hideItemsListPageTitle' => __('Hide page title', 'tainacan'), 'hideItemsListBulkActionsButton' => __('Hide bulk actions button', 'tainacan'), 'hideItemsListMultipleSelection' => __('Hide multiple item selection', 'tainacan'), 'hideItemsListSelection' => __('Hide individual item selection', 'tainacan'), 'hideItemsListExposersButton' => __('Hide "View as..." button', 'tainacan'), 'hideItemsListViewModesButton' => __('Hide view mode selector button', 'tainacan'), 'hideDisplayedMetadataDropdown' => __('Hide displayed metadata dropdown', 'tainacan'), 'hideItemsListAdvancedSearch' => __('Hide advanced search', 'tainacan'), 'hideItemsListStatusTabs' => __('Hide status tabs', 'tainacan'), 'hideItemsListStatusTabsTotalItems' => __('Hide total items in status tabs', 'tainacan'), 'hideItemsListCreationDropdownBulkAdd' => __('Hide bulk add button in creation dropdown', 'tainacan'), 'hideItemsListCreationDropdownImport' => __('Hide import button in creation dropdown', 'tainacan'), 'hideItemsListContextMenu' => __('Hide right-click context menu', 'tainacan'), 'hideItemsListFilterCreationButton' => __('Hide create filters button', 'tainacan'), 'hideItemsListGoToPageButton' => __('Hide "Go to page" button', 'tainacan'), 'hideItemsListItemsPerPageButton' => __('Hide "Items per page" button', 'tainacan'))), 'item-editing-page' => array('label' => __('Item editing page', 'tainacan'), 'description' => __('Options related to the item edition form. Some of this settings may also be achieved via collection settings, but doing here will override any option.', 'tainacan'), 'items' => array('hideItemEditionPageTitle' => __('Hide page title', 'tainacan'), 'itemEditionPublicationSectionInsideTabs' => __('Show publication section inside tabs', 'tainacan'), 'itemEditionDocumentInsideTabs' => __('Show document entry inside tabs', 'tainacan'), 'itemEditionAttachmentsInsideTabs' => __('Show attachments inside tabs', 'tainacan'), 'hideItemEditionPublicationSection' => __('Hide publication section', 'tainacan'), 'hideItemEditionStatusOption' => __('Hide status options', 'tainacan'), 'hideItemEditionStatusPublishOption' => __('Hide public status option', 'tainacan'), 'hideItemEditionStatusPrivateOption' => __('Hide private status option', 'tainacan'), 'hideItemEditionStatusPendingOption' => __('Hide pending status option', 'tainacan'), 'hideItemEditionCommentsToggle' => __('Hide comments option', 'tainacan'), 'hideItemEditionDocument' => __('Hide document entry completely', 'tainacan'), 'hideItemEditionDocumentFileInput' => __('Hide file type document entry', 'tainacan'), 'hideItemEditionDocumentTextInput' => __('Hide text type document entry', 'tainacan'), 'hideItemEditionDocumentUrlInput' => __('Hide URL type document entry', 'tainacan'), 'hideItemEditionThumbnail' => __('Hide thumbnail', 'tainacan'), 'hideItemEditionAttachments' => __('Hide attachments', 'tainacan'), 'itemEditionStatusOptionOnFooterDropdown' => __('Show status option in footer dropdown', 'tainacan'), 'allowItemEditionModalInsideModal' => __('Allow item creation modal inside another modal (experimental)', 'tainacan'))), 'item-page' => array('label' => __('Item page', 'tainacan'), 'description' => __('Options related to the item page inside the admin', 'tainacan'), 'items' => array('hideItemSinglePageTitle' => __('Hide page title', 'tainacan'), 'hideItemSingleCurrentStatus' => __('Hide status', 'tainacan'), 'hideItemSingleCurrentVisibility' => __('Hide visibility status', 'tainacan'), 'hideItemSingleCommentsOpen' => __('Hide comments condition', 'tainacan'), 'hideItemSingleDocument' => __('Hide document', 'tainacan'), 'hideItemSingleThumbnail' => __('Hide thumbnail', 'tainacan'), 'hideItemSingleAttachments' => __('Hide attachments', 'tainacan'), 'hideItemSingleActivities' => __('Hide activities', 'tainacan'), 'hideItemSingleExposers' => __('Hide "View as..." button', 'tainacan'))))` |  |

ソース：[class-tainacan-admin-ui-options.php](https://github.com/tainacan/tainacan/blob/master/src/classes/traits/class-tainacan-admin-ui-options.php), [15行](https://github.com/tainacan/tainacan/blob/master/src/classes/traits/class-tainacan-admin-ui-options.php#L15-L179)

---------------------------------
<br>

## `tainacan-oai-repository-name` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`get_bloginfo('name')` |  |

ソース：[class-tainacan-oaipmh-data-provider.php](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-data-provider.php), [81行](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-data-provider.php#L81-L81)

---------------------------------
<br>

## `tainacan-oai-admin-email` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`get_bloginfo('admin_email')` |  |

ソース：[class-tainacan-oaipmh-data-provider.php](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-data-provider.php), [84行](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-data-provider.php#L84-L84)

---------------------------------
<br>

## `tainacan-oai-earliest-datestamp` <!-- {docsify-ignore} -->

*Identifyで通知する、リポジトリの最も古い日付を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$result` | `string` | YYYY-MM-DDThh:mm:ssZ形式の日時です。

ソース：[class-tainacan-oaipmh-data-provider.php](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-data-provider.php), [130行](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-data-provider.php#L130-L135)

---------------------------------
<br>

## `tainacan-oai-token-valid` <!-- {docsify-ignore} -->

*resumptionTokenの有効期間を秒で指定します。既定値は24時間です。*


引数 | 型 | 説明
-------- | ---- | -----------
`DAY_IN_SECONDS` |  |

ソース：[class-tainacan-oaipmh-token-manager.php](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-token-manager.php), [27行](https://github.com/tainacan/tainacan/blob/master/src/classes/oaipmh/class-tainacan-oaipmh-token-manager.php#L27-L32)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*{@inheritDoc}*


引数 | 型 | 説明
-------- | ---- | -----------
`['name' => ['map' => 'post_title', 'title' => __('Name', 'tainacan'), 'type' => 'string', 'description' => __('The title of the collection', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'status' => ['map' => 'post_status', 'title' => __('Status', 'tainacan'), 'type' => 'string', 'default' => '', 'description' => __('The current situation of the collection. It also affects the visibility of the collection items, as public items from private collections do not appear in the site.', 'tainacan')], 'author_id' => ['map' => 'post_author', 'title' => __('Author ID', 'tainacan'), 'type' => 'string', 'description' => __('The collection author\'s user ID (numeric string)', 'tainacan')], 'creation_date' => ['map' => 'post_date', 'title' => __('Creation Date', 'tainacan'), 'type' => 'string', 'description' => __('The collection creation date', 'tainacan')], 'modification_date' => ['map' => 'post_modified', 'title' => __('Modification Date', 'tainacan'), 'type' => 'string', 'description' => __('The collection modification date', 'tainacan')], 'order' => ['map' => 'order', 'title' => __('Order', 'tainacan'), 'type' => 'string', 'description' => __('Collection order. This metadata is used if collections are manually ordered.', 'tainacan')], 'parent' => ['map' => 'post_parent', 'title' => __('Parent Collection', 'tainacan'), 'type' => 'integer', 'description' => __('Original collection from which features are inherited', 'tainacan')], 'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('An introductory text describing the collection', 'tainacan'), 'default' => ''], 'slug' => ['map' => 'post_name', 'title' => __('Slug', 'tainacan'), 'type' => 'string', 'description' => __('An unique and sanitized string representation of the collection, used to build the collection URL. It must not contain any special characters or spaces.', 'tainacan')], 'default_orderby' => ['map' => 'meta', 'title' => __('Default order metadata', 'tainacan'), 'type' => ['string', 'array', 'object'], 'description' => __('Default property that items in this collections will be ordered by', 'tainacan'), 'default' => 'date'], 'default_order' => ['map' => 'meta', 'title' => __('Default order', 'tainacan'), 'description' => __('Default order for items in this collection. ASC or DESC', 'tainacan'), 'type' => 'string', 'default' => 'ASC', 'enum' => ['ASC', 'DESC'], 'validation' => v::stringType()->in(['ASC', 'DESC'])], 'default_per_page' => ['map' => 'meta', 'title' => __('Default items per page', 'tainacan'), 'type' => 'integer', 'default' => 12, 'description' => __('Default number of items shown per page in the public items listing of this collection.', 'tainacan'), 'validation' => v::intVal()->between(1, $max_per_page)], 'default_displayed_metadata' => ['map' => 'meta', 'title' => __('Default Displayed Metadata', 'tainacan'), 'type' => ['array', 'object', 'string'], 'items' => ['type' => ['array', 'string', 'integer', 'object']], 'default' => [], 'description' => __('List of collection properties that will be displayed in the table view', 'tainacan')], 'default_view_mode' => ['map' => 'meta', 'title' => __('Default view mode', 'tainacan'), 'type' => 'string', 'description' => __('Collection default visualization mode', 'tainacan'), 'default' => 'table'], 'enabled_view_modes' => ['map' => 'meta', 'title' => __('Enabled view modes', 'tainacan'), 'type' => 'array', 'description' => __('Which visualization modes will be available for the public to choose from', 'tainacan'), 'default' => ['table', 'cards', 'masonry'], 'items' => ['type' => 'string']], 'metadata_section_order' => ['map' => 'meta', 'title' => __('Metadata order', 'tainacan'), 'type' => 'array', 'items' => ['type' => 'object', 'properties' => ['id' => ['description' => __('Metadata Section ID', 'tainacan'), 'type' => ['integer', 'string']], 'enabled' => ['description' => __('Whether the metadata section is enabled or not.', 'tainacan'), 'type' => 'boolean'], 'metadata_order' => ['type' => 'array', 'description' => __('Array containing the metadata order inside the section', 'tainacan'), 'items' => ['type' => 'object', 'properties' => ['id' => ['description' => __('Metadata ID', 'tainacan'), 'type' => 'integer'], 'enabled' => ['description' => __('Whether the metadata is enabled or not.', 'tainacan'), 'type' => 'boolean']]]]]], 'description' => __('The order of the metadata section in the collection', 'tainacan')], 'metadata_order' => ['map' => 'meta', 'title' => __('Metadata order', 'tainacan'), 'type' => 'array', 'description' => __('The order of the metadata in the collection', 'tainacan'), 'items' => ['type' => 'object', 'properties' => ['id' => ['description' => __('Metadata ID', 'tainacan'), 'type' => 'integer'], 'enabled' => ['description' => __('Whether the metadata is enabled or not.', 'tainacan'), 'type' => 'boolean']]]], 'filters_order' => ['map' => 'meta', 'title' => __('Filters order', 'tainacan'), 'type' => 'array', 'description' => __('The order of the filters in the collection', 'tainacan'), 'items' => ['type' => 'object', 'properties' => ['id' => ['description' => __('Filter ID', 'tainacan'), 'type' => 'integer'], 'enabled' => ['description' => __('Whether the filter is enabled or not.', 'tainacan'), 'type' => 'boolean']]]], 'enable_cover_page' => [
    'map' => 'meta',
    'title' => __('Enable Cover Page', 'tainacan'),
    'type' => 'string',
    'description' => __('To use this page as the home page of this collection', 'tainacan'),
    'on_error' => __('Value should be yes or no', 'tainacan'),
    'enum' => ['yes', 'no'],
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'default' => 'no',
], 'cover_page_id' => [
    'map' => 'meta',
    'title' => __('Cover Page ID', 'tainacan'),
    'type' => ['integer', 'string'],
    'description' => __('If enabled, this custom page will be used as cover for this collection, instead of default items list.', 'tainacan'),
    'on_error' => __('Invalid page', 'tainacan'),
    //'validation' => v::numeric(),
    'default' => '',
], 'header_image_id' => [
    'map' => 'meta',
    'title' => __('Header Image', 'tainacan'),
    'type' => 'string',
    'description' => __('The image to be used in collection header, if the theme has one.', 'tainacan'),
    'on_error' => __('Invalid image', 'tainacan'),
    //'validation' => v::numeric(),
    'default' => '',
], '_thumbnail_id' => ['map' => 'meta', 'title' => __('Thumbnail', 'tainacan'), 'description' => __('Squared reduced-size version of a picture that helps recognizing and organizing files', 'tainacan'), 'type' => ['integer', 'string']], 'comment_status' => ['map' => 'comment_status', 'title' => __('Comment Status', 'tainacan'), 'type' => 'string', 'description' => __('Collection comment status: "open" means comments are allowed, "closed" means comments are not allowed.', 'tainacan'), 'default' => get_default_comment_status(Entities\Collection::get_post_type()), 'enum' => ['open', 'closed'], 'validation' => v::optional(v::stringType()->in(['open', 'closed']))], 'allow_comments' => ['map' => 'meta', 'title' => __('Allow enabling comments on items', 'tainacan'), 'type' => 'string', 'description' => __('If this option is enabled, items of this collection can be set to enable a comments section on their page. "open" means comments are allowed, "closed" means comments are not allowed.', 'tainacan'), 'default' => 'closed', 'enum' => ['open', 'closed'], 'validation' => v::optional(v::stringType()->in(['open', 'closed']))], 'allow_item_slug_editing' => ['map' => 'meta', 'title' => __('Allow changing the item slug', 'tainacan'), 'type' => 'string', 'description' => __('If this option is enabled, users will be able to modify the item original slug, resulting in changes to the item permalink.', 'tainacan'), 'default' => 'no', 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'allow_item_author_editing' => ['map' => 'meta', 'title' => __('Allow changing the item author', 'tainacan'), 'type' => 'string', 'description' => __('If this option is enabled, users will be able to modify the item original authorship, resulting in changes to who can edit it and who is credited as creator of it.', 'tainacan'), 'default' => 'no', 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'submission_anonymous_user' => ['map' => 'meta', 'title' => __('Allows submission by anonymous user', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, allows submission by anonymous users, whose does not have to be logged in with permissions on the WordPress system.', 'tainacan'), 'default' => 'no', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'submission_default_status' => ['map' => 'meta', 'title' => __('Default submission item status', 'tainacan'), 'type' => 'string', 'description' => __('The default status of the item that will be created in the collection after submission.', 'tainacan'), 'default' => 'draft'], 'allows_submission' => ['map' => 'meta', 'title' => __('Allows item submission', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, the collection allows item submission, for example via the Item Submission block.', 'tainacan'), 'default' => 'no', 'enum' => ['yes', 'no'], 'on_error' => __('Value should be yes or no', 'tainacan'), 'validation' => v::stringType()->in(['yes', 'no'])], 'hide_items_thumbnail_on_lists' => [
    'map' => 'meta',
    'title' => __('Hide items thumbnail on lists', 'tainacan'),
    'type' => 'string',
    'description' => __('Enable this option to never display the item thumbnail on the items list. This is ment for collections made of mainly textual content.', 'tainacan'),
    'on_error' => __('Value should be yes or no', 'tainacan'),
    'enum' => ['yes', 'no'],
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'default' => 'no',
], 'submission_use_recaptcha' => ['map' => 'meta', 'title' => __('Use reCAPTCHA verification on submission form', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, the collection allows item submission using a reCAPTCHA', 'tainacan'), 'default' => 'no', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'default_metadata_section_properties' => ['map' => 'meta', 'title' => __('Default metadata section properties', 'tainacan'), 'type' => 'object', 'description' => __('The default metadata section properties', 'tainacan'), 'properties' => ['name' => ['type' => 'string', 'description' => __('The name of the default metadata section', 'tainacan')], 'description' => ['type' => 'string', 'description' => __('The description of the default metadata section', 'tainacan')], 'description_bellow_name' => ['type' => 'string', 'description' => __('Whether the description should appear bellow the metadata section.', 'tainacan'), 'enum' => ['yes', 'no']]]], 'item_require_document' => ['map' => 'meta', 'title' => __('Require document', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, items can only be published if they have a main document. Items without a document can still be saved as draft.', 'tainacan'), 'default' => 'no', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_enabled_document_types' => ['map' => 'meta', 'title' => __('Enabled document types', 'tainacan'), 'type' => 'object', 'description' => __('The document types that are available in the item edition form.', 'tainacan'), 'items' => ['type' => 'object', 'properties' => ['enabled' => ['description' => __('Whether the document type is enabled or not.', 'tainacan'), 'type' => 'string', 'enum' => ['yes', 'no']], 'label' => ['description' => __('The label that will represent the document type.', 'tainacan'), 'type' => 'string'], 'icon' => ['description' => __('The slug of the icon that will represent the document type.', 'tainacan'), 'type' => 'string']]], 'default' => ['attachment' => ['enabled' => 'yes', 'label' => __('File', 'tainacan'), 'icon' => 'attachments'], 'url' => ['enabled' => 'yes', 'label' => __('URL', 'tainacan'), 'icon' => 'url'], 'text' => ['enabled' => 'yes', 'label' => __('Text', 'tainacan'), 'icon' => 'text']]], 'item_publication_label' => ['map' => 'meta', 'title' => __('Publication area label', 'tainacan'), 'type' => 'string', 'description' => __('The label for the publication section in the item edition form, where author, status, slug and comments options appear', 'tainacan'), 'default' => __('Publication data', 'tainacan')], 'item_document_label' => ['map' => 'meta', 'title' => __('Main document label', 'tainacan'), 'type' => 'string', 'description' => __('The label for the main document section in the item edition form', 'tainacan'), 'default' => __('Document', 'tainacan')], 'item_thumbnail_label' => ['map' => 'meta', 'title' => __('Thumbnail label', 'tainacan'), 'type' => 'string', 'description' => __('The label for the thumbnail section in the item edition form', 'tainacan'), 'default' => __('Thumbnail', 'tainacan')], 'item_enable_thumbnail' => ['map' => 'meta', 'title' => __('Item thumbnail', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, each item can have a thumbnail customized instead of the one automatically generated based on the item document.', 'tainacan'), 'default' => 'yes', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_attachment_label' => ['map' => 'meta', 'title' => __('Attachments label', 'tainacan'), 'type' => 'string', 'description' => __('The label for the attachments section in the item edition form', 'tainacan'), 'default' => __('Attachments', 'tainacan')], 'item_enable_attachments' => ['map' => 'meta', 'title' => __('Item attachments', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, each item can have a set of files attached to it, complementary to the item document.', 'tainacan'), 'default' => 'yes', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_enable_metadata_focus_mode' => ['map' => 'meta', 'title' => __('Metadata focus mode', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, a button can start a special navigation mode, that focus one metadatum per time in the item edition form.', 'tainacan'), 'default' => 'yes', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_enable_metadata_required_filter' => ['map' => 'meta', 'title' => __('Metadata required filter', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, a switch can be toggled to display only required metadata in the item edition form.', 'tainacan'), 'default' => 'yes', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_enable_metadata_searchbar' => ['map' => 'meta', 'title' => __('Metadata search bar', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, a search bar can be used for filtering the list of metadata in the item edition form.', 'tainacan'), 'default' => 'yes', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_enable_metadata_collapses' => ['map' => 'meta', 'title' => __('Metadata collapses', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, each metadata in the item form will be wrapped in a collapsable component.', 'tainacan'), 'default' => 'yes', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_enable_metadata_enumeration' => ['map' => 'meta', 'title' => __('Metadata enumeration', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, the metadata sections and their metadata in the item form will be enumerated automatically.', 'tainacan'), 'default' => 'no', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])], 'item_enable_document_content_editing' => ['map' => 'meta', 'title' => __('Document content editing', 'tainacan'), 'type' => 'string', 'description' => __('If enabled, the item edition form shows controls to view, extract and edit the textual content stored from item documents for use in search.', 'tainacan'), 'default' => 'yes', 'on_error' => __('Value should be yes or no', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no'])]]` |  |

ソース：[class-tainacan-collections.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-collections.php), [83行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-collections.php#L83-L584)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*IDまたはWP_Queryの引数に基づいて、コレクションを取得します。*

投稿として保存します。WP_Queryのドキュメントを確認してください。
$argsで指定できるすべての引数は、WP_Queryのドキュメントを参照してください（@see <https://developer.wordpress.org/reference/classes/wp_query/>）。
nameやdescriptionなどの対応付けられたプロパティも引数にでき、適切なWP_Queryの引数に変換されます。

$argsに数値を渡すと、\Tainacan\Entities\Collectionオブジェクトを返します。ただし、投稿が見つからない、またはエンティティの投稿タイプに一致しない場合は、空の配列を返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | WP_Queryの引数、またはintの$args（コレクションのID）
`'collections'` |  |

ソース：[class-tainacan-collections.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-collections.php), [668行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-collections.php#L668-L712)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`[
    'title' => ['map' => 'post_title', 'title' => __('Title', 'tainacan'), 'type' => 'string', 'description' => __('The title of the log', 'tainacan'), 'on_error' => __('The title should be a text value and not empty', 'tainacan'), 'validation' => ''],
    'date' => ['map' => 'post_date', 'title' => __('Log date', 'tainacan'), 'type' => 'string', 'description' => __('The moment when the log was registered', 'tainacan')],
    'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The log description', 'tainacan'), 'default' => '', 'validation' => ''],
    'slug' => ['map' => 'post_name', 'title' => __('Slug', 'tainacan'), 'type' => 'string', 'description' => __('The log slug', 'tainacan'), 'validation' => ''],
    'user_id' => ['map' => 'post_author', 'title' => __('User ID', 'tainacan'), 'type' => 'integer', 'description' => __('Unique identifier', 'tainacan'), 'validation' => ''],
    'item_id' => ['map' => 'meta', 'title' => __('Item ID', 'tainacan'), 'description' => __('Item ID', 'tainacan'), 'type' => 'integer'],
    // 'value'          => [
    // 	'map'         => 'meta',
    // 	'title'       => __( 'Actual value', 'tainacan' ),
    // 	'type'        => 'string',
    // 	'description' => __( 'The actual log value' ),
    // 	'validation'  => ''
    // ],
    'log_diffs' => [
        // deprecated
        'map' => 'meta',
        'title' => __('Log differences', 'tainacan'),
        'description' => __('Differences between old and new versions of object', 'tainacan'),
        'type' => 'string',
    ],
    'collection_id' => ['map' => 'meta', 'title' => __('Log collection relationship', 'tainacan'), 'description' => __('The ID of the collection that this log is related to', 'tainacan'), 'type' => 'string'],
    'object_id' => ['map' => 'meta', 'title' => __('Log item relationship', 'tainacan'), 'description' => __('The ID of the object that this log is related to', 'tainacan'), 'type' => ['string', 'integer']],
    'object_type' => ['map' => 'meta', 'title' => __('Log item relationship', 'tainacan'), 'description' => __('The type of the object that this log is related to', 'tainacan'), 'type' => 'string'],
    'old_value' => ['map' => 'meta', 'title' => __('Old value', 'tainacan'), 'description' => __('Value of the field previous to the edition registered by the log.', 'tainacan'), 'type' => 'string'],
    'new_value' => ['map' => 'meta', 'title' => __('New value', 'tainacan'), 'description' => __('Value of the field after the edition registered by the log.', 'tainacan'), 'type' => 'string'],
    'action' => ['map' => 'meta', 'title' => __('Action', 'tainacan'), 'description' => __('Type of action registered by the log.', 'tainacan'), 'type' => 'string'],
]` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-logs-deprecated.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php), [29行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php#L29-L157)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*IDまたはWP_Queryの引数に基づいて、ログを取得します。*

投稿として保存します。WP_Queryのドキュメントを確認してください。
$argsで指定できるすべての引数は、WP_Queryのドキュメントを参照してください（@see <https://developer.wordpress.org/reference/classes/wp_query/>）。
nameやdescriptionなどの対応付けられたプロパティも引数にでき、適切なWP_Queryの引数に変換されます。

$argsに数値を渡すと、\Tainacan\Entities\Logオブジェクトを返します。ただし、投稿が見つからない、またはエンティティの投稿タイプに一致しない場合は、空の配列を返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | WP_Queryの引数、またはintの$args（ログのID）
`'logs'` |  |

ソース：[class-tainacan-logs-deprecated.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php), [205行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php#L205-L244)

---------------------------------
<br>

## `tainacan-entity-diff` <!-- {docsify-ignore} -->

*リポジトリの2つのエンティティを比較し、insertフックで使うcurrent_diffプロパティを設定します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$diff` |  |
`$unsaved` | `\Tainacan\Entities\Entity` | これから保存する、新しいエンティティです。
`$old` |  |

ソース：[class-tainacan-logs-deprecated.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php), [401行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php#L401-L468)

---------------------------------
<br>

## `tainacan-entity-diff` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$diff` |  |
`$unsaved` |  |
`$old` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-logs-deprecated.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php), [29行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs-deprecated.php#L29-L495)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$required_validation_statuses` |  |

ソース：[class-tainacan-repository.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php), [165行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-repository.php#L165-L165)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*Tainacanのタクソノミーのタームを管理するリポジトリです。*

タクソノミーのタームの作成を含む、すべてのデータベース操作を扱います。
適切な検証とログ記録を行い、更新、削除、検索を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`['term_id' => ['map' => 'term_id', 'title' => __('ID', 'tainacan'), 'type' => 'integer', 'description' => __('Unique identifier', 'tainacan')], 'name' => ['map' => 'name', 'title' => __('Name', 'tainacan'), 'type' => 'string', 'description' => __('Name of the term', 'tainacan'), 'on_error' => __('The name is empty', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'parent' => ['map' => 'parent', 'title' => __('Parent', 'tainacan'), 'type' => 'integer', 'description' => __('The parent of the term', 'tainacan'), 'default' => 0], 'description' => ['map' => 'description', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The term description', 'tainacan'), 'default' => ''], 'taxonomy' => ['map' => 'taxonomy', 'title' => __('Taxonomy', 'tainacan'), 'type' => 'string', 'description' => __('The term taxonomy', 'tainacan'), 'on_error' => __('The taxonomy is empty', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'user' => ['map' => 'termmeta', 'title' => __('User', 'tainacan'), 'type' => 'integer', 'description' => __('The term creator', 'tainacan'), 'on_error' => __('The user is empty or invalid', 'tainacan'), 'default' => get_current_user_id()], 'header_image_id' => [
    'map' => 'termmeta',
    'title' => __('Header Image', 'tainacan'),
    'type' => 'string',
    'description' => __('The image to be used in term header', 'tainacan'),
    'on_error' => __('Invalid image', 'tainacan'),
    //'validation' => v::numeric(),
    'default' => '',
], 'cover_page_id' => ['map' => 'termmeta', 'title' => __('Cover Page ID', 'tainacan'), 'type' => ['integer', 'string'], 'description' => __('If defined, this custom page will be used as cover for this term, instead of default items list.', 'tainacan'), 'on_error' => __('Invalid page', 'tainacan'), 'default' => ''], 'hide_empty' => ['map' => 'hide_empty', 'title' => __('Hide empty', 'tainacan'), 'type' => 'boolean', 'description' => __('Hide empty terms', 'tainacan')]]` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-terms.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php), [11行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-terms.php#L11-L101)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*{@inheritDoc}*


引数 | 型 | 説明
-------- | ---- | -----------
`['name' => ['map' => 'post_title', 'title' => __('Name', 'tainacan'), 'type' => 'string', 'description' => __('Name of the metadata section', 'tainacan'), 'on_error' => __('The name should be a text value and not empty', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'slug' => ['map' => 'post_name', 'title' => __('Slug', 'tainacan'), 'type' => 'string', 'description' => __('A unique and sanitized string representation of the metadata sction', 'tainacan')], 'status' => ['map' => 'post_status', 'title' => __('Status', 'tainacan'), 'type' => 'string', 'default' => 'publish', 'description' => __('Status for control of visibility and access.', 'tainacan')], 'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The metadata section description.', 'tainacan'), 'default' => ''], 'description_bellow_name' => [
    'map' => 'meta',
    'title' => __('Description below name', 'tainacan'),
    'type' => 'string',
    'description' => __('Whether the section metadata description should be displayed below the name instead of inside a tooltip.', 'tainacan'),
    'on_error' => __('Please set the "Description below name" value as "yes" or "no"', 'tainacan'),
    'enum' => ['yes', 'no'],
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'default' => 'no',
], 'collection_id' => ['map' => 'meta', 'title' => __('Collection', 'tainacan'), 'type' => ['integer', 'string'], 'description' => __('The collection ID', 'tainacan')], 'is_conditional_section' => ['map' => 'meta', 'title' => __('Enable conditional section', 'tainacan'), 'type' => 'string', 'description' => __('Binds this section visibility to a set of rules related to some metadata values.', 'tainacan'), 'on_error' => __('Value should be "yes" or "no"', 'tainacan'), 'enum' => ['yes', 'no'], 'validation' => v::stringType()->in(['yes', 'no']), 'default' => 'no'], 'conditional_section_rules' => ['map' => 'meta', 'title' => __('Conditional section rules', 'tainacan'), 'type' => ['object', 'array'], 'description' => __('The conditions that will allow this section to be displayed, based on metadata values.', 'tainacan')]]` |  |

ソース：[class-tainacan-metadata-sections.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata-sections.php), [26行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata-sections.php#L26-L93)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*IDまたはWP_Queryの引数に基づいて、メタデータセクションを取得します。*

投稿として保存します。WP_Queryのドキュメントを確認してください。
$argsで指定できるすべての引数は、WP_Queryのドキュメントを参照してください（@see <https://developer.wordpress.org/reference/classes/wp_query/>）。
nameやdescriptionなどの対応付けられたプロパティも引数にでき、適切なWP_Queryの引数に変換されます。

$argsに数値を渡すと、\Tainacan\Entities\Metadata_Sectionオブジェクトを返します。ただし、投稿が見つからない、またはエンティティの投稿タイプに一致しない場合は、空の配列を返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | WP_Queryの引数、またはintの$args（メタデータセクションのID）
`'metadata-section'` |  |

ソース：[class-tainacan-metadata-sections.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata-sections.php), [178行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata-sections.php#L178-L215)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*Tainacanのタクソノミーを管理するリポジトリです。*

タクソノミーの作成を含む、すべてのデータベース操作を扱います。
適切な検証とログ記録を行い、更新、削除、検索を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`['name' => ['map' => 'post_title', 'title' => __('Name', 'tainacan'), 'type' => 'string', 'description' => __('Name of the taxonomy', 'tainacan'), 'on_error' => __('The taxonomy name should be a text value and should not be empty.', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The taxonomy description', 'tainacan'), 'default' => '', 'validation' => ''], 'slug' => ['map' => 'post_name', 'title' => __('Slug', 'tainacan'), 'type' => 'string', 'description' => __('The taxonomy slug', 'tainacan'), 'validation' => ''], 'allow_insert' => [
    'map' => 'meta',
    'title' => __('Allow insert', 'tainacan'),
    'type' => 'string',
    'description' => __('Allow/Deny the creation of new terms in the taxonomy', 'tainacan'),
    'on_error' => __('Invalid insertion, allowed values are ( yes/no )', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'enum' => ['yes', 'no'],
    'default' => 'yes',
], 'hierarchical' => [
    'map' => 'meta',
    'title' => __('Allow terms hierarchy', 'tainacan'),
    'type' => 'string',
    'description' => __('Allow/Deny the existence of terms children to build a hierarchy', 'tainacan'),
    'on_error' => __('Invalid insertion, allowed values are ( yes/no )', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'enum' => ['yes', 'no'],
    'default' => 'yes',
], 'enabled_post_types' => ['map' => 'meta_multi', 'title' => __('Enabled for post types', 'tainacan'), 'type' => ['array', 'string'], 'description' => __('Also enable this taxonomy for other WordPress post types', 'tainacan'), 'on_error' => __('Error enabling this taxonomy for post types', 'tainacan'), 'validation' => '', 'default' => []], 'collections_ids' => ['map' => 'meta_multi', 'title' => __('Collections', 'tainacan'), 'type' => 'string', 'description' => __('The IDs of collection where the taxonomy is used', 'tainacan'), 'validation' => '']]` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-taxonomies.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-taxonomies.php), [11行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-taxonomies.php#L11-L91)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*IDまたはWP_Queryの引数に基づいて、タクソノミーを取得します。*

投稿として保存します。WP_Queryのドキュメントを確認してください。
$argsで指定できるすべての引数は、WP_Queryのドキュメントを参照してください（@see <https://developer.wordpress.org/reference/classes/wp_query/>）。
nameやdescriptionなどの対応付けられたプロパティも引数にでき、適切なWP_Queryの引数に変換されます。

$argsに数値を渡すと、\Tainacan\Entities\Taxonomyオブジェクトを返します。ただし、投稿が見つからない、またはエンティティの投稿タイプに一致しない場合は、空の配列を返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | WP_Queryの引数、またはintの$args（taxonomyのID）
`'taxonomies'` |  |

ソース：[class-tainacan-taxonomies.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-taxonomies.php), [162行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-taxonomies.php#L162-L203)

---------------------------------
<br>

## `tainacan-managed-item-statuses` <!-- {docsify-ignore} -->

*Tainacanがアイテムとして一覧表示し、件数に数える投稿ステータスです。*

ごみ箱には専用のタブがあります。`future`は、引き続き有効なWordPressのステータスですが、サイトが`tainacan-managed-item-statuses`フィルターで追加しない限り、これらの合計とアイテムのクエリには含めません。そこで追加したステータスは、WordPressに未登録でも一覧に含め、回復処理も変更しません。ほかの不明なステータスは合計から除外され、下書きに移せます。


引数 | 型 | 説明
-------- | ---- | -----------
`array('publish', 'private', 'pending', 'draft')` |  |

ソース：[class-tainacan-items.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php), [47行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php#L47-L60)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*Tainacanのアイテムを管理するリポジトリです。*

アイテムの作成を含む、すべてのデータベース操作を扱います。
適切な検証とログ記録を行い、更新、削除、検索を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`['title' => ['map' => 'post_title', 'title' => __('Title', 'tainacan'), 'type' => 'string', 'description' => __('Title of the item', 'tainacan'), 'on_error' => __('The title should be a text value and not empty', 'tainacan')], 'status' => ['map' => 'post_status', 'title' => __('Status', 'tainacan'), 'type' => 'string', 'default' => 'draft', 'description' => __('The current situation of the item. Notice that the item visibility also depends on the collection status.', 'tainacan')], 'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The item description', 'tainacan'), 'default' => '', 'validation' => ''], 'collection_id' => ['map' => 'meta', 'title' => __('Collection', 'tainacan'), 'type' => 'integer', 'description' => __('The collection ID', 'tainacan'), 'validation' => ''], 'author_id' => ['map' => 'post_author', 'title' => __('Author', 'tainacan'), 'type' => 'string', 'description' => __('The item author\'s user ID (numeric string)', 'tainacan')], 'slug' => ['map' => 'post_name', 'title' => __('Slug', 'tainacan'), 'type' => 'string', 'description' => __('Slug is the editable portion of a page link, located a the end of an URL. Usually presents the title of the item without special characters, separated by hiphen instead of spaces.', 'tainacan')], 'creation_date' => ['map' => 'post_date', 'title' => __('Creation Date', 'tainacan'), 'type' => 'string', 'description' => __('The item creation date', 'tainacan')], 'modification_date' => ['map' => 'post_modified', 'title' => __('Modification Date', 'tainacan'), 'type' => 'string', 'description' => __('The item modification date', 'tainacan')], 'terms' => ['map' => 'terms', 'title' => __('Term IDs', 'tainacan'), 'type' => 'array', 'description' => __('The item term IDs', 'tainacan'), 'items' => ['type' => ['string', 'integer']]], 'document_type' => ['map' => 'meta', 'title' => __('Document Type', 'tainacan'), 'type' => 'string', 'description' => __('The document type, can be a local attachment, an external URL or a text', 'tainacan'), 'on_error' => __('Invalid document type', 'tainacan'), 'enum' => ['attachment', 'url', 'text', 'empty'], 'validation' => v::stringType()->in(['attachment', 'url', 'text', 'empty']), 'default' => 'empty'], 'document' => ['map' => 'meta', 'title' => __('Document', 'tainacan'), 'type' => 'string', 'description' => __('The item main content. May be a file attached, an URL or a text depending on the type of the document.', 'tainacan'), 'on_error' => __('Invalid document', 'tainacan'), 'default' => ''], 'document_options' => ['map' => 'meta', 'title' => __('Document options', 'tainacan'), 'type' => 'object', 'description' => __('Object of options related to the document display.', 'tainacan'), 'on_error' => __('Invalid document options', 'tainacan'), 'properties' => array('forced_iframe' => array('description' => __('Render content in iframe', 'tainacan'), 'type' => 'boolean', 'context' => array('view', 'edit', 'embed'), 'default' => false), 'is_image' => array('title' => __('Is link to external image', 'tainacan'), 'description' => __('Is link to external image', 'tainacan'), 'type' => 'boolean', 'context' => array('view', 'edit', 'embed'), 'default' => false), 'forced_iframe_height' => array('description' => __('Iframe height (px)', 'tainacan'), 'type' => 'number', 'context' => array('view', 'edit', 'embed'), 'default' => 450), 'forced_iframe_width' => array('description' => __('Iframe width (px)', 'tainacan'), 'type' => 'number', 'context' => array('view', 'edit', 'embed'), 'default' => 600), 'forced_iframe_allowfullscreen' => array('description' => __('Allow fullscreen on forced iframe', 'tainacan'), 'type' => 'boolean', 'context' => array('view', 'edit', 'embed'), 'default' => false))], 'document_content_index' => ['map' => 'meta', 'title' => __('Document Content Index', 'tainacan'), 'type' => 'string', 'description' => __('The document content to be used in textual search', 'tainacan')], '_thumbnail_id' => ['map' => 'meta', 'title' => __('Thumbnail', 'tainacan'), 'description' => __('Squared reduced-size version of a picture that helps recognizing and organizing files', 'tainacan'), 'type' => ['integer', 'string']], 'comment_status' => ['map' => 'comment_status', 'title' => __('Comment Status', 'tainacan'), 'type' => 'string', 'description' => __('Item comment status: "open" means comments are allowed, "closed" means comments are not allowed.', 'tainacan'), 'default' => get_default_comment_status(Entities\Collection::get_post_type()), 'enum' => ['open', 'closed'], 'validation' => v::optional(v::stringType()->in(['open', 'closed']))]]` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-items.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php), [11行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php#L11-L261)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*IDまたはWP_Queryの引数に基づいて、アイテムを取得します。*

投稿として保存します。WP_Queryのドキュメントを確認してください。
$argsで指定できるすべての引数は、WP_Queryのドキュメントを参照してください（@see <https://developer.wordpress.org/reference/classes/wp_query/>）。
nameやdescriptionなどの対応付けられたプロパティも引数にでき、適切なWP_Queryの引数に変換されます。

$argsに数値を渡すと、\Tainacan\Entities\Itemオブジェクトを返します。ただし、投稿が見つからない、またはエンティティの投稿タイプに一致しない場合は、空の配列を返します。

第2引数は、アイテムの取得元のコレクションを指定します。コレクションID、オブジェクト、IDの配列、コレクションオブジェクトの配列を渡せます。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | WP_Queryの引数、またはintの$args（itemのID）
`'items'` |  |

ソース：[class-tainacan-items.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php), [335行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php#L335-L474)

---------------------------------
<br>

## `tainacan_extract_document_content` <!-- {docsify-ignore} -->

*アイテムのドキュメント本文の抽出処理を変更します。*

null以外の値を返すと、Tainacanの既定のPDF添付ファイルの抽出処理を省略します。
- string：抽出したテキストです。空の文字列も使えます。
- false：抽出に失敗しました。RESTは一般的なエラーメッセージを使います。
- \WP_Error：抽出に失敗しました。RESTは、そのエラーメッセージを使います。

既定の抽出処理を使う場合は、nullを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`null` |  |
`$item` | `\Tainacan\Entities\Item` | アイテムです。
`$context` | `mixed` | 任意の状況情報です。例：\WP_REST_Request。

ソース：[class-tainacan-items.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php), [751行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php#L751-L765)

---------------------------------
<br>

## `tainacan_item_supports_document_content_extraction` <!-- {docsify-ignore} -->

*アイテムのドキュメント本文の抽出が利用できるかを変更します。*

プラグインは、次で扱うドキュメントタイプに対してtrueを返せます。
`tainacan_extract_document_content` （例：URLのドキュメント）。


引数 | 型 | 説明
-------- | ---- | -----------
`$supports` | `bool` | Tainacanの既定の抽出処理に対応するかどうかです。
`$item` | `\Tainacan\Entities\Item` | アイテムです。

ソース：[class-tainacan-items.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php), [788行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php#L788-L797)

---------------------------------
<br>

## `tainacan-get-thumbnail-id-from-document` <!-- {docsify-ignore} -->

*ドキュメントからサムネイルを取得するためのフックです。*


引数 | 型 | 説明
-------- | ---- | -----------
`null` |  |
`$item` |  |

ソース：[class-tainacan-items.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php), [886行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php#L886-L889)

---------------------------------
<br>

## `tainacan_add_related_item` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$item_arr` |  |

ソース：[class-tainacan-items.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php), [1038行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-items.php#L1038-L1038)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*Tainacanのログを管理するリポジトリです。*

エンティティの変更を含め、Tainacan内の変更と操作を追跡する、包括的なログ記録を実装します。


引数 | 型 | 説明
-------- | ---- | -----------
`[
    'title' => ['map' => 'post_title', 'title' => __('Title', 'tainacan'), 'type' => 'string', 'description' => __('The title of the log', 'tainacan'), 'on_error' => __('The title should be a text value and not empty', 'tainacan'), 'validation' => ''],
    'date' => ['map' => 'post_date', 'title' => __('Log date', 'tainacan'), 'type' => 'string', 'description' => __('The moment when the log was registered', 'tainacan')],
    'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The log description', 'tainacan'), 'default' => '', 'validation' => ''],
    'slug' => ['map' => 'post_name', 'title' => __('Slug', 'tainacan'), 'type' => 'string', 'description' => __('The log slug', 'tainacan'), 'validation' => ''],
    'author' => ['map' => 'user_id', 'title' => __('User ID', 'tainacan'), 'type' => 'integer', 'description' => __('Unique identifier', 'tainacan'), 'validation' => ''],
    'item_id' => ['map' => 'meta', 'title' => __('Item ID', 'tainacan'), 'description' => __('Item ID', 'tainacan'), 'type' => 'integer'],
    // 'value'          => [
    // 	'map'         => 'meta',
    // 	'title'       => __( 'Actual value', 'tainacan' ),
    // 	'type'        => 'string',
    // 	'description' => __( 'The actual log value' ),
    // 	'validation'  => ''
    // ],
    // 'log_diffs'      => [ // deprecated
    // 	'map'         => 'meta',
    // 	'title'       => __( 'Log differences', 'tainacan' ),
    // 	'description' => __( 'Differences between old and new versions of object', 'tainacan' ),
    // 	'type'        => 'string',
    // ],
    'collection_id' => ['map' => 'collection_id', 'title' => __('Log collection relationship', 'tainacan'), 'description' => __('The ID of the collection that this log is related to', 'tainacan'), 'type' => 'string'],
    'object_id' => ['map' => 'object_id', 'title' => __('Log item relationship', 'tainacan'), 'description' => __('The ID of the object that this log is related to', 'tainacan'), 'type' => ['string', 'integer']],
    'object_type' => ['map' => 'object_type', 'title' => __('Log item relationship', 'tainacan'), 'description' => __('The type of the object that this log is related to', 'tainacan'), 'type' => 'string'],
    'old_value' => ['map' => 'old_value', 'title' => __('Old value', 'tainacan'), 'description' => __('Value of the field previous to the edition registered by the log.', 'tainacan'), 'type' => 'string'],
    'new_value' => ['map' => 'new_value', 'title' => __('New value', 'tainacan'), 'description' => __('Value of the field after the edition registered by the log.', 'tainacan'), 'type' => 'string'],
    'action' => ['map' => 'action', 'title' => __('Action', 'tainacan'), 'description' => __('Type of action registered by the log.', 'tainacan'), 'type' => 'string'],
]` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L10-L136)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*専用のwp_tainacan_logsテーブルからログを取得します。*

整数を渡すと、そのIDのLogエンティティを1つ返します。見つからなければ、空の配列を返します。

配列を渡す場合は、次のキーに対応します。

絞り込み（WHERE）：
  - int    $item_id       アイテムIDで絞り込みます。
  - int    $user_id       ユーザーIDで絞り込みます。
  - string $collection_id コレクションIDで絞り込みます。リポジトリ全体なら'default'です。
  - string $object_type   オブジェクトのタイプ、つまり完全修飾クラス名で絞り込みます。
  - string $object_id     オブジェクトIDで絞り込みます。
  - string $action        アクションのキーで絞り込みます。例：'create'、'update'、'delete'。
  - string $s             大文字・小文字を区別しないLIKEで、検索語を次の対象と照合します。
                          title、old_value、new_valueの各列です。
  - array  $date_query    日付条件の配列です。各条件には、次を含められます。
                            'after'     (string)：日付の下限（Y-m-dまたはY-m-d H:i:s）。
                            'before'    (string)：日付の上限。
                            'inclusive' (bool)：上下限を含めるかどうかです。既定値はfalseです。

並べ替え（ORDER BY）：
  - string $orderby  並べ替えに使う列です。指定できる値は、ID、date、title、user_id、
                     collection_id、item_id、actionです。既定値は'ID'です。
  - string $order    並べ替え方向です。'ASC'または'DESC'を指定し、既定値は'DESC'です。

ページネーション（LIMIT／OFFSET）：
  - int $posts_per_page  返す行数です。全件なら-1を指定します。既定値は-1です。
  - int $paged           1から始まるページ番号です。posts_per_pageと併用します。既定値は1です。
  - int $offset          行のオフセットです。指定すると、pagedより優先します。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array\|int` | クエリ引数の連想配列、または整数のログIDです。
`'logs'` |  |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [184行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L184-L237)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*指定した条件に一致するログを数えます。*

fetch()と同じ絞り込み引数（item_id、user_id、collection_id、object_type、object_id、action）を受け取りますが、ページネーションと並べ替えは無視します。常に整数を返します。

一般的なページネーションの使い方：
  $total      = $logs->fetch_count( $filters );
  $rows       = $logs->fetch( array_merge( $filters, [ 'posts_per_page' => 20, 'paged' => 2 ] ) );
  $total_pages = ceil( $total / 20 );


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | fetch()が対応するものと同じ絞り込みキーです。
`'logs'` |  |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [271行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L271-L291)

---------------------------------
<br>

## `tainacan-entity-diff` <!-- {docsify-ignore} -->

*リポジトリの2つのエンティティを比較し、insertフックで使うcurrent_diffプロパティを設定します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$diff` |  |
`$unsaved` | `\Tainacan\Entities\Entity` | これから保存する、新しいエンティティです。
`$old` |  |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [667行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L667-L735)

---------------------------------
<br>

## `tainacan-entity-diff` <!-- {docsify-ignore} -->

*Tainacanのログを管理するリポジトリです。*

エンティティの変更を含め、Tainacan内の変更と操作を追跡する、包括的なログ記録を実装します。


引数 | 型 | 説明
-------- | ---- | -----------
`$diff` |  |
`$unsaved` |  |
`$old` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-logs.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-logs.php#L10-L762)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*{@inheritDoc}*


引数 | 型 | 説明
-------- | ---- | -----------
`['name' => ['map' => 'post_title', 'title' => __('Name', 'tainacan'), 'type' => 'string', 'description' => __('Name of the metadata', 'tainacan'), 'on_error' => __('The name should be a text value and not empty', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'slug' => ['map' => 'post_name', 'title' => __('Slug', 'tainacan'), 'type' => 'string', 'description' => __('A unique and sanitized string representation of the metadata', 'tainacan')], 'order' => ['map' => 'menu_order', 'title' => __('Order', 'tainacan'), 'type' => ['string', 'integer'], 'description' => __('Metadata order. This metadata will be used if collections were manually ordered.', 'tainacan'), 'on_error' => __('The menu order should be a numeric value', 'tainacan')], 'parent' => ['map' => 'post_parent', 'title' => __('Parent', 'tainacan'), 'type' => 'integer', 'description' => __('Parent metadata', 'tainacan'), 'default' => 0], 'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The metadatum description. This may provide information on how to fill this metadatum, which will appear inside a tooltip alongside the input label, or below it.', 'tainacan'), 'default' => ''], 'description_bellow_name' => [
    'map' => 'meta',
    'title' => __('Description below name', 'tainacan'),
    'type' => 'string',
    'description' => __('Whether the metadatum description should be displayed below the input label instead of inside a tooltip.', 'tainacan'),
    'on_error' => __('Please set the "Description below name" value as "yes" or "no"', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'enum' => ['yes', 'no'],
    'default' => 'no',
], 'placeholder' => ['map' => 'meta', 'title' => __('Placeholder', 'tainacan'), 'type' => 'string', 'description' => __('The metadatum placeholder. This is a simple message that will appear inside textual input and may indicate to the user what kind of information is expected.', 'tainacan'), 'default' => ''], 'metadata_type' => ['map' => 'meta', 'title' => __('Type', 'tainacan'), 'type' => 'string', 'description' => __('The metadata type class name, such as Tainacan\\Metadata_Types\\Core_Title', 'tainacan'), 'on_error' => __('Metadata type is empty', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'required' => [
    'map' => 'meta',
    'title' => __('Required', 'tainacan'),
    'type' => 'string',
    'description' => __('The metadata is required. All items in this collection must fill this field', 'tainacan'),
    'on_error' => __('The metadata content is invalid', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'enum' => ['yes', 'no'],
    'default' => 'no',
], 'collection_key' => [
    'map' => 'meta',
    'title' => __('Unique value across items', 'tainacan'),
    'type' => 'string',
    'description' => __('Metadata value should be unique accross all items in this collection', 'tainacan'),
    'on_error' => __('You cannot have two items with the same value for this metadatum', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'enum' => ['yes', 'no'],
    'default' => 'no',
], 'multiple' => [
    'map' => 'meta',
    'title' => __('Multiple', 'tainacan'),
    'type' => 'string',
    'description' => __('Allow items to have more than one value for this metadatum', 'tainacan'),
    'on_error' => __('Invalid multiple metadata', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no. It cant be multiple if its collection_key
    'enum' => ['yes', 'no'],
    'default' => 'no',
], 'cardinality' => ['map' => 'meta', 'title' => __('Maximum number of values', 'tainacan'), 'type' => ['string', 'number'], 'description' => __('Limit the amount of possible metadata values', 'tainacan'), 'on_error' => __('This number of multiple metadata is not allowed', 'tainacan')], 'default_value' => ['map' => 'meta', 'title' => __('Default value', 'tainacan'), 'type' => 'string', 'description' => __('The default value for the metadata', 'tainacan')], 'metadata_type_options' => [
    // not showed in form
    'map' => 'meta',
    'title' => __('Metadata type options', 'tainacan'),
    'type' => ['array', 'object'],
    'items' => ['type' => ['array', 'string', 'integer', 'object']],
    'description' => __('Specific options for metadata type', 'tainacan'),
], 'collection_id' => [
    // not showed in form
    'map' => 'meta',
    'title' => __('Collection', 'tainacan'),
    'type' => ['integer', 'string'],
    'description' => __('The collection ID', 'tainacan'),
], 'accept_suggestion' => ['map' => 'meta', 'title' => __('Metadata Value Accepts Suggestions', 'tainacan'), 'type' => 'boolean', 'description' => __('Allow community to suggest different values for the metadata', 'tainacan'), 'default' => false, 'validation' => v::boolType()], 'exposer_mapping' => [
    'map' => 'meta',
    'title' => __('Relationship metadata mapping', 'tainacan'),
    'type' => ['array', 'object', 'string'],
    'items' => ['type' => ['array', 'string', 'integer', 'object']],
    'description' => __('The metadata mapping options. Metadata can be configured to match another type of data distribution.', 'tainacan'),
    'on_error' => __('Invalid Metadata Mapping', 'tainacan'),
    //'validation' =>  v::arrayType(),
    'default' => [],
], 'display' => ['map' => 'meta', 'title' => __('Display', 'tainacan'), 'type' => 'string', 'validation' => v::stringType()->in(['yes', 'no', 'never']), 'enum' => ['yes', 'no', 'never'], 'description' => __('Display by default on listing or do not display or never display.', 'tainacan'), 'default' => 'no'], 'html_formatting' => ['map' => 'meta', 'title' => __('HTML formatting', 'tainacan'), 'type' => 'string', 'validation' => v::stringType()->in(['inline', 'list']), 'enum' => ['inline', 'list'], 'description' => __('How to display multiple values: inline with separators or as a list. Only applies when the metadatum allows multiple values.', 'tainacan'), 'default' => 'inline'], 'allow_advanced_search' => ['map' => 'meta', 'title' => __('Offer on advanced search', 'tainacan'), 'type' => 'string', 'validation' => v::stringType()->in(['yes', 'no', 'default']), 'enum' => ['yes', 'no', 'default'], 'description' => __('Offer this metadata by default on advanced search, offer it but not by default, or never offer it.', 'tainacan'), 'default' => 'yes'], 'semantic_uri' => ['map' => 'meta', 'title' => __('The semantic metadatum description URI', 'tainacan'), 'type' => 'string', 'validation' => v::optional(v::url()), 'description' => __('The semantic metadatum description URI like: ', 'tainacan') . 'https://schema.org/URL', 'default' => ''], 'repository_level' => [
    'map' => 'meta',
    'title' => __('Repository metadata', 'tainacan'),
    'type' => 'string',
    'description' => __('Makes this metadatum a repository level metadatum instead of collection metadatum', 'tainacan'),
    'on_error' => __('Invalid value for repository metadata', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    'enum' => ['yes', 'no'],
    // yes or no. It cant be multiple if its collection_key
    'default' => 'no',
], 'metadata_section_id' => ['map' => 'meta_multi', 'title' => __('Metadata section', 'tainacan'), 'type' => ['integer', 'string', 'array'], 'description' => __('The metadata section ID', 'tainacan'), 'default' => \Tainacan\Entities\Metadata_Section::$default_section_slug]]` |  |

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [42行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L42-L246)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*IDまたはWP_Queryの引数に基づいて、メタデータを取得します。*

投稿として保存します。WP_Queryのドキュメントを確認してください。
$argsで指定できるすべての引数は、WP_Queryのドキュメントを参照してください（@see <https://developer.wordpress.org/reference/classes/wp_query/>）。
nameやdescriptionなどの対応付けられたプロパティも引数にでき、適切なWP_Queryの引数に変換されます。

$argsに数値を渡すと、\Tainacan\Entities\Metadatumオブジェクトを返します。ただし、投稿が見つからない、またはエンティティの投稿タイプに一致しない場合は、空の配列を返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | WP_Queryの引数、またはintの$args（メタデータのID）
`'metadata'` |  |

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [340行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L340-L389)

---------------------------------
<br>

## `tainacan-fetch-all-metadatum-values` <!-- {docsify-ignore} -->

*メタデータの、すべての取り得る値を返します。*

各メタデータは、名前と値を持つラベルです。

'metadata'引数にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返します。それ以外は、すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`null` |  |
`$metadatum` |  |
`$args` | `array\|string` | {<br>    任意。引数の配列または文字列です。<br><br>	@type mixed		 $collection_id				対象のコレクションIDです。全コレクションならnullを指定します。コレクションを指定すると、<br>												そのコレクションのアイテムに付与された値だけを返します。<br><br>    @type int		 $number					返す値の数です。ページネーション用で、既定値は空、つまり無制限です。<br><br>    @type int		 $offset					ページネーション用のオフセットです。既定値は0です。<br><br>    @type array\|bool $items_filter				@see \Tainacan\Repositories\Items::fetch()と同じ形式の配列です。この条件のアイテムで使われる値だけを返します。falseなら、未使用の値もすべて返します。既定値は[]で、全アイテムが対象です。<br><br>    @type array		 $include					結果に含めるIDの配列です。既定値は[]で、指定なしです。<br><br>    @type array		 $search					検索する文字列です。この文字列を含む値だけを返します。既定値は''で、指定なしです。<br><br>    @type array		 $parent_id					タクソノミー型メタデータで使う、取得元の親タームのIDです。既定値は0です。<br><br>    @type bool		 $count_items				各値に該当するアイテム数を含めます。$items_filterも使います。既定値はfalseです。<br><br>    @type string   	 $last_term					Elasticsearchでファセットを計算するとき、最後に返されたタームです。<br><br>}

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [1170行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L1170-L1261)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'>'` |  |

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [1434行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L1434-L1434)

---------------------------------
<br>

## `tainacan-item-get-author-name` <!-- {docsify-ignore} -->

*メタデータの、すべての取り得る値を返します。*

各メタデータは、名前と値を持つラベルです。

'metadata'引数にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返します。それ以外は、すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$name` |  |

ソース：[class-tainacan-metadata.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php), [1170行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-metadata.php#L1170-L1547)

---------------------------------
<br>

## `tainacan-get-map-{$entity}` <!-- {docsify-ignore} -->

*Tainacanのフィルターを管理するリポジトリです。*

コレクションのフィルターの作成を含む、すべてのデータベース操作を扱います。
適切な検証とログ記録を行い、更新、削除、検索を扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`['name' => ['map' => 'post_title', 'title' => __('Name', 'tainacan'), 'type' => 'string', 'description' => __('Name of the filter', 'tainacan'), 'on_error' => __('The filter name should be a text value and not empty', 'tainacan'), 'validation' => v::stringType()->notEmpty()], 'order' => ['map' => 'menu_order', 'title' => __('Order', 'tainacan'), 'type' => ['string', 'integer'], 'description' => __('Filter order. This metadata is used if filters were manually ordered.', 'tainacan'), 'validation' => ''], 'description' => ['map' => 'post_content', 'title' => __('Description', 'tainacan'), 'type' => 'string', 'description' => __('The filter description', 'tainacan'), 'validation' => '', 'default' => ''], 'filter_type_options' => ['map' => 'meta', 'title' => __('Filter type options', 'tainacan'), 'type' => ['array', 'object'], 'items' => ['type' => ['array', 'string', 'integer', 'object']], 'description' => __('The filter type options', 'tainacan'), 'validation' => ''], 'filter_type' => ['map' => 'meta', 'title' => __('Type', 'tainacan'), 'type' => 'string', 'description' => __('The filter type class name, such as filter_type: Tainacan\\Filter_Types\\Checkbox', 'tainacan'), 'validation' => ''], 'initial_display' => ['map' => 'meta', 'title' => __('Initial display', 'tainacan'), 'type' => 'string', 'description' => __('Controls how the filter starts in the faceted search: shown by default, collapsed until the user expands it, or hidden until the user adds it from the "Add filters" control.', 'tainacan'), 'on_error' => __('Please set the "Initial display" value as "default", "collapsed" or "hidden"', 'tainacan'), 'validation' => v::stringType()->in(['default', 'collapsed', 'hidden']), 'enum' => ['default', 'collapsed', 'hidden'], 'default' => 'default'], 'display_in_repository_level_lists' => [
    'map' => 'meta',
    'title' => __('Display in repository level lists', 'tainacan'),
    'type' => 'string',
    'description' => __('With this option enabled, the filter will appear even in repository level items lists, such as the complete items list and the term items list.', 'tainacan'),
    'on_error' => __('Please set the "Display in repository level lists" value as "yes" or "no"', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'enum' => ['yes', 'no'],
    'default' => 'no',
], 'collection_id' => ['map' => 'meta', 'title' => __('Collection', 'tainacan'), 'type' => ['integer', 'string'], 'description' => __('The collection ID', 'tainacan'), 'validation' => ''], 'metadatum_id' => ['map' => 'meta', 'title' => __('Metadata', 'tainacan'), 'type' => 'integer', 'description' => __('Filter metadata', 'tainacan'), 'validation' => ''], 'max_options' => ['map' => 'meta', 'title' => __('Max of options', 'tainacan'), 'type' => ['integer', 'string'], 'description' => __('The maximum number of options to be loaded by default on the filter.', 'tainacan'), 'validation' => '', 'default' => 4], 'placeholder' => ['map' => 'meta', 'title' => __('Placeholder', 'tainacan'), 'type' => 'string', 'description' => __('The filter input placeholder. This is a simple message that will appear inside textual input and may indicate to the user what kind of information is expected.', 'tainacan'), 'default' => ''], 'description_bellow_name' => [
    'map' => 'meta',
    'title' => __('Description below name', 'tainacan'),
    'type' => 'string',
    'description' => __('Whether the filter description should be displayed below the input label instead of inside a tooltip.', 'tainacan'),
    'on_error' => __('Please set the "Description below name" value as "yes" or "no"', 'tainacan'),
    'validation' => v::stringType()->in(['yes', 'no']),
    // yes or no
    'enum' => ['yes', 'no'],
    'default' => 'no',
]]` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-filters.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-filters.php), [10行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-filters.php#L10-L129)

---------------------------------
<br>

## `tainacan-fetch-args` <!-- {docsify-ignore} -->

*IDまたはWP_Queryの引数に基づいて、フィルターを取得します。*

投稿として保存します。WP_Queryのドキュメントを確認してください。
$argsで指定できるすべての引数は、WP_Queryのドキュメントを参照してください（@see <https://developer.wordpress.org/reference/classes/wp_query/>）。
nameやdescriptionなどの対応付けられたプロパティも引数にでき、適切なWP_Queryの引数に変換されます。

$argsに数値を渡すと、\Tainacan\Entities\Filterオブジェクトを返します。ただし、投稿が見つからない、またはエンティティの投稿タイプに一致しない場合は、空の配列を返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | WP_Queryの引数、またはintの$args（フィルターのID）
`'filters'` |  |

ソース：[class-tainacan-filters.php](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-filters.php), [226行](https://github.com/tainacan/tainacan/blob/master/src/classes/repositories/class-tainacan-filters.php#L226-L265)

---------------------------------
<br>

## `tainacan_background_process_query_url` <!-- {docsify-ignore} -->

*バックグラウンド処理の実行要求に使う、クエリURLを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`admin_url('admin-ajax.php')` |  |

ソース：[class-tainacan-async-request.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-async-request.php), [142行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-async-request.php#L142-L147)

---------------------------------
<br>

## `https_local_ssl_verify` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`false` |  |

ソース：[class-tainacan-async-request.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-async-request.php), [188行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-async-request.php#L188-L188)

---------------------------------
<br>

## `tainacan-exporter-step-length-items` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`20` |  |
`$this->get_current_step()` |  |

ソース：[class-tainacan-exporter.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/exporter/class-tainacan-exporter.php), [261行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/exporter/class-tainacan-exporter.php#L261-L261)

---------------------------------
<br>

## `tainacan-the-modified-author` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$last_user->display_name` |  |

ソース：[class-tainacan-exporter-handler-cell.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/exporter/traits/class-tainacan-exporter-handler-cell.php), [110行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/exporter/traits/class-tainacan-exporter-handler-cell.php#L110-L110)

---------------------------------
<br>

## `{$this->identifier}_queue_lock_time` <!-- {docsify-ignore} -->

*処理のロック*

複数のインスタンスが同時に実行されないよう、処理をロックします。
必要に応じて上書きできますが、期間は、time_exceeded()メソッドで定義した値より長くする必要があります。


引数 | 型 | 説明
-------- | ---- | -----------
`$lock_duration` |  |

ソース：[class-tainacan-background-process-base.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php), [295行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php#L295-L307)

---------------------------------
<br>

## `{$this->identifier}_memory_exceeded` <!-- {docsify-ignore} -->

*メモリの超過*

バッチ処理が、WordPressの最大メモリの90%%を超えないようにします。


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |

ソース：[class-tainacan-background-process-base.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php), [415行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php#L415-L432)

---------------------------------
<br>

## `{$this->identifier}_default_time_limit` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`20` |  |

ソース：[class-tainacan-background-process-base.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php), [465行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php#L465-L465)

---------------------------------
<br>

## `{$this->identifier}_time_exceeded` <!-- {docsify-ignore} -->

*時間の超過。*

バッチが、妥当な制限時間を超えないようにします。
共有ホスティングでは、30秒のタイムアウトが一般的です。


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |

ソース：[class-tainacan-background-process-base.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php), [456行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php#L456-L472)

---------------------------------
<br>

## `{$this->identifier}_cron_interval` <!-- {docsify-ignore} -->

*cronによる動作確認を予約します。*


引数 | 型 | 説明
-------- | ---- | -----------
`5` |  |

ソース：[class-tainacan-background-process-base.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php), [486行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php#L486-L494)

---------------------------------
<br>

## `{$this->identifier}_cron_interval` <!-- {docsify-ignore} -->

*cronによる動作確認を予約します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$this->cron_interval` |  |

ソース：[class-tainacan-background-process-base.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php), [486行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php#L486-L497)

---------------------------------
<br>

## `{$this->identifier}_stale_process_timeout` <!-- {docsify-ignore} -->

*停止したままの処理を検出し、整理します。*

停止したままの処理とは、データベース上のステータスが'running'である一方、processed_lastが$stale_process_timeoutの期間内に更新されていないものです。通常は、サーバーがPHPプロセスを終了させた場合、終了処理で捕捉できない致命的エラー、サーバーの異常終了などで起きます。

監視処理は、停止した処理を'errored'にし、ロックを解除します。これにより、cronの動作確認が、キュー内の処理を再実行できます。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->stale_process_timeout` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.4.0` |

ソース：[class-tainacan-background-process-base.php](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php), [600行](https://github.com/tainacan/tainacan/blob/master/src/classes/background-process/class-tainacan-background-process-base.php#L600-L623)

---------------------------------
<br>

## `tainacan_ai_alt_text_generation_available` <!-- {docsify-ignore} -->

*Tainacanの管理画面で、AIによる代替テキスト生成が使えるかを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$available` | `bool` | 代替テキストの生成が使えるかどうかです。

ソース：[class-tainacan-wordpress-ai.php](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-wordpress-ai.php), [62行](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-wordpress-ai.php#L62-L67)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'>'` |  |

ソース：[class-tainacan-elastic-press.php](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press.php), [980行](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press.php#L980-L980)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'>'` |  |

ソース：[class-tainacan-elastic-press.php](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press.php), [1122行](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press.php#L1122-L1122)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'>'` |  |

ソース：[class-tainacan-elastic-press-lte4.php](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press-lte4.php), [756行](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press-lte4.php#L756-L756)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'>'` |  |

ソース：[class-tainacan-elastic-press-lte4.php](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press-lte4.php), [836行](https://github.com/tainacan/tainacan/blob/master/src/classes/integrations/class-tainacan-elastic-press-lte4.php#L836-L836)

---------------------------------
<br>

## `tainacan-exposer-html` <!-- {docsify-ignore} -->

*{@inheritDoc}*


引数 | 型 | 説明
-------- | ---- | -----------
`$html` |  |

ソース：[class-tainacan-html.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-html.php), [23行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-html.php#L23-L85)

---------------------------------
<br>

## `tainacan-exposer-numeric-item-prefix` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`__('item', 'tainacan') . '-'` |  |
`get_class($this)` |  |

ソース：[class-tainacan-html.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-html.php), [102行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-html.php#L102-L102)

---------------------------------
<br>

## `tainacan-exposer-txt` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$txt` |  |

ソース：[class-tainacan-txt.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-txt.php), [25行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-txt.php#L25-L25)

---------------------------------
<br>

## `tainacan-exposer-numeric-item-prefix` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`__('item', 'tainacan') . '-'` |  |
`get_class($this)` |  |

ソース：[class-tainacan-txt.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-txt.php), [39行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-txt.php#L39-L39)

---------------------------------
<br>

## `tainacan-exposer-head` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'<?xml version="1.0" encoding="UTF-8"?>
			<oai_dc:dc 
    			xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/" 
    			xmlns:dc="http://purl.org/dc/elements/1.1/" 
    			xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    			xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/ 
    			http://www.openarchives.org/OAI/2.0/oai_dc.xsd">
			</oai_dc:dc>'` |  |

ソース：[class-tainacan-oai-pmh.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-oai-pmh.php), [25行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-oai-pmh.php#L25-L33)

---------------------------------
<br>

## `tainacan-oai-pmh-namespace` <!-- {docsify-ignore} -->

*{@inheritDoc}*


引数 | 型 | 説明
-------- | ---- | -----------
`\Tainacan\Exposers\Mappers\Dublin_Core::XML_DC_NAMESPACE` |  |

ソース：[class-tainacan-oai-pmh.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-oai-pmh.php), [18行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-oai-pmh.php#L18-L34)

---------------------------------
<br>

## `tainacan-oai-pmh-root` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$xml` |  |

ソース：[class-tainacan-oai-pmh.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-oai-pmh.php), [35行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-oai-pmh.php#L35-L35)

---------------------------------
<br>

## `tainacan-exposer-numeric-item-prefix` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`__('item', 'tainacan') . '-'` |  |
`get_class($this)` |  |

ソース：[class-tainacan-xml.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-xml.php), [59行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-xml.php#L59-L59)

---------------------------------
<br>

## `tainacan-exporser-type-mappers` <!-- {docsify-ignore} -->

*このタイプが対応するマッパーの一覧を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$this->mappers` |  |
`$this` |  |

ソース：[class-tainacan-exposer.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-exposer.php), [83行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-exposer.php#L83-L88)

---------------------------------
<br>

## `tainacan-exposer-jsonld` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$jsonld` |  |

ソース：[class-tainacan-json-ld.php](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-json-ld.php), [47行](https://github.com/tainacan/tainacan/blob/master/src/classes/exposers/class-tainacan-json-ld.php#L47-L47)

---------------------------------
<br>

## `tainacan-oai-permission` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`true` |  |
`$request` | `\WP_REST_Request` |

ソース：[class-tainacan-rest-oaipmh-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php), [65行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php#L65-L73)

---------------------------------
<br>

## `tainacan-oai-pre-dispatch` <!-- {docsify-ignore} -->

*プラグインが、キャッシュ済みドキュメントの提供や、利用回数の制限による拒否などで、通常のレスポンス処理を省略できます。空でない文字列を返すと、XMLレスポンスの本文全体として扱います。*


引数 | 型 | 説明
-------- | ---- | -----------
`null` |  |
`$verb` | `string` | リクエストされた動詞です。
`$params` | `array` | リクエストのパラメーターです。

ソース：[class-tainacan-rest-oaipmh-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php), [102行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php#L102-L111)

---------------------------------
<br>

## `tainacan-oai-token-valid` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`DAY_IN_SECONDS` |  |

ソース：[class-tainacan-rest-oaipmh-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php), [142行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php#L142-L188)

---------------------------------
<br>

## `tainacan-oai-token-valid` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`DAY_IN_SECONDS` |  |

ソース：[class-tainacan-rest-oaipmh-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php), [280行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php#L280-L327)

---------------------------------
<br>

## `tainacan-oai-maxrecords` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$default` |  |

ソース：[class-tainacan-rest-oaipmh-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php), [452行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-oaipmh-controller.php#L452-L452)

---------------------------------
<br>

## `tainacan-api-response-filter-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-filters-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-filters-controller.php), [380行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-filters-controller.php#L380-L387)

---------------------------------
<br>

## `tainacan-rest-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$prepared_item` |  |
`$request` |  |

ソース：[class-tainacan-rest-item-metadata-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-item-metadata-controller.php), [191行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-item-metadata-controller.php#L191-L191)

---------------------------------
<br>

## `tainacan-rest-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$prepared_item` |  |
`$request` |  |

ソース：[class-tainacan-rest-item-metadata-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-item-metadata-controller.php), [217行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-item-metadata-controller.php#L217-L217)

---------------------------------
<br>

## `tainacan-api-response-collection-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-collections-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-collections-controller.php), [428行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-collections-controller.php#L428-L435)

---------------------------------
<br>

## `tainacan-api-response-metadatum-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-metadata-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-controller.php), [365行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-controller.php#L365-L372)

---------------------------------
<br>

## `tainacan-api-response-metadatum-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-metadata-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-controller.php), [381行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-controller.php#L381-L388)

---------------------------------
<br>

## `tainacan-api-response-item-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [281行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L281-L288)

---------------------------------
<br>

## `tainacan-api-items-prepare-for-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$item_arr` |  |
`$item` | `mixed` |
`$request` | `\WP_REST_Request` |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [272行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L272-L378)

---------------------------------
<br>

## `tainacan-rest-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$response` |  |
`$request` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [405行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L405-L405)

---------------------------------
<br>

## `the_content` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$post->post_content` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [454行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L454-L454)

---------------------------------
<br>

## `tainacan-rest-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$attachments` |  |
`$request` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [470行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L470-L470)

---------------------------------
<br>

## `tainacan-item-get-author-name` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$name` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [615行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L615-L615)

---------------------------------
<br>

## `{$filter_name}` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`array('filter' => $f, 'metadatum' => $m, 'arg_type' => $arg_type, 'value' => $meta_value, 'label' => $meta_label, 'compare' => isset($meta['compare']) ? $meta['compare'] : '=', 'type' => $meta_type)` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [479行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L479-L639)

---------------------------------
<br>

## `tainacan-api-get-items-alternate` <!-- {docsify-ignore} -->

*プラグインが、処理を置き換えられるようにします。*

\WP_REST_Responseを返すと、メソッドはそれを返し、残りのスクリプトを実行しません。


引数 | 型 | 説明
-------- | ---- | -----------
`false` |  |
`$request` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [675行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L675-L680)

---------------------------------
<br>

## `tainacan-api-items-filters-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` | `\WP_REST_Request` |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [656行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L656-L730)

---------------------------------
<br>

## `tainacan-api-items-filters-arguments-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$filters_args` |  |
`$args` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [656行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L656-L731)

---------------------------------
<br>

## `tainacan-api-items-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$response` |  |
`$request` | `\WP_REST_Request` |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [656行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L656-L796)

---------------------------------
<br>

## `tainacan-submission-item-data` <!-- {docsify-ignore} -->

*Tainacanのアイテムを管理するREST APIコントローラーです。*

コレクション内のアイテムの作成、更新、削除、検索を含む、アイテム操作のすべてのREST APIエンドポイントを扱います。


引数 | 型 | 説明
-------- | ---- | -----------
`$item` |  |
`$metadata` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [11行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L11-L1346)

---------------------------------
<br>

## `tainacan-default-search-sentence` <!-- {docsify-ignore} -->

*アイテム検索リクエストのsentenceクエリ変数の既定値です。*


引数 | 型 | 説明
-------- | ---- | -----------
`!$search_each_word_by_default` |  |

ソース：[class-tainacan-rest-items-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php), [1707行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-items-controller.php#L1707-L1717)

---------------------------------
<br>

## `tainacan-api-response-term-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにterm_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-terms-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-terms-controller.php), [623行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-terms-controller.php#L623-L630)

---------------------------------
<br>

## `tainacan-api-role-prepare-for-response` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |
`$request` | `\WP_REST_Request` |

ソース：[class-tainacan-rest-roles-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-roles-controller.php), [390行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-roles-controller.php#L390-L406)

---------------------------------
<br>

## `tainacan-api-response-taxonomy-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-taxonomies-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-taxonomies-controller.php), [194行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-taxonomies-controller.php#L194-L201)

---------------------------------
<br>

## `tainacan-api-response-metadata-section-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-metadata-sections-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-sections-controller.php), [204行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-sections-controller.php#L204-L211)

---------------------------------
<br>

## `tainacan-api-response-metadatum-meta` <!-- {docsify-ignore} -->

*このフィルターで、APIレスポンスにpost_metaを追加します。
$requestオブジェクトで、リクエストの状況や、ほかの変数を取得します。たとえば、contextがeditの場合に、メタデータを追加するかどうかを判断できます。*

データを公開する前に、必要な権限確認も必ず行ってください。


引数 | 型 | 説明
-------- | ---- | -----------
`[]` |  |
`$request` |  |

ソース：[class-tainacan-rest-metadata-sections-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-sections-controller.php), [257行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/endpoints/class-tainacan-rest-metadata-sections-controller.php#L257-L264)

---------------------------------
<br>

## `tainacan-api-prepare-items-args` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$args` |  |
`$request` | `mixed` |

ソース：[class-tainacan-rest-controller.php](https://github.com/tainacan/tainacan/blob/master/src/classes/api/class-tainacan-rest-controller.php), [88行](https://github.com/tainacan/tainacan/blob/master/src/classes/api/class-tainacan-rest-controller.php#L88-L188)

---------------------------------
<br>

## `tainacan-get-mapper-from-request` <!-- {docsify-ignore} -->

*マッパーが存在するかを確認します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return_mapper` |  |
`$request` | `\WP_REST_Request` |

ソース：[class-tainacan-mappers-handler.php](https://github.com/tainacan/tainacan/blob/master/src/classes/mappers/class-tainacan-mappers-handler.php), [185行](https://github.com/tainacan/tainacan/blob/master/src/classes/mappers/class-tainacan-mappers-handler.php#L185-L211)

---------------------------------
<br>

## `tainacan-collection-to-string` <!-- {docsify-ignore} -->

*Tainacanのコレクションエンティティを表します。*

コレクションはTainacanの主要な整理単位で、アイテムと、それに関連するメタデータ、フィルター、表示設定を含みます。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_name()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-collection.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php#L7-L95)

---------------------------------
<br>

## `tainacan-collection-to-array` <!-- {docsify-ignore} -->

*Tainacanのコレクションエンティティを表します。*

コレクションはTainacanの主要な整理単位で、アイテムと、それに関連するメタデータ、フィルター、表示設定を含みます。


引数 | 型 | 説明
-------- | ---- | -----------
`$array_collection` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-collection.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php#L7-L108)

---------------------------------
<br>

## `tainacan-collection-get-attachments` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$attachments` |  |
`$exclude` | `null` |
`$this` |  |

ソース：[class-tainacan-collection.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php), [232行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php#L232-L255)

---------------------------------
<br>

## `tainacan-collection-get-author-name` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$name` |  |
`$this` |  |

ソース：[class-tainacan-collection.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php), [258行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php#L258-L263)

---------------------------------
<br>

## `tainacan-collection-get-thumbnail` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$thumbs` |  |
`$this` |  |

ソース：[class-tainacan-collection.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php), [266行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php#L266-L279)

---------------------------------
<br>

## `tainacan-collection-get-header-image` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$header_image` |  |
`$this` |  |

ソース：[class-tainacan-collection.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php), [282行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php#L282-L287)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private', 'pending']` |  |

ソース：[class-tainacan-collection.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php), [1243行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-collection.php#L1243-L1248)

---------------------------------
<br>

## `tainacan-term-to-string` <!-- {docsify-ignore} -->

*Tainacanのタームエンティティを表します。*

タームは、タクソノミー内の個々の項目で、アイテムを整理するための特定のカテゴリーや分類を表します。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_name()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-term.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php#L7-L63)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'>'` |  |

ソース：[class-tainacan-term.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php), [71行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php#L71-L71)

---------------------------------
<br>

## `tainacan-term-to-array` <!-- {docsify-ignore} -->

*Tainacanのタームエンティティを表します。*

タームは、タクソノミー内の個々の項目で、アイテムを整理するための特定のカテゴリーや分類を表します。


引数 | 型 | 説明
-------- | ---- | -----------
`$term_array` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-term.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php#L7-L85)

---------------------------------
<br>

## `tainacan-term-get-thumbnail` <!-- {docsify-ignore} -->

*サムネイルを取得します。*

各サイズは、次が返す形式の配列で表します。


引数 | 型 | 説明
-------- | ---- | -----------
`$thumbs` |  |
`$this` |  |

ソース：[class-tainacan-term.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php), [182行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php#L182-L203)

---------------------------------
<br>

## `tainacan-term-to-html` <!-- {docsify-ignore} -->

*Tainacanのタームエンティティを表します。*

タームは、タクソノミー内の個々の項目で、アイテムを整理するための特定のカテゴリーや分類を表します。


引数 | 型 | 説明
-------- | ---- | -----------
`$return` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-term.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-term.php#L7-L331)

---------------------------------
<br>

## `tainacan-item-to-string` <!-- {docsify-ignore} -->

*Tainacanのアイテムエンティティを表します。*

アイテムは、Tainacanの主要なコンテンツエンティティで、コレクション内のメタデータ値、添付ファイル、関係を含みます。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_title()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L7-L57)

---------------------------------
<br>

## `tainacan-item-to-array` <!-- {docsify-ignore} -->

*Tainacanのアイテムエンティティを表します。*

アイテムは、Tainacanの主要なコンテンツエンティティで、コレクション内のメタデータ値、添付ファイル、関係を含みます。


引数 | 型 | 説明
-------- | ---- | -----------
`$array_item` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L7-L69)

---------------------------------
<br>

## `tainacan-item-get-attachments` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$attachments` |  |
`$exclude` | `null` |
`$this` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [86行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L86-L114)

---------------------------------
<br>

## `tainacan-item-get-author-name` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$name` |  |
`$this` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [119行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L119-L124)

---------------------------------
<br>

## `tainacan-item-get-author-login` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$name` |  |
`$this` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [127行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L127-L132)

---------------------------------
<br>

## `tainacan-item-get-thumbnail` <!-- {docsify-ignore} -->

*サムネイルのファイル一覧を取得します。*

各サイズは、次が返す形式の配列で表します。


引数 | 型 | 説明
-------- | ---- | -----------
`$thumbs` |  |
`$this` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [135行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L135-L156)

---------------------------------
<br>

## `comments_open` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$comment_status == 'open'` |  |
`$this->get_id()` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [344行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L344-L344)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private', 'pending']` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [517行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L517-L522)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private', 'pending']` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [579行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L579-L584)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-filter-args` <!-- {docsify-ignore} -->

*get_item_metadatum_as_html関数に渡す引数を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | 関数に渡す引数です。
`$item_metadatum` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [846行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L846-L851)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L873)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before--type-{$metadata_type}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L874)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before--id-{$metadatum_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L875)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before--index-{$metadatum_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L877)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before-title` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_title_before` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L886)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after-title` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_title_after` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L888)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before-value` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_value_before` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L893)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after-value` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_value_after` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L895)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after--index-{$metadatum_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L902)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after--id-{$metadatum_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L906)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after--type-{$metadata_type}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L907)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after` <!-- {docsify-ignore} -->

*1つのアイテムメタデータを、出力用のHTML文字列として返します。*

各メタデータは、名前と値を持つラベルです。

この関数は、$item_metadatumオブジェクトを想定しています。より一般的な方法は、get_metadata_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$item_metadatum` | `object` | アイテムメタデータのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [795行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L795-L908)

---------------------------------
<br>

## `tainacan-item-get-document-as-html` <!-- {docsify-ignore} -->

*ドキュメントをHTMLとして取得します。テキスト、リンク、iframe、画像、音声などを扱います。*

..


引数 | 型 | 説明
-------- | ---- | -----------
`wp_kses($output, wp_kses_allowed_html('tainacan_content'))` |  |
`$img_size` |  |
`$this` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [918行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L918-L965)

---------------------------------
<br>

## `tainacan-item-get-attachment-as-html` <!-- {docsify-ignore} -->

*添付ファイルをHTMLとして取得します。iframe、画像、音声などを扱います。*

..


引数 | 型 | 説明
-------- | ---- | -----------
`wp_kses($output, wp_kses_allowed_html('tainacan_content'))` |  |
`$img_size` |  |
`$this` |  |

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [968行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L968-L996)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-filter-args` <!-- {docsify-ignore} -->

*get_metadata_section_as_html関数に渡す引数を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | 関数に渡す引数です。
`$metadata_section` | `object` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1288行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1288-L1293)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1311)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before--id-{$section_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1312)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before--index-{$section_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1314)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-name` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_name` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1329)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-name--id-{$section_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_name` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1330)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-name--index-{$section_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_name` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1332)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-name` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_name` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1339)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-name--id-{$section_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_name` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1340)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-name--index-{$section_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_name` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1342)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-metadata-list` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_metadata_list` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1364)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-metadata-list--id-{$section_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_metadata_list` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1365)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-metadata-list--index-{$section_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_metadata_list` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1367)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-metadata-list` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_metadata_list` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1400)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-metadata-list--id-{$section_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_metadata_list` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1401)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-metadata-list--index-{$section_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_metadata_list` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1403)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after--index-{$section_index}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1414)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after--id-{$section_id}` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1416)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after` <!-- {docsify-ignore} -->

*1つのアイテムメタデータセクションを、出力用のHTML文字列として返します。*

メタデータセクションは、メタデータの名前と値の一覧を持つラベルです。

この関数は、$metadata_sectionオブジェクトを想定しています。より一般的な方法は、get_metadata_sections_as_html関数を参照してください。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$metadata_section` | `\Tainacan\Entities\Metadata_Section` | メタデータセクションのオブジェクトです。

ソース：[class-tainacan-item.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php), [1213行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item.php#L1213-L1417)

---------------------------------
<br>

## `tainacan-item-metadata-get-multivalue-prefix` <!-- {docsify-ignore} -->

*アイテムメタデータの値をHTMLや文字列で表示するために、複数の値を連結するとき、各値の前に置く文字列を取得します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |
`$this` |  |

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [76行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L76-L95)

---------------------------------
<br>

## `tainacan-item-metadata-get-multivalue-suffix` <!-- {docsify-ignore} -->

*アイテムメタデータの値をHTMLや文字列で表示するために、複数の値を連結するとき、各値の後に置く文字列を取得します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |
`$this` |  |

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [98行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L98-L117)

---------------------------------
<br>

## `tainacan-item-metadata-get-multivalue-separator` <!-- {docsify-ignore} -->

*複数値を持つメタデータをインライン表示するとき、値の間に置くHTMLです。*

既定では、テーマでスタイルを設定するspan.multivalue-separatorを使います。このフィルターは、そのHTMLを受け取り、HTMLを返します。プレーンテキストには、`tainacan-item-metadata-get-multivalue-separator-as-string`を使います。


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |
`$this` |  |

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [120行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L120-L140)

---------------------------------
<br>

## `tainacan-item-metadata-get-multivalue-separator-as-string` <!-- {docsify-ignore} -->

*複数値を持つメタデータの値の間に置く、プレーンテキストです。*

HTMLの区切り文字からタグを取り除いて読み取ります。取り除いた結果に何も残らない場合は、" | "を使います。このフィルターで、その値を置き換えることができ、返された値はそのまま保持されます。


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |
`$this` |  |

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [157行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L157-L170)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-html` <!-- {docsify-ignore} -->

*アイテムメタデータの値のHTML表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | アイテムメタデータの値のHTML文字列です。
`$this` | `\Tainacan\Entities\Item_Metadata_Entity` | アイテムメタデータのエンティティです。

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [209行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L209-L217)

---------------------------------
<br>

## `tainacan-item-metadata-get-value-as-string` <!-- {docsify-ignore} -->

*アイテムメタデータの値の文字列表現を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$return` | `string` | アイテムメタデータの値の文字列です。
`$this` | `\Tainacan\Entities\Item_Metadata_Entity` | アイテムメタデータのエンティティです。

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [249行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L249-L257)

---------------------------------
<br>

## `tainacan-item-metadata-to-array` <!-- {docsify-ignore} -->

*オブジェクトを配列に変換します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$as_array` |  |
`$this` |  |

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [379行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L379-L407)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$validation_statuses` |  |

ソース：[class-tainacan-item-metadata-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php), [639行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-item-metadata-entity.php#L639-L639)

---------------------------------
<br>

## `tainacan-entity-get-property` <!-- {docsify-ignore} -->

*対応付けられたプロパティの値を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |
`$prop` | `string` | プロパティのIDです。
`$this` |  |

ソース：[class-tainacan-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php), [189行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php#L189-L203)

---------------------------------
<br>

## `tainacan-entity-set-property` <!-- {docsify-ignore} -->

*対応付けられたプロパティの値を設定します。*

protectedメソッドです。プロパティ名を動的に使ってエンティティの値を設定するには、set()メソッドを使います。


引数 | 型 | 説明
-------- | ---- | -----------
`$value` | `mixed` | 設定する値です。
`$prop` | `string` | プロパティのIDです。
`$this` |  |

ソース：[class-tainacan-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php), [206行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php#L206-L217)

---------------------------------
<br>

## `tainacan-set-post-status` <!-- {docsify-ignore} -->

*エンティティのステータスを設定します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$value` | `string` |

ソース：[class-tainacan-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php), [256行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php#L256-L261)

---------------------------------
<br>

## `tainacan-get-post-status` <!-- {docsify-ignore} -->

*すべてのTainacanエンティティの、抽象基底クラスです。*

検証、エラー処理、WordPressの投稿タイプとの連携など、すべてのTainacanエンティティに共通する機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php#L7-L350)

---------------------------------
<br>

## `{$hook_prefix}-to-array` <!-- {docsify-ignore} -->

*すべてのTainacanエンティティの、抽象基底クラスです。*

検証、エラー処理、WordPressの投稿タイプとの連携など、すべてのTainacanエンティティに共通する機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$attributes` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-entity.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-entity.php#L7-L410)

---------------------------------
<br>

## `tainacan-metadata-section-to-string` <!-- {docsify-ignore} -->

*Tainacanのメタデータセクションエンティティを表します。*

メタデータセクションは、コレクション内のメタデータフィールドを論理的なグループに分け、操作画面と整理方法を改善します。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_name()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-metadata-section.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-metadata-section.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-metadata-section.php#L7-L40)

---------------------------------
<br>

## `tainacan-log-to-string` <!-- {docsify-ignore} -->

*Tainacanのログエンティティを表します。*

ログは、Tainacan内の変更と操作を追跡し、エンティティの変更とシステムの動作の監査記録を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_title()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-log.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-log.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-log.php#L7-L49)

---------------------------------
<br>

## `tainacan-log-to-array` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$array_log` |  |
`$this` |  |

ソース：[class-tainacan-log.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-log.php), [52行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-log.php#L52-L60)

---------------------------------
<br>

## `tainacan-log-set-title` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$value` |  |

ソース：[class-tainacan-log.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-log.php), [186行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-log.php#L186-L186)

---------------------------------
<br>

## `tainacan-metadatum-to-string` <!-- {docsify-ignore} -->

*Tainacanのメタデータエンティティを表します。*

コレクション内のアイテムメタデータの構造と検証ルールを指定する、メタデータ定義です。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_name()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-metadatum.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-metadatum.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-metadatum.php#L7-L60)

---------------------------------
<br>

## `tainacan-taxonomy-to-string` <!-- {docsify-ignore} -->

*Tainacanのタクソノミーエンティティを表します。*

タクソノミーは、Tainacanのコレクション内のアイテムを整理・分類する、階層的な分類体系を定義します。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_name()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-taxonomy.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-taxonomy.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-taxonomy.php#L7-L54)

---------------------------------
<br>

## `tainacan-status-require-validation` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`['publish', 'future', 'private', 'pending']` |  |

ソース：[class-tainacan-taxonomy.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-taxonomy.php), [264行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-taxonomy.php#L264-L269)

---------------------------------
<br>

## `tainacan-filter-to-string` <!-- {docsify-ignore} -->

*Tainacanのフィルターエンティティを表します。*

フィルターは、コレクションの検索・絞り込み機能を定義し、ユーザーがメタデータの条件でアイテムの結果を絞り込めるようにします。


引数 | 型 | 説明
-------- | ---- | -----------
`$this->get_name()` |  |
`$this` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-filter.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-filter.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-filter.php#L7-L42)

---------------------------------
<br>

## `tainacan-filter-to-array` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$filter_array` |  |
`$this` |  |

ソース：[class-tainacan-filter.php](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-filter.php), [45行](https://github.com/tainacan/tainacan/blob/master/src/classes/entities/class-tainacan-filter.php#L45-L69)

---------------------------------
<br>

## `tainacan-enable-image-blurhash` <!-- {docsify-ignore} -->

*BlurHashのプレースホルダーを生成・デコードするかを変更します。*

TAINACAN_DISABLE_BLURHASHがtrueの場合は、無視します。


引数 | 型 | 説明
-------- | ---- | -----------
`true` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.4` |

ソース：[class-tainacan-media.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php), [90行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php#L90-L99)

---------------------------------
<br>

## `tainacan_sanitize_document_content_index` <!-- {docsify-ignore} -->

*自動抽出後の整形・無害化済みドキュメント本文の索引テキストを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$content` | `string` | 無害化済みの内容です。

ソース：[class-tainacan-media.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php), [180行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php#L180-L185)

---------------------------------
<br>

## `tainacan-extract-pdf-cover` <!-- {docsify-ignore} -->

*PDFファイルの最初のページから、画像を抽出します。*


引数 | 型 | 説明
-------- | ---- | -----------
`null` |  |
`$filepath` | `string` | サーバー内のPDFファイルのパスです。

ソース：[class-tainacan-media.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php), [528行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php#L528-L535)

---------------------------------
<br>

## `tainacan-index-pdf` <!-- {docsify-ignore} -->

*PDFファイルから、テキストを抽出します。*


引数 | 型 | 説明
-------- | ---- | -----------
`null` |  |
`$file` | `string` | PDFファイルへの絶対パスです。
`$item_id` | `int\|null` | フィルター用の、任意のアイテムIDです。

ソース：[class-tainacan-media.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php), [648行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php#L648-L666)

---------------------------------
<br>

## `tainacan-default-image-blurhash` <!-- {docsify-ignore} -->

*Tainacanのメディア機能を扱います。*

独自の画像サイズ、添付ファイルのページ、本文の索引作成など、画像・添付ファイル・メディア関連の機能を管理するメソッドを提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`"V4P?:h00Rj~qM{of%MRjWBRjD%%MRjayofj[%M-;RjRj"` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`0.1.0` |

ソース：[class-tainacan-media.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php), [7行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-media.php#L7-L898)

---------------------------------
<br>

## `tainacan_pdf_extracted_text_is_usable` <!-- {docsify-ignore} -->

*抽出したPDFテキストを、保存や検索に使えるかどうかです。*


引数 | 型 | 説明
-------- | ---- | -----------
`$passes` |  |
`$text` | `string` | 抽出したテキストです。

ソース：[class-tainacan-pdf-extracted-text-quality.php](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-pdf-extracted-text-quality.php), [22行](https://github.com/tainacan/tainacan/blob/master/src/classes/media-helper/class-tainacan-pdf-extracted-text-quality.php#L22-L45)

---------------------------------
<br>

## `tainacan-default-search-sentence` <!-- {docsify-ignore} -->

*明示的に指定しない場合の、sentenceクエリ変数の既定値です。*


引数 | 型 | 説明
-------- | ---- | -----------
`!$search_each_word_by_default` |  |

ソース：[class-tainacan-search-engine.php](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-search-engine.php), [464行](https://github.com/tainacan/tainacan/blob/master/src/classes/class-tainacan-search-engine.php#L464-L474)

---------------------------------
<br>

## `tainacan-get-the-document` <!-- {docsify-ignore} -->

*ループ内で使います。*

アイテムのドキュメントを、出力用のHTML文字列として返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$item->get_document_as_html($img_size)` |  |
`$item` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [86行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L86-L104)

---------------------------------
<br>

## `tainacan_get_the_document_raw` <!-- {docsify-ignore} -->

*ループ内で使います。*

アイテムのドキュメントを、元の形式で返します。添付ファイルならID、URLやテキストなら文字列です。


引数 | 型 | 説明
-------- | ---- | -----------
`$item->get_document($item_id)` |  |
`$item` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [107行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L107-L123)

---------------------------------
<br>

## `tainacan_get_the_item_document_url` <!-- {docsify-ignore} -->

*ループ内で使います。*

アイテムのドキュメントのダウンロードURLを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$item->get_document_download_url()` |  |
`$item` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [126行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L126-L142)

---------------------------------
<br>

## `tainacan_get_the_document_type` <!-- {docsify-ignore} -->

*ループ内で使います。*

アイテムのドキュメントタイプを返します。例：'attachment'、'url'、'text'。


引数 | 型 | 説明
-------- | ---- | -----------
`$item->get_document_type()` |  |
`$item` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [145行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L145-L161)

---------------------------------
<br>

## `tainacan_get_the_document_mimetype` <!-- {docsify-ignore} -->

*ループ内で使います。*

アイテムのドキュメントのMIMEタイプを返します。添付ファイルなら、'image/jpeg'や'application/pdf'などのファイルのMIMEタイプです。URLやテキストなら、ドキュメントタイプそのものです。


引数 | 型 | 説明
-------- | ---- | -----------
`$mimetype ? $mimetype : ''` |  |
`$item` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [164行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L164-L183)

---------------------------------
<br>

## `tainacan_get_the_item_document_download_link` <!-- {docsify-ignore} -->

*アイテムのドキュメントのダウンロードリンクのHTMLを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$html` | `string` | ダウンロードリンクのHTML、または空の文字列です。
`$item` | `\Tainacan\Entities\Item` | アイテムのオブジェクトです。
`$link` | `string\|false` | ドキュメントのダウンロードURLです。

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [219行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L219-L226)

---------------------------------
<br>

## `tainacan_get_the_item_attachment_download_link` <!-- {docsify-ignore} -->

*アイテムの添付ファイルのダウンロードリンクのHTMLを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$html` | `string` | ダウンロードリンクのHTML、または空の文字列です。
`$attachment_id` | `int` | 添付ファイルのIDです。
`$link` | `string\|false` | 添付ファイルのURLです。

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [277行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L277-L284)

---------------------------------
<br>

## `tainacan_get_the_media_item_expand_control` <!-- {docsify-ignore} -->

*アイテムギャラリーの拡大操作のHTMLを変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$html` | `string` | 拡大操作のHTMLです。

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [320行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L320-L325)

---------------------------------
<br>

## `tainacan_get_the_media_item_actions` <!-- {docsify-ignore} -->

*スライドの操作行内のHTMLを変更します。*

拡大とダウンロードが空でも実行するため、追加の操作部分によって行を作成できます。ラッパーの`.tainacan-media-item-actions`は、結果が空でなければ、このフィルターの後に追加します。


引数 | 型 | 説明
-------- | ---- | -----------
`$inner` |  |
`$args` | `array` | {<br>    @type string $expand_html    拡大操作のHTML、または空です。<br>    @type string $download_html  ダウンロード操作のHTML、または空です。<br>    @type int    $item_id        このスライドが属するアイテムのIDです。<br>    @type int    $attachment_id WordPressの添付ファイルID、または0です。<br>    @type string $media_source   'document'または'attachment'です。<br>    @type string $media_type     MIMEタイプまたはメディアタイプの文字列です。<br>}

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [363行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L363-L380)

---------------------------------
<br>

## `tainacan-get-collection-name` <!-- {docsify-ignore} -->

*コレクションのアーカイブや個別アイテムのページで、コレクション名を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`''` |  |
`$collection` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [478行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L478-L486)

---------------------------------
<br>

## `tainacan-get-collection-name` <!-- {docsify-ignore} -->

*コレクションのアーカイブや個別アイテムのページで、コレクション名を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`esc_html($name)` |  |
`$collection` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [478行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L478-L489)

---------------------------------
<br>

## `tainacan-get-collection-description` <!-- {docsify-ignore} -->

*コレクションのアーカイブや個別アイテムのページで、クリック可能なリンクを含むコレクションの説明を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`''` |  |
`$collection` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [520行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L520-L528)

---------------------------------
<br>

## `tainacan-get-collection-description` <!-- {docsify-ignore} -->

*コレクションのアーカイブや個別アイテムのページで、クリック可能なリンクを含むコレクションの説明を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`wp_kses_post($description)` |  |
`$collection` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [520行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L520-L535)

---------------------------------
<br>

## `tainacan-get-collection-url` <!-- {docsify-ignore} -->

*コレクションのアーカイブや個別アイテムのページで、コレクションのURLリンクを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`''` |  |
`$collection` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [992行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L992-L1000)

---------------------------------
<br>

## `tainacan-get-collection-url` <!-- {docsify-ignore} -->

*コレクションのアーカイブや個別アイテムのページで、コレクションのURLリンクを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`esc_url($url)` |  |
`$collection` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [992行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L992-L1003)

---------------------------------
<br>

## `tainacan-get-term-name` <!-- {docsify-ignore} -->

*タクソノミーのアーカイブで、ターム名を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`''` |  |
`$term` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1131行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1131-L1139)

---------------------------------
<br>

## `tainacan-get-term-name` <!-- {docsify-ignore} -->

*タクソノミーのアーカイブで、ターム名を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`esc_html($name)` |  |
`$term` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1131行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1131-L1142)

---------------------------------
<br>

## `tainacan-get-term-description` <!-- {docsify-ignore} -->

*タクソノミーのアーカイブで、タームの説明を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`''` |  |
`$term` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1159行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1159-L1167)

---------------------------------
<br>

## `tainacan-get-term-description` <!-- {docsify-ignore} -->

*タクソノミーのアーカイブで、タームの説明を返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`wp_kses_post($description)` |  |
`$term` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1159行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1159-L1174)

---------------------------------
<br>

## `tainacan-get-the-attachments` <!-- {docsify-ignore} -->

*ループ内で使います。*

現在のアイテムの添付ファイル一覧を返します。既定では、ドキュメントとサムネイルを除外します。


引数 | 型 | 説明
-------- | ---- | -----------
`$item->get_attachments($exclude)` |  |
`$item` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1190行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1190-L1206)

---------------------------------
<br>

## `tainacan-get-initials` <!-- {docsify-ignore} -->

*名前から頭文字を取得します。*

既定では、名前を表す大文字2字を返します。最初の名前と最後の名前の、それぞれ最初の1文字です。


引数 | 型 | 説明
-------- | ---- | -----------
`$result` |  |
`$string` | `string` | 頭文字を取り出す名前です。
`$one` | `bool` | 2文字ではなく、最初の1文字だけを返すかどうかです。

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1314行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1314-L1351)

---------------------------------
<br>

## `tainacan-get-the-mime-type-icon` <!-- {docsify-ignore} -->

*空のサムネイルのプレースホルダーの、画像の参照先を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$images_path . $icon_file . $image_size . '.png'` |  |
`$mime_type` |  |
`$image_size` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1436行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1436-L1444)

---------------------------------
<br>

## `tainacan_single_taxonomy_terms_query` <!-- {docsify-ignore} -->

*タクソノミーの個別テンプレートのHTML文字列を描画します。*

タクソノミーのタームのアーカイブとして動作し、CPTのtainacan-taxonomyを使います。

ターム一覧を表示するため、テーマヘルパーのthe_contentフィルターで、CPTの個別ページを置き換える際に使います。


引数 | 型 | 説明
-------- | ---- | -----------
`$terms_query_args` |  |
`$post` | `object` | 元のtainacan-taxonomyの投稿オブジェクトです。$post->IDを含み、tnc_tax_<$post-id>というスラッグのタクソノミーの検索に使えます。

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1705行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1705-L1853)

---------------------------------
<br>

## `tainacan-terms-hierarchy-html-separator` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'>'` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1865行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1865-L1865)

---------------------------------
<br>

## `tainacan_get_single_taxonomy_content` <!-- {docsify-ignore} -->

*タクソノミーの個別テンプレートのHTML文字列を描画します。*

タクソノミーのタームのアーカイブとして動作し、CPTのtainacan-taxonomyを使います。

ターム一覧を表示するため、テーマヘルパーのthe_contentフィルターで、CPTの個別ページを置き換える際に使います。


引数 | 型 | 説明
-------- | ---- | -----------
`['content' => $content, 'total_terms' => $total_terms]` |  |
`$post` | `object` | 元のtainacan-taxonomyの投稿オブジェクトです。$post->IDを含み、tnc_tax_<$post-id>というスラッグのタクソノミーの検索に使えます。

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [1705行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L1705-L2029)

---------------------------------
<br>

## `tainacan_get_taxonomies_orderby` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$html` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [2093行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L2093-L2093)

---------------------------------
<br>

## `tainacan_get_taxonomies_search` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`$html` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [2163行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L2163-L2163)

---------------------------------
<br>

## `tainacan_get_taxonomies_pagination` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`wp_kses_post($html)` |  |

ソース：[template-tags.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php), [2205行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/template-tags.php#L2205-L2205)

---------------------------------
<br>

## `tainacan_single_item_content` <!-- {docsify-ignore} -->

*Tainacanの個別ページの、基本的なコンテンツです。*

独自のtainacan/single-items.phpテンプレートを実装する、テーマ開発者向けの例として使えます。


引数 | 型 | 説明
-------- | ---- | -----------
`$content` |  |
`$item` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [815行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L815-L847)

---------------------------------
<br>

## `tainacan_repository_archive_template_hierarchy` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`['tainacan/archive-repository.php', 'index.php']` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L1054)

---------------------------------
<br>

## `tainacan-default-view-mode-for-themes` <!-- {docsify-ignore} -->

*設定ページで調整できる、既定の表示モードを取得します。*


引数 | 型 | 説明
-------- | ---- | -----------
`get_option('tainacan_option_default_view_mode', 'masonry')` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [1162行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L1162-L1168)

---------------------------------
<br>

## `tainacan-enabled-view-modes-for-themes` <!-- {docsify-ignore} -->

*設定ページで調整できる、有効な表示モードを取得します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$enabled_view_modes` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [1171行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L1171-L1189)

---------------------------------
<br>

## `tainacan-default-order-for-themes` <!-- {docsify-ignore} -->

*設定ページで調整できる、アイテム一覧の既定の並べ替え方向を取得します。*


引数 | 型 | 説明
-------- | ---- | -----------
`get_option('tainacan_option_default_order', 'DESC')` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [1192行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L1192-L1198)

---------------------------------
<br>

## `tainacan-default-orderby-for-themes` <!-- {docsify-ignore} -->

*設定ページで調整できる、アイテム一覧の既定の並べ替え基準を取得します。*


引数 | 型 | 説明
-------- | ---- | -----------
`get_option('tainacan_option_default_orderby', 'date')` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [1201行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L1201-L1207)

---------------------------------
<br>

## `tainacan-default-search-sentence` <!-- {docsify-ignore} -->

*sentence検索パラメーターの既定値を取得します。*

trueなら語句全体、falseなら各単語を個別に照合します。


引数 | 型 | 説明
-------- | ---- | -----------
`!$search_each_word_by_default` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [1210行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L1210-L1222)

---------------------------------
<br>

## `tainacan-enable-item-link-query-params-for-themes` <!-- {docsify-ignore} -->

*ファセット検索のアイテムへのリンクに、クエリパラメーターを含めるかを取得します。*

設定ページで調整できます。


引数 | 型 | 説明
-------- | ---- | -----------
`get_option('tainacan_option_enable_item_link_query_params', true)` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [1225行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L1225-L1232)

---------------------------------
<br>

## `tainacan-get-item-gallery-filter-args` <!-- {docsify-ignore} -->

*get_tainacan_item_gallery()に渡す引数を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | 関数に渡す引数です。
`$item` | `\Tainacan\Entities\Item` | 現在のアイテムです。

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2546行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2546-L2552)

---------------------------------
<br>

## `tainacan-swiper-main-options` <!-- {docsify-ignore} -->

*ドキュメント、添付ファイル、その他の情報を、スライダー、カルーセル、ライトボックスに含む、アイテムのギャラリーを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$extra_swiper_main_options` |  |
`$item` |  |
`$args` | `array` | {<br>    任意。引数の配列です。<br>     @type string  $item_id						  アイテムのIDです。<br>	   @type string	 $blockId 						  ギャラリーの固有の識別子です。省略すると自動生成します。<br>   @type bool    $isBlock						  ブロックの描画処理から呼び出されたかを示します。Gutenbergの外で使えない関数を呼ばないための識別子です。<br>	   @type array 	 $layoutElements 				  ギャラリーに含める要素の配列です。'main'と'carousel'を指定できます。<br>	   @type array 	 $mediaSources 					  ギャラリーのソースの配列です。'document'と'attachments'を指定できます。<br>	   @type bool 	 $hideFileNameMain 				  メインスライダーのファイル名を非表示にします。<br>	   @type bool 	 $hideFileCaptionMain 			  メインスライダーのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionMain		  メインスライダーのファイルの説明を非表示にします。<br>	   @type bool 	 $hideFileNameThumbnails 		  サムネイルカルーセルのファイル名を非表示にします。<br>	   @type bool 	 $hideImageThumbnails 			  リスト配置のサムネイル画像を非表示にします。既定値はfalseです。<br>	   @type bool 	 $hideFileCaptionThumbnails 	  サムネイルカルーセルのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionThumbnails   サムネイルカルーセルのファイルの説明を非表示にします。<br>	   @type bool 	 $hideFileNameLightbox 			  ライトボックスのファイル名を非表示にします。<br>	   @type bool 	 $hideFileCaptionLightbox 		  ライトボックスのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionLightbox	  ライトボックスのファイルの説明を非表示にします。<br>	   @type bool 	 $openLightboxOnClick 			  メディアをクリックしたとき、ズーム付きのライトボックスを開く動作を有効にします。<br>   @type bool	 $showDownloadButtonMain		  メインスライダーの下に、ダウンロードボタンを表示します。<br>   @type array	 $coverMimeTypesMain			  メインスライダーで、埋め込みの代わりにカバー画像を表示するMIMEタイプです。既定値は空で、従来の埋め込み動作を使います。<br>   @type bool	 $lightboxHasLightBackground      ライトボックスの背景を、暗色ではなく明色にします。<br>   @type bool    $showArrowsAsSVG				  Swiperカルーセルの矢印に、SVGアイコンとフォントアイコンのどちらを使うかを決めます。<br>   @type string  $mainImagesSize				  メインスライダーの画像サイズです。既定値は'large'です。<br>   @type string  $thumbnailsSize				  サムネイルの画像サイズです。既定値は'tainacan-medium'です。<br>   @type bool  	 $thumbsHaveFixedHeight			  サムネイルの高さを固定し、幅を自動にするかを指定します。既定値はfalseです。<br>   @type string  $thumbsLayout					  サムネイルの配置のスラッグです。標準では'carousel'（既定値）、'grid'、'list'を使い、ほかのスラッグはそのまま渡します。<br>}

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2473行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2473-L2837)

---------------------------------
<br>

## `tainacan-swiper-thumbs-options` <!-- {docsify-ignore} -->

*ドキュメント、添付ファイル、その他の情報を、スライダー、カルーセル、ライトボックスに含む、アイテムのギャラリーを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$extra_swiper_thumbs_options` |  |
`$item` |  |
`$args` | `array` | {<br>    任意。引数の配列です。<br>     @type string  $item_id						  アイテムのIDです。<br>	   @type string	 $blockId 						  ギャラリーの固有の識別子です。省略すると自動生成します。<br>   @type bool    $isBlock						  ブロックの描画処理から呼び出されたかを示します。Gutenbergの外で使えない関数を呼ばないための識別子です。<br>	   @type array 	 $layoutElements 				  ギャラリーに含める要素の配列です。'main'と'carousel'を指定できます。<br>	   @type array 	 $mediaSources 					  ギャラリーのソースの配列です。'document'と'attachments'を指定できます。<br>	   @type bool 	 $hideFileNameMain 				  メインスライダーのファイル名を非表示にします。<br>	   @type bool 	 $hideFileCaptionMain 			  メインスライダーのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionMain		  メインスライダーのファイルの説明を非表示にします。<br>	   @type bool 	 $hideFileNameThumbnails 		  サムネイルカルーセルのファイル名を非表示にします。<br>	   @type bool 	 $hideImageThumbnails 			  リスト配置のサムネイル画像を非表示にします。既定値はfalseです。<br>	   @type bool 	 $hideFileCaptionThumbnails 	  サムネイルカルーセルのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionThumbnails   サムネイルカルーセルのファイルの説明を非表示にします。<br>	   @type bool 	 $hideFileNameLightbox 			  ライトボックスのファイル名を非表示にします。<br>	   @type bool 	 $hideFileCaptionLightbox 		  ライトボックスのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionLightbox	  ライトボックスのファイルの説明を非表示にします。<br>	   @type bool 	 $openLightboxOnClick 			  メディアをクリックしたとき、ズーム付きのライトボックスを開く動作を有効にします。<br>   @type bool	 $showDownloadButtonMain		  メインスライダーの下に、ダウンロードボタンを表示します。<br>   @type array	 $coverMimeTypesMain			  メインスライダーで、埋め込みの代わりにカバー画像を表示するMIMEタイプです。既定値は空で、従来の埋め込み動作を使います。<br>   @type bool	 $lightboxHasLightBackground      ライトボックスの背景を、暗色ではなく明色にします。<br>   @type bool    $showArrowsAsSVG				  Swiperカルーセルの矢印に、SVGアイコンとフォントアイコンのどちらを使うかを決めます。<br>   @type string  $mainImagesSize				  メインスライダーの画像サイズです。既定値は'large'です。<br>   @type string  $thumbnailsSize				  サムネイルの画像サイズです。既定値は'tainacan-medium'です。<br>   @type bool  	 $thumbsHaveFixedHeight			  サムネイルの高さを固定し、幅を自動にするかを指定します。既定値はfalseです。<br>   @type string  $thumbsLayout					  サムネイルの配置のスラッグです。標準では'carousel'（既定値）、'grid'、'list'を使い、ほかのスラッグはそのまま渡します。<br>}

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2473行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2473-L2859)

---------------------------------
<br>

## `get_tainacan_item_gallery` <!-- {docsify-ignore} -->

*ドキュメント、添付ファイル、その他の情報を、スライダー、カルーセル、ライトボックスに含む、アイテムのギャラリーを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$gallery_html` |  |
`$args` | `array` | {<br>    任意。引数の配列です。<br>     @type string  $item_id						  アイテムのIDです。<br>	   @type string	 $blockId 						  ギャラリーの固有の識別子です。省略すると自動生成します。<br>   @type bool    $isBlock						  ブロックの描画処理から呼び出されたかを示します。Gutenbergの外で使えない関数を呼ばないための識別子です。<br>	   @type array 	 $layoutElements 				  ギャラリーに含める要素の配列です。'main'と'carousel'を指定できます。<br>	   @type array 	 $mediaSources 					  ギャラリーのソースの配列です。'document'と'attachments'を指定できます。<br>	   @type bool 	 $hideFileNameMain 				  メインスライダーのファイル名を非表示にします。<br>	   @type bool 	 $hideFileCaptionMain 			  メインスライダーのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionMain		  メインスライダーのファイルの説明を非表示にします。<br>	   @type bool 	 $hideFileNameThumbnails 		  サムネイルカルーセルのファイル名を非表示にします。<br>	   @type bool 	 $hideImageThumbnails 			  リスト配置のサムネイル画像を非表示にします。既定値はfalseです。<br>	   @type bool 	 $hideFileCaptionThumbnails 	  サムネイルカルーセルのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionThumbnails   サムネイルカルーセルのファイルの説明を非表示にします。<br>	   @type bool 	 $hideFileNameLightbox 			  ライトボックスのファイル名を非表示にします。<br>	   @type bool 	 $hideFileCaptionLightbox 		  ライトボックスのファイルのキャプションを非表示にします。<br>	   @type bool 	 $hideFileDescriptionLightbox	  ライトボックスのファイルの説明を非表示にします。<br>	   @type bool 	 $openLightboxOnClick 			  メディアをクリックしたとき、ズーム付きのライトボックスを開く動作を有効にします。<br>   @type bool	 $showDownloadButtonMain		  メインスライダーの下に、ダウンロードボタンを表示します。<br>   @type array	 $coverMimeTypesMain			  メインスライダーで、埋め込みの代わりにカバー画像を表示するMIMEタイプです。既定値は空で、従来の埋め込み動作を使います。<br>   @type bool	 $lightboxHasLightBackground      ライトボックスの背景を、暗色ではなく明色にします。<br>   @type bool    $showArrowsAsSVG				  Swiperカルーセルの矢印に、SVGアイコンとフォントアイコンのどちらを使うかを決めます。<br>   @type string  $mainImagesSize				  メインスライダーの画像サイズです。既定値は'large'です。<br>   @type string  $thumbnailsSize				  サムネイルの画像サイズです。既定値は'tainacan-medium'です。<br>   @type bool  	 $thumbsHaveFixedHeight			  サムネイルの高さを固定し、幅を自動にするかを指定します。既定値はfalseです。<br>   @type string  $thumbsLayout					  サムネイルの配置のスラッグです。標準では'carousel'（既定値）、'grid'、'list'を使い、ほかのスラッグはそのまま渡します。<br>}

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2473行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2473-L2913)

---------------------------------
<br>

## `tainacan-get-items-gallery-filter-args` <!-- {docsify-ignore} -->

*get_tainacan_items_gallery()に渡す引数を変更します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$args` | `array` | 関数に渡す引数です。

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2984行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2984-L2989)

---------------------------------
<br>

## `tainacan-swiper-main-options` <!-- {docsify-ignore} -->

*アイテム一覧を、スライダー、カルーセル、ライトボックスで表示する、アイテムのギャラリーを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$extra_swiper_main_options` |  |
`$items_ids` |  |
`$args` | `array` | {<br>    任意。引数の配列です。<br>  @type string   $collectionId					  コレクションのIDです。<br>  @type string   $searchURL						  読み込み方式が'search'の場合に、アイテムを取得するクエリ文字列です。<br>  @type array    $searchParams					  読み込み方式が'search'の場合に、アイテムを取得するクエリ引数の配列です。<br>  @type array    $selectedItems					  読み込み方式が'selection'なら取得するアイテムIDの配列、'parent'ならアイテムの配列です。<br>  @type string   $loadStrategy					  アイテムの取得方法を決める、'search'または'selection'です。<br>  @type integer  $maxItemsNumber				  取得するアイテムの最大数です。<br>  @type string	 $blockId 						  ギャラリーの固有の識別子です。省略すると自動生成します。<br>  @type bool     $isBlock						  ブロックの描画処理から呼び出されたかを示します。Gutenbergの外で使えない関数を呼ばないための識別子です。<br>	  @type array 	 $layoutElements 				  ギャラリーに含める要素の配列です。'main'と'carousel'を指定できます。<br>	  @type bool 	 $hideItemTitleMain 			  メインスライダーのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideItemLinkMain 			  	  メインスライダーのアイテムへのリンクを非表示にします。<br>	  @type bool 	 $hideItemDescriptionMain		  メインスライダーのアイテムの説明を非表示にします。<br>	  @type bool 	 $hideItemTitleThumbnails 		  サムネイルカルーセルのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideImageThumbnails 			  リスト配置のサムネイル画像を非表示にします。既定値はfalseです。<br>	  @type bool 	 $hideItemTitleLightbox 		  ライトボックスのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideItemLinkLightbox 		  	  ライトボックスのアイテムへのリンクを非表示にします。<br>	  @type bool 	 $hideItemDescriptionLightbox	  ライトボックスのファイルの説明を非表示にします。<br>	  @type bool 	 $openLightboxOnClick 			  メディアをクリックしたとき、ズーム付きのライトボックスを開く動作を有効にします。<br>  @type array	 $coverMimeTypesMain			  メインスライダーで、埋め込みの代わりにカバー画像を表示するMIMEタイプです。既定値は空で、従来の埋め込み動作を使います。<br>  @type bool	 $lightboxHasLightBackground      ライトボックスの背景を、暗色ではなく明色にします。<br>  @type bool     $showArrowsAsSVG				  Swiperカルーセルの矢印に、SVGアイコンとフォントアイコンのどちらを使うかを決めます。<br>  @type string   $mainImagesSize				  メインスライダーの画像サイズです。既定値は'large'です。<br>  @type string   $thumbnailsSize				  サムネイルの画像サイズです。既定値は'tainacan-medium'です。<br>  @type bool  	 $thumbsHaveFixedHeight			  サムネイルの高さを固定し、幅を自動にするかを指定します。既定値はfalseです。<br>  @type string   $thumbsLayout					  サムネイルの配置のスラッグです。標準では'carousel'（既定値）、'grid'、'list'を使い、ほかのスラッグはそのまま渡します。<br>}

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2916行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2916-L3217)

---------------------------------
<br>

## `tainacan-swiper-thumbs-options` <!-- {docsify-ignore} -->

*アイテム一覧を、スライダー、カルーセル、ライトボックスで表示する、アイテムのギャラリーを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$extra_swiper_thumbs_options` |  |
`$items_ids` |  |
`$args` | `array` | {<br>    任意。引数の配列です。<br>  @type string   $collectionId					  コレクションのIDです。<br>  @type string   $searchURL						  読み込み方式が'search'の場合に、アイテムを取得するクエリ文字列です。<br>  @type array    $searchParams					  読み込み方式が'search'の場合に、アイテムを取得するクエリ引数の配列です。<br>  @type array    $selectedItems					  読み込み方式が'selection'なら取得するアイテムIDの配列、'parent'ならアイテムの配列です。<br>  @type string   $loadStrategy					  アイテムの取得方法を決める、'search'または'selection'です。<br>  @type integer  $maxItemsNumber				  取得するアイテムの最大数です。<br>  @type string	 $blockId 						  ギャラリーの固有の識別子です。省略すると自動生成します。<br>  @type bool     $isBlock						  ブロックの描画処理から呼び出されたかを示します。Gutenbergの外で使えない関数を呼ばないための識別子です。<br>	  @type array 	 $layoutElements 				  ギャラリーに含める要素の配列です。'main'と'carousel'を指定できます。<br>	  @type bool 	 $hideItemTitleMain 			  メインスライダーのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideItemLinkMain 			  	  メインスライダーのアイテムへのリンクを非表示にします。<br>	  @type bool 	 $hideItemDescriptionMain		  メインスライダーのアイテムの説明を非表示にします。<br>	  @type bool 	 $hideItemTitleThumbnails 		  サムネイルカルーセルのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideImageThumbnails 			  リスト配置のサムネイル画像を非表示にします。既定値はfalseです。<br>	  @type bool 	 $hideItemTitleLightbox 		  ライトボックスのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideItemLinkLightbox 		  	  ライトボックスのアイテムへのリンクを非表示にします。<br>	  @type bool 	 $hideItemDescriptionLightbox	  ライトボックスのファイルの説明を非表示にします。<br>	  @type bool 	 $openLightboxOnClick 			  メディアをクリックしたとき、ズーム付きのライトボックスを開く動作を有効にします。<br>  @type array	 $coverMimeTypesMain			  メインスライダーで、埋め込みの代わりにカバー画像を表示するMIMEタイプです。既定値は空で、従来の埋め込み動作を使います。<br>  @type bool	 $lightboxHasLightBackground      ライトボックスの背景を、暗色ではなく明色にします。<br>  @type bool     $showArrowsAsSVG				  Swiperカルーセルの矢印に、SVGアイコンとフォントアイコンのどちらを使うかを決めます。<br>  @type string   $mainImagesSize				  メインスライダーの画像サイズです。既定値は'large'です。<br>  @type string   $thumbnailsSize				  サムネイルの画像サイズです。既定値は'tainacan-medium'です。<br>  @type bool  	 $thumbsHaveFixedHeight			  サムネイルの高さを固定し、幅を自動にするかを指定します。既定値はfalseです。<br>  @type string   $thumbsLayout					  サムネイルの配置のスラッグです。標準では'carousel'（既定値）、'grid'、'list'を使い、ほかのスラッグはそのまま渡します。<br>}

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2916行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2916-L3239)

---------------------------------
<br>

## `get_tainacan_items_gallery` <!-- {docsify-ignore} -->

*アイテム一覧を、スライダー、カルーセル、ライトボックスで表示する、アイテムのギャラリーを返します。*


引数 | 型 | 説明
-------- | ---- | -----------
`$gallery_html` |  |
`$args` | `array` | {<br>    任意。引数の配列です。<br>  @type string   $collectionId					  コレクションのIDです。<br>  @type string   $searchURL						  読み込み方式が'search'の場合に、アイテムを取得するクエリ文字列です。<br>  @type array    $searchParams					  読み込み方式が'search'の場合に、アイテムを取得するクエリ引数の配列です。<br>  @type array    $selectedItems					  読み込み方式が'selection'なら取得するアイテムIDの配列、'parent'ならアイテムの配列です。<br>  @type string   $loadStrategy					  アイテムの取得方法を決める、'search'または'selection'です。<br>  @type integer  $maxItemsNumber				  取得するアイテムの最大数です。<br>  @type string	 $blockId 						  ギャラリーの固有の識別子です。省略すると自動生成します。<br>  @type bool     $isBlock						  ブロックの描画処理から呼び出されたかを示します。Gutenbergの外で使えない関数を呼ばないための識別子です。<br>	  @type array 	 $layoutElements 				  ギャラリーに含める要素の配列です。'main'と'carousel'を指定できます。<br>	  @type bool 	 $hideItemTitleMain 			  メインスライダーのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideItemLinkMain 			  	  メインスライダーのアイテムへのリンクを非表示にします。<br>	  @type bool 	 $hideItemDescriptionMain		  メインスライダーのアイテムの説明を非表示にします。<br>	  @type bool 	 $hideItemTitleThumbnails 		  サムネイルカルーセルのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideImageThumbnails 			  リスト配置のサムネイル画像を非表示にします。既定値はfalseです。<br>	  @type bool 	 $hideItemTitleLightbox 		  ライトボックスのアイテムのタイトルを非表示にします。<br>	  @type bool 	 $hideItemLinkLightbox 		  	  ライトボックスのアイテムへのリンクを非表示にします。<br>	  @type bool 	 $hideItemDescriptionLightbox	  ライトボックスのファイルの説明を非表示にします。<br>	  @type bool 	 $openLightboxOnClick 			  メディアをクリックしたとき、ズーム付きのライトボックスを開く動作を有効にします。<br>  @type array	 $coverMimeTypesMain			  メインスライダーで、埋め込みの代わりにカバー画像を表示するMIMEタイプです。既定値は空で、従来の埋め込み動作を使います。<br>  @type bool	 $lightboxHasLightBackground      ライトボックスの背景を、暗色ではなく明色にします。<br>  @type bool     $showArrowsAsSVG				  Swiperカルーセルの矢印に、SVGアイコンとフォントアイコンのどちらを使うかを決めます。<br>  @type string   $mainImagesSize				  メインスライダーの画像サイズです。既定値は'large'です。<br>  @type string   $thumbnailsSize				  サムネイルの画像サイズです。既定値は'tainacan-medium'です。<br>  @type bool  	 $thumbsHaveFixedHeight			  サムネイルの高さを固定し、幅を自動にするかを指定します。既定値はfalseです。<br>  @type string   $thumbsLayout					  サムネイルの配置のスラッグです。標準では'carousel'（既定値）、'grid'、'list'を使い、ほかのスラッグはそのまま渡します。<br>}

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [2916行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L2916-L3293)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3504)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before--type-{$metadata_type}` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3505)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before--id-{$metadatum_id}` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3506)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before-title` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_title_before` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3513)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after-title` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_title_after` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3515)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-before-value` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_value_before` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3520)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after-value` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$metadatum_value_after` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3522)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after--id-{$metadatum_id}` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3530)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after--type-{$metadata_type}` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3531)

---------------------------------
<br>

## `tainacan-get-item-metadatum-as-html-after` <!-- {docsify-ignore} -->

*Gutenbergエディターの、テンプレートブロックのサイドプレビュー内で使います。*

アイテムメタデータのプレースホルダー値を含むメタデータを、出力用のHTML文字列として返します。

各メタデータは、名前とプレースホルダー値を持つラベルです。

'metadata'にID、スラッグ、Tainacan\Entities\Metadatumオブジェクトを渡すと、そのメタデータだけを返し、それ以外は
すべてのメタデータを返します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$item_metadatum` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3408行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3408-L3532)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3704)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before--id-{$section_id}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3705)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before--index-{$section_index}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3707)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-name` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_name` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3722)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-name--id-{$section_id}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_name` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3723)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-name--index-{$section_index}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_name` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3725)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-name` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_name` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3732)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-name--id-{$section_id}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_name` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3733)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-name--index-{$section_index}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_name` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3735)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-metadata-list` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_metadata_list` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3756)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-metadata-list--id-{$section_id}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_metadata_list` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3757)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-before-metadata-list--index-{$section_index}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$before_metadata_list` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3759)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-metadata-list` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_metadata_list` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3786)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-metadata-list--id-{$section_id}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_metadata_list` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3787)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after-metadata-list--index-{$section_index}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after_metadata_list` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3789)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after--index-{$section_index}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3800)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after--id-{$section_id}` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3802)

---------------------------------
<br>

## `tainacan-get-metadata-section-as-html-after` <!-- {docsify-ignore} -->

*Tainacanのテーマヘルパークラスです。*

テンプレートの上書き、表示モード、テンプレートタグ、テーマの互換機能など、テーマ連携の機能を提供します。


引数 | 型 | 説明
-------- | ---- | -----------
`$after` |  |
`$metadata_section` |  |

**変更履歴**

バージョン | 説明
------- | -----------
`1.0.0` |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [9行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L9-L3803)

---------------------------------
<br>

## `tainacan-default-taxonomy-terms-perpage` <!-- {docsify-ignore} -->

*タクソノミーのターム一覧の、クエリ引数です。*

termspagedとtermsparentは、公開のクエリ変数です。termspagedが数値でなければ、タームのテンプレートの減算で、PHP 8ではTypeErrorになります。perpageは公開のクエリ変数ではありません。1未満だとページネーションの除算に到達するため、既定値に戻します。?termspaged[]=2のような配列も同じです。intval()が配列を文字列に変換するため、PHP 8ではabsint()が警告を出します。


引数 | 型 | 説明
-------- | ---- | -----------
`12` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [3983行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L3983-L3996)

---------------------------------
<br>

## `tainacan-default-taxonomy-terms-order` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'ASC'` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [4000行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L4000-L4000)

---------------------------------
<br>

## `tainacan-default-taxonomy-terms-orderby` <!-- {docsify-ignore} -->


引数 | 型 | 説明
-------- | ---- | -----------
`'name'` |  |

ソース：[class-tainacan-theme-helper.php](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php), [4001行](https://github.com/tainacan/tainacan/blob/master/src/classes/theme-helper/class-tainacan-theme-helper.php#L4001-L4001)

---------------------------------
<br>


<p align="center"><a href="https://github.com/pronamic/wp-documentor"><img src="https://cdn.jsdelivr.net/gh/pronamic/wp-documentor@main/logos/pronamic-wp-documentor.svgo-min.svg" alt="Pronamic WordPress Documentor" width="32" height="32"></a><br><em>生成ツール：<a href="https://github.com/pronamic/wp-documentor">Pronamic WordPress Documentor</a> <code>1.2.0</code></em><p>

