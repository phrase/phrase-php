# # ProjectDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] 
**name** | **string** |  | [optional] 
**slug** | **string** |  | [optional] 
**main_format** | **string** |  | [optional] 
**project_image_url** | **string** |  | [optional] 
**media** | **string** |  | [optional] 
**account** | [**\Phrase\Model\Account**](Account.md) |  | [optional] 
**space** | [**\Phrase\Model\Space1**](Space1.md) |  | [optional] 
**point_of_contact** | [**\Phrase\Model\UserPreview**](UserPreview.md) |  | [optional] 
**created_at** | **\DateTime** |  | [optional] 
**updated_at** | **\DateTime** |  | [optional] 
**shares_translation_memory** | **bool** |  | [optional] 
**machine_translation_enabled** | **bool** |  | [optional] 
**zero_plural_form_enabled** | **bool** |  | [optional] 
**enable_all_data_type_translation_keys_for_translators** | **bool** |  | [optional] 
**enable_icu_message_format** | **bool** |  | [optional] 
**enable_branching** | **bool** |  | [optional] 
**protect_master_branch** | **bool** |  | [optional] 
**autotranslate_enabled** | **bool** |  | [optional] 
**autotranslate_check_new_translation_keys** | **bool** |  | [optional] 
**autotranslate_check_new_uploads** | **bool** |  | [optional] 
**autotranslate_check_new_locales** | **bool** |  | [optional] 
**autotranslate_mark_as_unverified** | **bool** |  | [optional] 
**autotranslate_use_machine_translation** | **bool** |  | [optional] 
**autotranslate_use_translation_memory** | **bool** |  | [optional] 
**autotranslate_overwrite_unverified_translations** | **bool** |  | [optional] 
**fallback_for_unverified_translations** | **bool** |  | [optional] 
**autocomplete_job_enabled** | **bool** |  | [optional] 
**default_encoding** | **string** |  | [optional] 
**cldr_version** | **string** |  | [optional] 
**translation_keys_sort_collation** | **string** |  | [optional] 
**job_locking_enabled** | **bool** |  | [optional] 
**placeholder_styles** | **string[]** |  | [optional] 
**branch** | [**\Phrase\Model\Branch**](Branch.md) |  | [optional] 
**note** | [**\Phrase\Model\Note**](Note.md) |  | [optional] 
**content_group_id** | **string** | Identifier of the Content group connected to this project. Returns null when no content group is set. For branch projects, the value is inherited from the main project. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)


