# مكتبة in_toto للغة APL

مكتبة in_toto للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `in_toto`.

## التثبيت

```
عمار مكتبة تحميل in_toto
```

أو من داخل مشروعك:

```apl
استورد in_toto
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `in_toto`، فلازم تكون متسطبة:

```
pip install in-toto
```

## الكلمات اللي بتضيفها

**139 عنصراً عربياً** (الدوال: 115، الثوابت: 24).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ين_توتو_روليليب_باك_إنشاء_رول` | `in_toto.rulelib.pack_create_rule` | دالة |
| `ين_توتو_روليليب_باك_احذف_رول` | `in_toto.rulelib.pack_delete_rule` | دالة |
| `ين_توتو_روليليب_باك_الو_رول` | `in_toto.rulelib.pack_allow_rule` | دالة |
| `ين_توتو_روليليب_باك_ديسالو_رول` | `in_toto.rulelib.pack_disallow_rule` | دالة |
| `ين_توتو_روليليب_باك_رول` | `in_toto.rulelib.pack_rule` | دالة |
| `ين_توتو_روليليب_باك_رول_بيانات` | `in_toto.rulelib.pack_rule_data` | دالة |
| `ين_توتو_روليليب_باك_ريكوير_رول` | `in_toto.rulelib.pack_require_rule` | دالة |
| `ين_توتو_روليليب_باك_موديفي_رول` | `in_toto.rulelib.pack_modify_rule` | دالة |
| `ين_توتو_روليليب_ونباك_رول` | `in_toto.rulelib.unpack_rule` | دالة |
| `ين_توتو_رونليب_ريكورد_ارتيفاكتس_اس_قاموس` | `in_toto.runlib.record_artifacts_as_dict` | دالة |
| `ين_توتو_رونليب_يكسيكوت_لينك` | `in_toto.runlib.execute_link` | دالة |
| `ين_توتو_رونليب_ين_توتو_ريكورد_إيقاف` | `in_toto.runlib.in_toto_record_stop` | دالة |
| `ين_توتو_رونليب_ين_توتو_ريكورد_بدء` | `in_toto.runlib.in_toto_record_start` | دالة |
| `ين_توتو_رونليب_ين_توتو_شغّل` | `in_toto.runlib.in_toto_run` | دالة |
| `ين_توتو_رونليب_ين_توتو_طابق_برودوكتس` | `in_toto.runlib.in_toto_match_products` | دالة |
| `ين_توتو_رونليب_ين_توتو_موك` | `in_toto.runlib.in_toto_mock` | دالة |
| `ين_توتو_سجل_ين_توتو_لوجير` | `in_toto.log.InTotoLogger` | دالة |
| `ين_توتو_سجل_ين_توتو_لوجير_خطأ` | `in_toto.log.InTotoLogger.error` | دالة |
| `ين_توتو_سجل_ين_توتو_لوجير_ضبط_ليفيل_فيربوس_ور_كويت` | `in_toto.log.InTotoLogger.setLevelVerboseOrQuiet` | دالة |
| `ين_توتو_فيريفيليب_جلب_سوماري_لينك` | `in_toto.verifylib.get_summary_link` | دالة |
| `ين_توتو_فيريفيليب_حمّل_لينكس_فور_لياوت` | `in_toto.verifylib.load_links_for_layout` | دالة |
| `ين_توتو_فيريفيليب_ريدوك_سلسلة_لينكس` | `in_toto.verifylib.reduce_chain_links` | دالة |
| `ين_توتو_فيريفيليب_سوبستيتوت_باراميتيرس` | `in_toto.verifylib.substitute_parameters` | دالة |
| `ين_توتو_فيريفيليب_شغّل_كل_ينسبيكتيونس` | `in_toto.verifylib.run_all_inspections` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_إنشاء_رول` | `in_toto.verifylib.verify_create_rule` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_احذف_رول` | `in_toto.verifylib.verify_delete_rule` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_الو_رول` | `in_toto.verifylib.verify_allow_rule` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_ثريشولد_كونسترينتس` | `in_toto.verifylib.verify_threshold_constraints` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_ديسالو_رول` | `in_toto.verifylib.verify_disallow_rule` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_ريكوير_رول` | `in_toto.verifylib.verify_require_rule` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_سوبلياوتس` | `in_toto.verifylib.verify_sublayouts` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_طابق_رول` | `in_toto.verifylib.verify_match_rule` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_عنصر_روليس` | `in_toto.verifylib.verify_item_rules` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_كل_ستيبس_كوماند_اليجنمينت` | `in_toto.verifylib.verify_all_steps_command_alignment` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_كل_عنصر_روليس` | `in_toto.verifylib.verify_all_item_rules` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_كوماند_اليجنمينت` | `in_toto.verifylib.verify_command_alignment` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_لياوت_يكسبيراتيون` | `in_toto.verifylib.verify_layout_expiration` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_لينك_سيجناتور_ثريشولدس` | `in_toto.verifylib.verify_link_signature_thresholds` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_موديفي_رول` | `in_toto.verifylib.verify_modify_rule` | دالة |
| `ين_توتو_فيريفيليب_فيريفي_ميتاداتا_سيجناتوريس` | `in_toto.verifylib.verify_metadata_signatures` | دالة |
| `ين_توتو_فيريفيليب_ين_توتو_فيريفي` | `in_toto.verifylib.in_toto_verify` | دالة |
| `ين_توتو_كومون_ارجس_بارس_باسورد_اند_برومبت_ارجس` | `in_toto.common_args.parse_password_and_prompt_args` | دالة |
| `ين_توتو_كومون_ارجس_تيتل_كاس_اكتيون_جراوبس` | `in_toto.common_args.title_case_action_groups` | دالة |
| `ين_توتو_كومون_ارجس_رتّب_اكتيون_جراوبس` | `in_toto.common_args.sort_action_groups` | دالة |
| `ين_توتو_موديلس_كومون_سيجنابل` | `in_toto.models.common.Signable` | دالة |
| `ين_توتو_موديلس_كومون_فاليداتيون_ميكسين` | `in_toto.models.common.ValidationMixin` | دالة |
| `ين_توتو_موديلس_كومون_فاليداتيون_ميكسين_فاليدات` | `in_toto.models.common.ValidationMixin.validate` | دالة |
| `ين_توتو_موديلس_لياوت_ستيب` | `in_toto.models.layout.Step` | دالة |
| `ين_توتو_موديلس_لياوت_ستيب_اقرأ` | `in_toto.models.layout.Step.read` | دالة |
| `ين_توتو_موديلس_لياوت_ستيب_ضبط_يكسبيكتيد_كوماند_فروم_نص` | `in_toto.models.layout.Step.set_expected_command_from_string` | دالة |
| `ين_توتو_موديلس_لياوت_سوبلي_سلسلة_عنصر` | `in_toto.models.layout.SupplyChainItem` | دالة |
| `ين_توتو_موديلس_لياوت_سوبلي_سلسلة_عنصر_أضف_ضرب_رول_فروم_نص` | `in_toto.models.layout.SupplyChainItem.add_product_rule_from_string` | دالة |
| `ين_توتو_موديلس_لياوت_سوبلي_سلسلة_عنصر_أضف_ماتيريال_رول_فروم_نص` | `in_toto.models.layout.SupplyChainItem.add_material_rule_from_string` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت` | `in_toto.models.layout.Layout` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_أضف_فونكتيوناري_مفاتيح_فروم_باثس` | `in_toto.models.layout.Layout.add_functionary_keys_from_paths` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_أضف_فونكتيوناري_مفاتيح_فروم_جبج_كيدس` | `in_toto.models.layout.Layout.add_functionary_keys_from_gpg_keyids` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_أضف_فونكتيوناري_مفتاح` | `in_toto.models.layout.Layout.add_functionary_key` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_أضف_فونكتيوناري_مفتاح_فروم_جبج_كيد` | `in_toto.models.layout.Layout.add_functionary_key_from_gpg_keyid` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_أضف_فونكتيوناري_مفتاح_فروم_مسار` | `in_toto.models.layout.Layout.add_functionary_key_from_path` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_احذف_ستيب_حسب_اسم` | `in_toto.models.layout.Layout.remove_step_by_name` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_احذف_ينسبيكتيون_حسب_اسم` | `in_toto.models.layout.Layout.remove_inspection_by_name` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_اقرأ` | `in_toto.models.layout.Layout.read` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_جلب_ستيب_اسم_قائمة` | `in_toto.models.layout.Layout.get_step_name_list` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_جلب_ستيب_حسب_اسم` | `in_toto.models.layout.Layout.get_step_by_name` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_جلب_فونكتيوناري_مفتاح_يد_قائمة` | `in_toto.models.layout.Layout.get_functionary_key_id_list` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_جلب_ينسبيكتيون_اسم_قائمة` | `in_toto.models.layout.Layout.get_inspection_name_list` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_جلب_ينسبيكتيون_حسب_اسم` | `in_toto.models.layout.Layout.get_inspection_by_name` | دالة |
| `ين_توتو_موديلس_لياوت_لياوت_ضبط_ريلاتيف_يكسبيراتيون` | `in_toto.models.layout.Layout.set_relative_expiration` | دالة |
| `ين_توتو_موديلس_لياوت_ينسبيكتيون` | `in_toto.models.layout.Inspection` | دالة |
| `ين_توتو_موديلس_لياوت_ينسبيكتيون_اقرأ` | `in_toto.models.layout.Inspection.read` | دالة |
| `ين_توتو_موديلس_لياوت_ينسبيكتيون_ضبط_شغّل_فروم_نص` | `in_toto.models.layout.Inspection.set_run_from_string` | دالة |
| `ين_توتو_موديلس_لينك_لينك` | `in_toto.models.link.Link` | دالة |
| `ين_توتو_موديلس_لينك_لينك_اقرأ` | `in_toto.models.link.Link.read` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك` | `in_toto.models.metadata.Metablock` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك_إلى_قاموس` | `in_toto.models.metadata.Metablock.to_dict` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك_إنشاء_سيجناتور` | `in_toto.models.metadata.Metablock.create_signature` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك_جلب_بيلود` | `in_toto.models.metadata.Metablock.get_payload` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك_سيجن_جبج` | `in_toto.models.metadata.Metablock.sign_gpg` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك_فروم_قاموس` | `in_toto.models.metadata.Metablock.from_dict` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك_فرّغ` | `in_toto.models.metadata.Metablock.dump` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتابلوك_فيريفي_سيجناتور` | `in_toto.models.metadata.Metablock.verify_signature` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا` | `in_toto.models.metadata.Metadata` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا_إلى_قاموس` | `in_toto.models.metadata.Metadata.to_dict` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا_إنشاء_سيجناتور` | `in_toto.models.metadata.Metadata.create_signature` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا_جلب_بيلود` | `in_toto.models.metadata.Metadata.get_payload` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا_حمّل` | `in_toto.models.metadata.Metadata.load` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا_فروم_قاموس` | `in_toto.models.metadata.Metadata.from_dict` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا_فرّغ` | `in_toto.models.metadata.Metadata.dump` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ميتاداتا_فيريفي_سيجناتور` | `in_toto.models.metadata.Metadata.verify_signature` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ينفيلوب` | `in_toto.models.metadata.Envelope` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ينفيلوب_إنشاء_سيجناتور` | `in_toto.models.metadata.Envelope.create_signature` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ينفيلوب_جلب_بيلود` | `in_toto.models.metadata.Envelope.get_payload` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ينفيلوب_فروم_سيجنابل` | `in_toto.models.metadata.Envelope.from_signable` | دالة |
| `ين_توتو_موديلس_ميتاداتا_ينفيلوب_فيريفي_سيجناتور` | `in_toto.models.metadata.Envelope.verify_signature` | دالة |
| `ين_توتو_يكسيبتيونس_باد_ريتورن_قيمة_خطأ` | `in_toto.exceptions.BadReturnValueError` | دالة |
| `ين_توتو_يكسيبتيونس_بريفيكس_خطأ` | `in_toto.exceptions.PrefixError` | دالة |
| `ين_توتو_يكسيبتيونس_ثريشولد_فيريفيكاتيون_خطأ` | `in_toto.exceptions.ThresholdVerificationError` | دالة |
| `ين_توتو_يكسيبتيونس_رول_فيريفيكاتيون_خطأ` | `in_toto.exceptions.RuleVerificationError` | دالة |
| `ين_توتو_يكسيبتيونس_سيجناتور_فيريفيكاتيون_خطأ` | `in_toto.exceptions.SignatureVerificationError` | دالة |
| `ين_توتو_يكسيبتيونس_لياوت_منتهي_خطأ` | `in_toto.exceptions.LayoutExpiredError` | دالة |
| `ين_توتو_يكسيبتيونس_لينك_نوت_فاوند_خطأ` | `in_toto.exceptions.LinkNotFoundError` | دالة |
| `ين_توتو_يكسيبتيونس_ونسوبورتيد_مفتاح_نوع_خطأ` | `in_toto.exceptions.UnsupportedKeyTypeError` | دالة |
| `ين_توتو_يكسيبتيونس_ينفاليد_ميتاداتا` | `in_toto.exceptions.InvalidMetadata` | دالة |
| `ين_توتو_ين_توتو_ريكورد_إنشاء_بارسير` | `in_toto.in_toto_record.create_parser` | دالة |
| `ين_توتو_ين_توتو_ريكورد_مين` | `in_toto.in_toto_record.main` | دالة |
| `ين_توتو_ين_توتو_سيجن_إنشاء_بارسير` | `in_toto.in_toto_sign.create_parser` | دالة |
| `ين_توتو_ين_توتو_سيجن_مين` | `in_toto.in_toto_sign.main` | دالة |
| `ين_توتو_ين_توتو_شغّل_إنشاء_بارسير` | `in_toto.in_toto_run.create_parser` | دالة |
| `ين_توتو_ين_توتو_شغّل_مين` | `in_toto.in_toto_run.main` | دالة |
| `ين_توتو_ين_توتو_طابق_برودوكتس_إنشاء_بارسير` | `in_toto.in_toto_match_products.create_parser` | دالة |
| `ين_توتو_ين_توتو_طابق_برودوكتس_مين` | `in_toto.in_toto_match_products.main` | دالة |
| `ين_توتو_ين_توتو_فيريفي_إنشاء_بارسير` | `in_toto.in_toto_verify.create_parser` | دالة |
| `ين_توتو_ين_توتو_فيريفي_مين` | `in_toto.in_toto_verify.main` | دالة |
| `ين_توتو_ين_توتو_موك_إنشاء_بارسير` | `in_toto.in_toto_mock.create_parser` | دالة |
| `ين_توتو_ين_توتو_موك_مين` | `in_toto.in_toto_mock.main` | دالة |
| `ين_توتو_رونليب_فيلينام_فورمات` | `in_toto.runlib.FILENAME_FORMAT` | ثابت |
| `ين_توتو_رونليب_فيلينام_فورمات_SHORT` | `in_toto.runlib.FILENAME_FORMAT_SHORT` | ثابت |
| `ين_توتو_رونليب_ونفينيشيد_فيلينام_فورمات` | `in_toto.runlib.UNFINISHED_FILENAME_FORMAT` | ثابت |
| `ين_توتو_رونليب_ونفينيشيد_فيلينام_فورمات_GLOB` | `in_toto.runlib.UNFINISHED_FILENAME_FORMAT_GLOB` | ثابت |
| `ين_توتو_سجل_LEVEL` | `in_toto.log.LEVEL` | ثابت |
| `ين_توتو_سجل_فورمات_DEBUG` | `in_toto.log.FORMAT_DEBUG` | ثابت |
| `ين_توتو_سجل_فورمات_ميساج` | `in_toto.log.FORMAT_MESSAGE` | ثابت |
| `ين_توتو_سجل_فورمات_نص` | `in_toto.log.FORMAT_STRING` | ثابت |
| `ين_توتو_سجل_ين_توتو_لوجير_QUIET` | `in_toto.log.InTotoLogger.QUIET` | ثابت |
| `ين_توتو_سيتينجس_DEBUG` | `in_toto.settings.DEBUG` | ثابت |
| `ين_توتو_سيتينجس_LINK_CMD_EXEC_مهلة` | `in_toto.settings.LINK_CMD_EXEC_TIMEOUT` | ثابت |
| `ين_توتو_كومون_ارجس_LINK_CMD_EXEC_مهلة` | `in_toto.common_args.LINK_CMD_EXEC_TIMEOUT` | ثابت |
| `ين_توتو_كومون_ارجس_OPTS_TITLE` | `in_toto.common_args.OPTS_TITLE` | ثابت |
| `ين_توتو_موديلس_لياوت_سوبلياوت_LINK_DIR_فورمات` | `in_toto.models.layout.SUBLAYOUT_LINK_DIR_FORMAT` | ثابت |
| `ين_توتو_موديلس_لينك_فيلينام_فورمات` | `in_toto.models.link.FILENAME_FORMAT` | ثابت |
| `ين_توتو_موديلس_لينك_فيلينام_فورمات_SHORT` | `in_toto.models.link.FILENAME_FORMAT_SHORT` | ثابت |
| `ين_توتو_موديلس_لينك_ونفينيشيد_فيلينام_فورمات` | `in_toto.models.link.UNFINISHED_FILENAME_FORMAT` | ثابت |
| `ين_توتو_موديلس_لينك_ونفينيشيد_فيلينام_فورمات_GLOB` | `in_toto.models.link.UNFINISHED_FILENAME_FORMAT_GLOB` | ثابت |
| `ين_توتو_موديلس_ميتاداتا_ينفيلوب_بيلود_TYPE` | `in_toto.models.metadata.ENVELOPE_PAYLOAD_TYPE` | ثابت |
| `ين_توتو_ين_توتو_ريكورد_OPTS_TITLE` | `in_toto.in_toto_record.OPTS_TITLE` | ثابت |
| `ين_توتو_ين_توتو_سيجن_فيلينام_فورمات` | `in_toto.in_toto_sign.FILENAME_FORMAT` | ثابت |
| `ين_توتو_ين_توتو_شغّل_OPTS_TITLE` | `in_toto.in_toto_run.OPTS_TITLE` | ثابت |
| `ين_توتو_ين_توتو_فيريفي_LINK_CMD_EXEC_مهلة` | `in_toto.in_toto_verify.LINK_CMD_EXEC_TIMEOUT` | ثابت |
| `ين_توتو_ين_توتو_فيريفي_OPTS_TITLE` | `in_toto.in_toto_verify.OPTS_TITLE` | ثابت |
