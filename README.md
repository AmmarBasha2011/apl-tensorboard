# مكتبة tensorboard للغة APL

مكتبة tensorboard — عرض مقاييس التدريب للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `tensorboard`.

## التثبيت

```
عمار مكتبة تحميل tensorboard
```

أو من داخل مشروعك:

```apl
استورد tensorboard
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `tensorboard`، فلازم تكون متسطبة:

```
pip install tensorboard
```

## الكلمات اللي بتضيفها

**258 عنصراً عربياً** (الدوال: 215، الثوابت: 43).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تينسوربورد_اسيتس_جلب_افتراضي_اسيتس_اضمم_بروفيدير` | `tensorboard.assets.get_default_assets_zip_provider` | دالة |
| `تينسوربورد_اوث_اوث_بروفيدير` | `tensorboard.auth.AuthProvider` | دالة |
| `تينسوربورد_اوث_اوث_بروفيدير_اوثينتيكات` | `tensorboard.auth.AuthProvider.authenticate` | دالة |
| `تينسوربورد_اوث_اوث_كونتيكست` | `tensorboard.auth.AuthContext` | دالة |
| `تينسوربورد_اوث_اوث_كونتيكست_جلب` | `tensorboard.auth.AuthContext.get` | دالة |
| `تينسوربورد_اوث_اوث_كونتيكست_يمبتي` | `tensorboard.auth.AuthContext.empty` | دالة |
| `تينسوربورد_باكيند_ابليكاتيون_تينسور_بورد_WSGI` | `tensorboard.backend.application.TensorBoardWSGI` | دالة |
| `تينسوربورد_باكيند_ابليكاتيون_تينسور_بورد_WSGI_اب` | `tensorboard.backend.application.TensorBoardWSGIApp` | دالة |
| `تينسوربورد_باكيند_ابليكاتيون_ماك_بلوجين_لودير` | `tensorboard.backend.application.make_plugin_loader` | دالة |
| `تينسوربورد_باكيند_اوث_كونتيكست_ميدليوار_اوث_كونتيكست_ميدليوار` | `tensorboard.backend.auth_context_middleware.AuthContextMiddleware` | دالة |
| `تينسوربورد_باكيند_بروسيس_جراف_بريبار_جراف_فور_وي` | `tensorboard.backend.process_graph.prepare_graph_for_ui` | دالة |
| `تينسوربورد_باكيند_جسون_وتيل_كلينس` | `tensorboard.backend.json_util.Cleanse` | دالة |
| `تينسوربورد_باكيند_سيكوريتي_فاليداتور_ديريكتيف` | `tensorboard.backend.security_validator.Directive` | دالة |
| `تينسوربورد_باكيند_سيكوريتي_فاليداتور_سيكوريتي_فاليداتور_ميدليوار` | `tensorboard.backend.security_validator.SecurityValidatorMiddleware` | دالة |
| `تينسوربورد_باكيند_كلينت_فيتور_أعلام_كلينت_فيتور_أعلام_ميدليوار` | `tensorboard.backend.client_feature_flags.ClientFeatureFlagsMiddleware` | دالة |
| `تينسوربورد_باكيند_مسار_بريفيكس_مسار_بريفيكس_ميدليوار` | `tensorboard.backend.path_prefix.PathPrefixMiddleware` | دالة |
| `تينسوربورد_باكيند_هتب_وتيل_ريسبوند` | `tensorboard.backend.http_util.Respond` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_بلوجين_اسيت_وتيل_بلوجين_ديريكتوري` | `tensorboard.backend.event_processing.plugin_asset_util.PluginDirectory` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_بلوجين_اسيت_وتيل_ريتريف_اسيت` | `tensorboard.backend.event_processing.plugin_asset_util.RetrieveAsset` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_بلوجين_اسيت_وتيل_قائمة_اسيتس` | `tensorboard.backend.event_processing.plugin_asset_util.ListAssets` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_بلوجين_اسيت_وتيل_قائمة_بلوجينس` | `tensorboard.backend.event_processing.plugin_asset_util.ListPlugins` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ديريكتوري_لودير_ديريكتوري_لودير` | `tensorboard.backend.event_processing.directory_loader.DirectoryLoader` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ديريكتوري_لودير_ديريكتوري_لودير_حمّل` | `tensorboard.backend.event_processing.directory_loader.DirectoryLoader.Load` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ديريكتوري_واتشير_ديريكتوري_ديليتيد_خطأ` | `tensorboard.backend.event_processing.directory_watcher.DirectoryDeletedError` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ديريكتوري_واتشير_ديريكتوري_واتشير` | `tensorboard.backend.event_processing.directory_watcher.DirectoryWatcher` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ديريكتوري_واتشير_ديريكتوري_واتشير_اوت_من_وردير_وريتيس_ديتيكتيد` | `tensorboard.backend.event_processing.directory_watcher.DirectoryWatcher.OutOfOrderWritesDetected` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ديريكتوري_واتشير_ديريكتوري_واتشير_حمّل` | `tensorboard.backend.event_processing.directory_watcher.DirectoryWatcher.Load` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ريسيرفوير_ريسيرفوير` | `tensorboard.backend.event_processing.reservoir.Reservoir` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ريسيرفوير_ريسيرفوير_أضف_عنصر` | `tensorboard.backend.event_processing.reservoir.Reservoir.AddItem` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ريسيرفوير_ريسيرفوير_صفّي_عناصر` | `tensorboard.backend.event_processing.reservoir.Reservoir.FilterItems` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ريسيرفوير_ريسيرفوير_عناصر` | `tensorboard.backend.event_processing.reservoir.Reservoir.Items` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_ريسيرفوير_ريسيرفوير_مفاتيح` | `tensorboard.backend.event_processing.reservoir.Reservoir.Keys` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_يو_غلاف_جلب_لوجدير_سوبديريكتوريس` | `tensorboard.backend.event_processing.io_wrapper.GetLogdirSubdirectories` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_يو_غلاف_قائمة_ديريكتوري_ابسولوت` | `tensorboard.backend.event_processing.io_wrapper.ListDirectoryAbsolute` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_يو_غلاف_قائمة_ريكورسيفيلي_فيا_جلوبينج` | `tensorboard.backend.event_processing.io_wrapper.ListRecursivelyViaGlobbing` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_يو_غلاف_قائمة_ريكورسيفيلي_فيا_والكينج` | `tensorboard.backend.event_processing.io_wrapper.ListRecursivelyViaWalking` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_يو_غلاف_مسار_سيباراتور` | `tensorboard.backend.event_processing.io_wrapper.PathSeparator` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_يو_غلاف_هل_تينسور_فلو_يفينتس_ملف` | `tensorboard.backend.event_processing.io_wrapper.IsTensorFlowEventsFile` | دالة |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_يو_غلاف_هل_سوماري_يفينتس_ملف` | `tensorboard.backend.event_processing.io_wrapper.IsSummaryEventsFile` | دالة |
| `تينسوربورد_باكيند_يكسبيريمينت_يد_يكسبيريمينت_يد_ميدليوار` | `tensorboard.backend.experiment_id.ExperimentIdMiddleware` | دالة |
| `تينسوربورد_باكيند_يكسبيريمينتال_بلوجين_يكسبيريمينتال_بلوجين` | `tensorboard.backend.experimental_plugin.ExperimentalPlugin` | دالة |
| `تينسوربورد_باكيند_يمبتي_مسار_ريديريكت_يمبتي_مسار_ريديريكت_ميدليوار` | `tensorboard.backend.empty_path_redirect.EmptyPathRedirectMiddleware` | دالة |
| `تينسوربورد_بلوجين_وتيل_بروتو_إلى_جسون` | `tensorboard.plugin_util.proto_to_json` | دالة |
| `تينسوربورد_بلوجين_وتيل_ساف_هتمل` | `tensorboard.plugin_util.safe_html` | دالة |
| `تينسوربورد_بلوجين_وتيل_كونتيكست` | `tensorboard.plugin_util.context` | دالة |
| `تينسوربورد_بلوجين_وتيل_ماركدون_إلى_ساف_هتمل` | `tensorboard.plugin_util.markdown_to_safe_html` | دالة |
| `تينسوربورد_بلوجين_وتيل_ماركدونس_إلى_ساف_هتمل` | `tensorboard.plugin_util.markdowns_to_safe_html` | دالة |
| `تينسوربورد_بلوجين_وتيل_يكسبيريمينت_يد` | `tensorboard.plugin_util.experiment_id` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_بلوجين` | `tensorboard.plugins.base_plugin.TBPlugin` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_بلوجين_بيانات_بلوجين_ناميس` | `tensorboard.plugins.base_plugin.TBPlugin.data_plugin_names` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_بلوجين_جلب_بلوجين_ابس` | `tensorboard.plugins.base_plugin.TBPlugin.get_plugin_apps` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_بلوجين_فرونتيند_ميتاداتا` | `tensorboard.plugins.base_plugin.TBPlugin.frontend_metadata` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_بلوجين_هل_اكتيف` | `tensorboard.plugins.base_plugin.TBPlugin.is_active` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_كونتيكست` | `tensorboard.plugins.base_plugin.TBContext` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_لودير` | `tensorboard.plugins.base_plugin.TBLoader` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_لودير_حمّل` | `tensorboard.plugins.base_plugin.TBLoader.load` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_لودير_ديفين_أعلام` | `tensorboard.plugins.base_plugin.TBLoader.define_flags` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_TB_لودير_فيكس_أعلام` | `tensorboard.plugins.base_plugin.TBLoader.fix_flags` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_أعلام_خطأ` | `tensorboard.plugins.base_plugin.FlagsError` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_باسيك_لودير` | `tensorboard.plugins.base_plugin.BasicLoader` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_باسيك_لودير_حمّل` | `tensorboard.plugins.base_plugin.BasicLoader.load` | دالة |
| `تينسوربورد_بلوجينس_أساس_بلوجين_فرونتيند_ميتاداتا` | `tensorboard.plugins.base_plugin.FrontendMetadata` | دالة |
| `تينسوربورد_بلوجينس_بروفيل_ريديريكت_بروفيل_ريديريكت_بلوجين_بروفيل_ريديريكت_بلوجين_لودير` | `tensorboard.plugins.profile_redirect.profile_redirect_plugin.ProfileRedirectPluginLoader` | دالة |
| `تينسوربورد_بلوجينس_بروفيل_ريديريكت_بروفيل_ريديريكت_بلوجين_بروفيل_ريديريكت_بلوجين_لودير_حمّل` | `tensorboard.plugins.profile_redirect.profile_redirect_plugin.ProfileRedirectPluginLoader.load` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_اليرتس_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.alerts_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_جراف_معلومات_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.graph_info_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_جراف_وب_معلومات_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.graph_op_info_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_جراف_يكسيكوتيون_بيانات_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.graph_execution_data_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_جراف_يكسيكوتيون_ديجيست_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.graph_execution_digest_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_ساورك_ملف_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.source_file_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_ساورك_ملف_قائمة_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.source_file_list_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_ستاك_فراميس_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.stack_frames_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير_اقرأ_آخر_سكالارس` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider.read_last_scalars` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير_اقرأ_بلوب` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider.read_blob` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير_اقرأ_بلوب_سيكوينسيس` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider.read_blob_sequences` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير_اقرأ_سكالارس` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider.read_scalars` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير_قائمة_بلوب_سيكوينسيس` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider.list_blob_sequences` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير_قائمة_رونس` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider.list_runs` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_لوكال_ديبوجير_V_2_بيانات_بروفيدير_قائمة_سكالارس` | `tensorboard.plugins.debugger_v2.debug_data_provider.LocalDebuggerV2DataProvider.list_scalars` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_يكسيكوتيون_بيانات_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.execution_data_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_يكسيكوتيون_ديجيست_شغّل_تاج_صفّي` | `tensorboard.plugins.debugger_v2.debug_data_provider.execution_digest_run_tag_filter` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_بارس_تينسور_اسم` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.parse_tensor_name` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_أول_يفينت_تيميستامب` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.FirstEventTimestamp` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_اليرتس` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.Alerts` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_بلوجين_شغّل_إلى_تاج_إلى_كونتينت` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.PluginRunToTagToContent` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_جراف_معلومات` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.GraphInfo` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_جراف_وب_معلومات` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.GraphOpInfo` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_جراف_يكسيكوتيون_بيانات` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.GraphExecutionData` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_جراف_يكسيكوتيون_ديجيستس` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.GraphExecutionDigests` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_رونس` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.Runs` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_ساورك_أسطر` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.SourceLines` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_ساورك_ملف_قائمة` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.SourceFileList` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_ستاك_فراميس` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.StackFrames` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_يكسيكوتيون_بيانات` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.ExecutionData` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_ديبوجير_V_2_يفينت_مولتيبليكسير_يكسيكوتيون_ديجيستس` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DebuggerV2EventMultiplexer.ExecutionDigests` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_شغّل_ريبيتيدلي_ين_باكجراوند` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.run_repeatedly_in_background` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_جلب_بلوجين_ابس` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.get_plugin_apps` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_اليرتس` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_alerts` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_جراف_معلومات` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_graph_info` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_جراف_وب_معلومات` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_graph_op_info` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_جراف_يكسيكوتيون_بيانات` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_graph_execution_data` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_جراف_يكسيكوتيون_ديجيستس` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_graph_execution_digests` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_رونس` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_runs` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_ساورك_فيليس_قائمة` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_source_files_list` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_ساورك_ملف` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_source_file` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_ستاك_فراميس` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_stack_frames` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_يكسيكوتيون_بيانات` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_execution_data` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_سيرف_يكسيكوتيون_ديجيستس` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.serve_execution_digests` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_فرونتيند_ميتاداتا` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.frontend_metadata` | دالة |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوجير_ف_2_بلوجين_ديبوجير_V_2_بلوجين_هل_اكتيف` | `tensorboard.plugins.debugger_v2.debugger_v2_plugin.DebuggerV2Plugin.is_active` | دالة |
| `تينسوربورد_بلوجينس_ديستريبوتيون_كومبريسور_كومبريس_هيستوجرام` | `tensorboard.plugins.distribution.compressor.compress_histogram` | دالة |
| `تينسوربورد_بلوجينس_ديستريبوتيون_كومبريسور_كومبريس_هيستوجرام_بروتو` | `tensorboard.plugins.distribution.compressor.compress_histogram_proto` | دالة |
| `تينسوربورد_بلوجينس_ديستريبوتيون_كومبريسور_كومبريسيد_هيستوجرام_قيمة` | `tensorboard.plugins.distribution.compressor.CompressedHistogramValue` | دالة |
| `تينسوربورد_بلوجينس_ديستريبوتيون_كومبريسور_كومبريسيد_هيستوجرام_قيمة_اس_صف` | `tensorboard.plugins.distribution.compressor.CompressedHistogramValue.as_tuple` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين` | `tensorboard.plugins.core.core_plugin.CorePlugin` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_جلب_بلوجين_ابس` | `tensorboard.plugins.core.core_plugin.CorePlugin.get_plugin_apps` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_جلب_ريساورك_ابس` | `tensorboard.plugins.core.core_plugin.CorePlugin.get_resource_apps` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_قائمة_يكسبيريمينتس_يمبل` | `tensorboard.plugins.core.core_plugin.CorePlugin.list_experiments_impl` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_لودير` | `tensorboard.plugins.core.core_plugin.CorePluginLoader` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_لودير_حمّل` | `tensorboard.plugins.core.core_plugin.CorePluginLoader.load` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_لودير_ديفين_أعلام` | `tensorboard.plugins.core.core_plugin.CorePluginLoader.define_flags` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_لودير_فيكس_أعلام` | `tensorboard.plugins.core.core_plugin.CorePluginLoader.fix_flags` | دالة |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_كور_بلوجين_هل_اكتيف` | `tensorboard.plugins.core.core_plugin.CorePlugin.is_active` | دالة |
| `تينسوربورد_بلوجينس_هبارامس_جسون_فورمات_كومبات_هل_سيرياليزابل_قيمة` | `tensorboard.plugins.hparams.json_format_compat.is_serializable_value` | دالة |
| `تينسوربورد_بلوجينس_هبارامس_خطأ_H_بارامس_خطأ` | `tensorboard.plugins.hparams.error.HParamsError` | دالة |
| `تينسوربورد_بلوجينس_هبارامس_دونلود_بيانات_اوتبوت_فورمات` | `tensorboard.plugins.hparams.download_data.OutputFormat` | دالة |
| `تينسوربورد_بلوجينس_هبارامس_دونلود_بيانات_هاندلير` | `tensorboard.plugins.hparams.download_data.Handler` | دالة |
| `تينسوربورد_بلوجينس_هبارامس_دونلود_بيانات_هاندلير_شغّل` | `tensorboard.plugins.hparams.download_data.Handler.run` | دالة |
| `تينسوربورد_بلوجينس_ويت_ريديريكت_ويت_ريديريكت_بلوجين_WIT_ريديريكت_بلوجين_لودير` | `tensorboard.plugins.wit_redirect.wit_redirect_plugin.WITRedirectPluginLoader` | دالة |
| `تينسوربورد_بلوجينس_ويت_ريديريكت_ويت_ريديريكت_بلوجين_WIT_ريديريكت_بلوجين_لودير_حمّل` | `tensorboard.plugins.wit_redirect.wit_redirect_plugin.WITRedirectPluginLoader.load` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بلوب_تسلسل_داتوم` | `tensorboard.data.provider.BlobSequenceDatum` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بلوب_تسلسل_وقت_سيريس` | `tensorboard.data.provider.BlobSequenceTimeSeries` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بلوب_ريفيرينك` | `tensorboard.data.provider.BlobReference` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير` | `tensorboard.data.provider.DataProvider` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_اقرأ_آخر_سكالارس` | `tensorboard.data.provider.DataProvider.read_last_scalars` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_اقرأ_بلوب` | `tensorboard.data.provider.DataProvider.read_blob` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_اقرأ_بلوب_سيكوينسيس` | `tensorboard.data.provider.DataProvider.read_blob_sequences` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_اقرأ_تينسورس` | `tensorboard.data.provider.DataProvider.read_tensors` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_اقرأ_سكالارس` | `tensorboard.data.provider.DataProvider.read_scalars` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_اقرأ_هيبيرباراميتيرس` | `tensorboard.data.provider.DataProvider.read_hyperparameters` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_قائمة_بلوب_سيكوينسيس` | `tensorboard.data.provider.DataProvider.list_blob_sequences` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_قائمة_بلوجينس` | `tensorboard.data.provider.DataProvider.list_plugins` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_قائمة_تينسورس` | `tensorboard.data.provider.DataProvider.list_tensors` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_قائمة_رونس` | `tensorboard.data.provider.DataProvider.list_runs` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_قائمة_سكالارس` | `tensorboard.data.provider.DataProvider.list_scalars` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_قائمة_هيبيرباراميتيرس` | `tensorboard.data.provider.DataProvider.list_hyperparameters` | دالة |
| `تينسوربورد_بيانات_بروفيدير_بيانات_بروفيدير_يكسبيريمينت_ميتاداتا` | `tensorboard.data.provider.DataProvider.experiment_metadata` | دالة |
| `تينسوربورد_بيانات_بروفيدير_تينسور_داتوم` | `tensorboard.data.provider.TensorDatum` | دالة |
| `تينسوربورد_بيانات_بروفيدير_تينسور_وقت_سيريس` | `tensorboard.data.provider.TensorTimeSeries` | دالة |
| `تينسوربورد_بيانات_بروفيدير_سكالار_داتوم` | `tensorboard.data.provider.ScalarDatum` | دالة |
| `تينسوربورد_بيانات_بروفيدير_سكالار_وقت_سيريس` | `tensorboard.data.provider.ScalarTimeSeries` | دالة |
| `تينسوربورد_بيانات_بروفيدير_شغّل` | `tensorboard.data.provider.Run` | دالة |
| `تينسوربورد_بيانات_بروفيدير_شغّل_تاج_صفّي` | `tensorboard.data.provider.RunTagFilter` | دالة |
| `تينسوربورد_بيانات_بروفيدير_قائمة_هيبيرباراميتيرس_نتيجة` | `tensorboard.data.provider.ListHyperparametersResult` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير` | `tensorboard.data.provider.Hyperparameter` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_دومين_نوع` | `tensorboard.data.provider.HyperparameterDomainType` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_رتّب` | `tensorboard.data.provider.HyperparameterSort` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_رتّب_ديريكتيون` | `tensorboard.data.provider.HyperparameterSortDirection` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_سيسيون_جمّع` | `tensorboard.data.provider.HyperparameterSessionGroup` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_سيسيون_شغّل` | `tensorboard.data.provider.HyperparameterSessionRun` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_صفّي` | `tensorboard.data.provider.HyperparameterFilter` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_صفّي_نوع` | `tensorboard.data.provider.HyperparameterFilterType` | دالة |
| `تينسوربورد_بيانات_بروفيدير_هيبيرباراميتير_قيمة` | `tensorboard.data.provider.HyperparameterValue` | دالة |
| `تينسوربورد_بيانات_بروفيدير_يكسبيريمينت_ميتاداتا` | `tensorboard.data.provider.ExperimentMetadata` | دالة |
| `تينسوربورد_بيانات_ينجيستير_بيانات_ينجيستير` | `tensorboard.data.ingester.DataIngester` | دالة |
| `تينسوربورد_بيانات_ينجيستير_بيانات_ينجيستير_بدء` | `tensorboard.data.ingester.DataIngester.start` | دالة |
| `تينسوربورد_حمّل_يبيثون_يكستينسيون` | `tensorboard.load_ipython_extension` | دالة |
| `تينسوربورد_كسول_كسول_حمّل` | `tensorboard.lazy.lazy_load` | دالة |
| `تينسوربورد_كونتيكست_ريكويست_كونتيكست` | `tensorboard.context.RequestContext` | دالة |
| `تينسوربورد_كونتيكست_ريكويست_كونتيكست_ريبلاك` | `tensorboard.context.RequestContext.replace` | دالة |
| `تينسوربورد_كونتيكست_ضبط_ين_ينفيرون` | `tensorboard.context.set_in_environ` | دالة |
| `تينسوربورد_كونتيكست_فروم_ينفيرون` | `tensorboard.context.from_environ` | دالة |
| `تينسوربورد_ماناجير_احذف_معلومات_ملف` | `tensorboard.manager.remove_info_file` | دالة |
| `تينسوربورد_ماناجير_اكتب_معلومات_ملف` | `tensorboard.manager.write_info_file` | دالة |
| `تينسوربورد_ماناجير_بدء` | `tensorboard.manager.start` | دالة |
| `تينسوربورد_ماناجير_بدء_تيميد_اوت` | `tensorboard.manager.StartTimedOut` | دالة |
| `تينسوربورد_ماناجير_بدء_ريوسيد` | `tensorboard.manager.StartReused` | دالة |
| `تينسوربورد_ماناجير_بدء_فيليد` | `tensorboard.manager.StartFailed` | دالة |
| `تينسوربورد_ماناجير_بدء_لاونتشيد` | `tensorboard.manager.StartLaunched` | دالة |
| `تينسوربورد_ماناجير_بدء_يكسيك_فيليد` | `tensorboard.manager.StartExecFailed` | دالة |
| `تينسوربورد_ماناجير_بيانات_ساورك_فروم_معلومات` | `tensorboard.manager.data_source_from_info` | دالة |
| `تينسوربورد_ماناجير_تينسور_بورد_معلومات` | `tensorboard.manager.TensorBoardInfo` | دالة |
| `تينسوربورد_ماناجير_جلب_كل` | `tensorboard.manager.get_all` | دالة |
| `تينسوربورد_ماناجير_ذاكرة_مؤقتة_مفتاح` | `tensorboard.manager.cache_key` | دالة |
| `تينسوربورد_مين_ليب_جلوبال_ينيت` | `tensorboard.main_lib.global_init` | دالة |
| `تينسوربورد_نوتيبوك_بدء` | `tensorboard.notebook.start` | دالة |
| `تينسوربورد_نوتيبوك_حمّل_يبيثون_يكستينسيون` | `tensorboard.notebook.load_ipython_extension` | دالة |
| `تينسوربورد_نوتيبوك_ديسبلي` | `tensorboard.notebook.display` | دالة |
| `تينسوربورد_نوتيبوك_قائمة` | `tensorboard.notebook.list` | دالة |
| `تينسوربورد_وتيل_بلاتفورم_وتيل_ريداهيد_ملف_مسار` | `tensorboard.util.platform_util.readahead_file_path` | دالة |
| `تينسوربورد_وتيل_تب_تسجيل_جلب_لوجير` | `tensorboard.util.tb_logging.get_logger` | دالة |
| `تينسوربورد_وتيل_تيمينج_سجل_لاتينسي` | `tensorboard.util.timing.log_latency` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_استدعاء_ويث_ريتريس` | `tensorboard.util.grpc_util.call_with_retries` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_اسينك_استدعاء_فوتور` | `tensorboard.util.grpc_util.AsyncCallFuture` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_اسينك_استدعاء_فوتور_نتيجة` | `tensorboard.util.grpc_util.AsyncCallFuture.result` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_اسينك_استدعاء_ويث_ريتريس` | `tensorboard.util.grpc_util.async_call_with_retries` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_تشانيل_كريدس_نوع` | `tensorboard.util.grpc_util.ChannelCredsType` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_تشانيل_كريدس_نوع_تشانيل_إعداد` | `tensorboard.util.grpc_util.ChannelCredsType.channel_config` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_تشانيل_كريدس_نوع_تشويسيس` | `tensorboard.util.grpc_util.ChannelCredsType.choices` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_فيرسيون_ميتاداتا` | `tensorboard.util.grpc_util.version_metadata` | دالة |
| `تينسوربورد_وتيل_جربك_وتيل_يكستراكت_فيرسيون` | `tensorboard.util.grpc_util.extract_version` | دالة |
| `تينسوربورد_وتيل_كسول_تينسور_كريتور_كسول_تينسور_كريتور` | `tensorboard.util.lazy_tensor_creator.LazyTensorCreator` | دالة |
| `تينسوربورد_وتيل_وب_يفالواتور_بيرسيستينت_وب_يفالواتور` | `tensorboard.util.op_evaluator.PersistentOpEvaluator` | دالة |
| `تينسوربورد_وتيل_وب_يفالواتور_بيرسيستينت_وب_يفالواتور_شغّل` | `tensorboard.util.op_evaluator.PersistentOpEvaluator.run` | دالة |
| `تينسوربورد_وتيل_وب_يفالواتور_بيرسيستينت_وب_يفالواتور_ينيتياليز_جراف` | `tensorboard.util.op_evaluator.PersistentOpEvaluator.initialize_graph` | دالة |
| `تينسوربورد_وتيل_يمج_ميم_نوع_ديتيكتور_فروم_بايتات` | `tensorboard.util.img_mime_type_detector.from_bytes` | دالة |
| `تينسوربورد_وتيل_يو_وتيل_هل_كلاود_مسار` | `tensorboard.util.io_util.IsCloudPath` | دالة |
| `تينسوربورد_يرورس_بوبليك_خطأ` | `tensorboard.errors.PublicError` | دالة |
| `تينسوربورد_يرورس_بيرميسيون_دينيد_خطأ` | `tensorboard.errors.PermissionDeniedError` | دالة |
| `تينسوربورد_يرورس_نوت_فاوند_خطأ` | `tensorboard.errors.NotFoundError` | دالة |
| `تينسوربورد_يرورس_وناوثينتيكاتيد_خطأ` | `tensorboard.errors.UnauthenticatedError` | دالة |
| `تينسوربورد_يرورس_ينفاليد_ارجومينت_خطأ` | `tensorboard.errors.InvalidArgumentError` | دالة |
| `تينسوربورد_باكيند_ابليكاتيون_DATA_بريفيكس` | `tensorboard.backend.application.DATA_PREFIX` | ثابت |
| `تينسوربورد_باكيند_ابليكاتيون_بلوجين_ENTRY_ROUTE` | `tensorboard.backend.application.PLUGIN_ENTRY_ROUTE` | ثابت |
| `تينسوربورد_باكيند_ابليكاتيون_بلوجين_بريفيكس` | `tensorboard.backend.application.PLUGIN_PREFIX` | ثابت |
| `تينسوربورد_باكيند_ابليكاتيون_بلوجينس_ليستينج_ROUTE` | `tensorboard.backend.application.PLUGINS_LISTING_ROUTE` | ثابت |
| `تينسوربورد_باكيند_ابليكاتيون_يكسبيريمينتال_بلوجينس_QUERY_PARAM` | `tensorboard.backend.application.EXPERIMENTAL_PLUGINS_QUERY_PARAM` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_AUDIO` | `tensorboard.backend.event_processing.tag_types.AUDIO` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_GRAPH` | `tensorboard.backend.event_processing.tag_types.GRAPH` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_META_GRAPH` | `tensorboard.backend.event_processing.tag_types.META_GRAPH` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_RUN_ميتاداتا` | `tensorboard.backend.event_processing.tag_types.RUN_METADATA` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_تينسورس` | `tensorboard.backend.event_processing.tag_types.TENSORS` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_سكالارس` | `tensorboard.backend.event_processing.tag_types.SCALARS` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_كومبريسيد_هيستوجرامس` | `tensorboard.backend.event_processing.tag_types.COMPRESSED_HISTOGRAMS` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_هيستوجرامس` | `tensorboard.backend.event_processing.tag_types.HISTOGRAMS` | ثابت |
| `تينسوربورد_باكيند_يفينت_بروسيسينج_تاج_أنواع_يماجيس` | `tensorboard.backend.event_processing.tag_types.IMAGES` | ثابت |
| `تينسوربورد_باكيند_يكسبيريمينت_يد_WSGI_ينفيرون_KEY` | `tensorboard.backend.experiment_id.WSGI_ENVIRON_KEY` | ثابت |
| `تينسوربورد_بلوجينس_جراف_ميتاداتا_RUN_GRAPH_NAME` | `tensorboard.plugins.graph.metadata.RUN_GRAPH_NAME` | ثابت |
| `تينسوربورد_بلوجينس_جراف_ميتاداتا_بلوجين_NAME` | `tensorboard.plugins.graph.metadata.PLUGIN_NAME` | ثابت |
| `تينسوربورد_بلوجينس_جراف_ميتاداتا_بلوجين_NAME_KERAS_MODEL` | `tensorboard.plugins.graph.metadata.PLUGIN_NAME_KERAS_MODEL` | ثابت |
| `تينسوربورد_بلوجينس_جراف_ميتاداتا_بلوجين_NAME_RUN_ميتاداتا` | `tensorboard.plugins.graph.metadata.PLUGIN_NAME_RUN_METADATA` | ثابت |
| `تينسوربورد_بلوجينس_جراف_ميتاداتا_بلوجين_NAME_RUN_ميتاداتا_WITH_GRAPH` | `tensorboard.plugins.graph.metadata.PLUGIN_NAME_RUN_METADATA_WITH_GRAPH` | ثابت |
| `تينسوربورد_بلوجينس_جراف_ميتاداتا_بلوجين_NAME_تاجيد_RUN_ميتاداتا` | `tensorboard.plugins.graph.metadata.PLUGIN_NAME_TAGGED_RUN_METADATA` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_GRAPH_INFO_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.GRAPH_INFO_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_GRAPH_OP_INFO_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.GRAPH_OP_INFO_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_GRAPH_يكسيكوتيون_DATA_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.GRAPH_EXECUTION_DATA_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_GRAPH_يكسيكوتيون_ديجيستس_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.GRAPH_EXECUTION_DIGESTS_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_STACK_فراميس_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.STACK_FRAMES_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_اليرتس_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.ALERTS_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_بلوجين_NAME` | `tensorboard.plugins.debugger_v2.debug_data_provider.PLUGIN_NAME` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_ساورك_FILE_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.SOURCE_FILE_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_ساورك_FILE_LIST_BLOB_TAG` | `tensorboard.plugins.debugger_v2.debug_data_provider.SOURCE_FILE_LIST_BLOB_TAG` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_يكسيكوتيون_DATA_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.EXECUTION_DATA_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_بروفيدير_يكسيكوتيون_ديجيستس_BLOB_TAG_بريفيكس` | `tensorboard.plugins.debugger_v2.debug_data_provider.EXECUTION_DIGESTS_BLOB_TAG_PREFIX` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_افتراضي_PER_TYPE_ALERT_LIMIT` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DEFAULT_PER_TYPE_ALERT_LIMIT` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_افتراضي_ديبوجير_RUN_NAME` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DEFAULT_DEBUGGER_RUN_NAME` | ثابت |
| `تينسوربورد_بلوجينس_ديبوجير_ف_2_ديبوج_بيانات_مولتيبليكسير_افتراضي_ريلود_ينتيرفال_SEC` | `tensorboard.plugins.debugger_v2.debug_data_multiplexer.DEFAULT_RELOAD_INTERVAL_SEC` | ثابت |
| `تينسوربورد_بلوجينس_ديستريبوتيون_ميتاداتا_بلوجين_NAME` | `tensorboard.plugins.distribution.metadata.PLUGIN_NAME` | ثابت |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_JS_CACHE_يكسبيراتيون_IN_SECS` | `tensorboard.plugins.core.core_plugin.JS_CACHE_EXPIRATION_IN_SECS` | ثابت |
| `تينسوربورد_بلوجينس_كور_كور_بلوجين_افتراضي_PORT` | `tensorboard.plugins.core.core_plugin.DEFAULT_PORT` | ثابت |
| `تينسوربورد_بلوجينس_ميتريكس_ميتاداتا_بلوجين_NAME` | `tensorboard.plugins.metrics.metadata.PLUGIN_NAME` | ثابت |
| `تينسوربورد_بلوجينس_هبارامس_دونلود_بيانات_اوتبوت_فورمات_CSV` | `tensorboard.plugins.hparams.download_data.OutputFormat.CSV` | ثابت |
| `تينسوربورد_بلوجينس_هبارامس_دونلود_بيانات_اوتبوت_فورمات_JSON` | `tensorboard.plugins.hparams.download_data.OutputFormat.JSON` | ثابت |
| `تينسوربورد_بلوجينس_هبارامس_دونلود_بيانات_اوتبوت_فورمات_LATEX` | `tensorboard.plugins.hparams.download_data.OutputFormat.LATEX` | ثابت |
| `تينسوربورد_فيرسيون_فيرسيون` | `tensorboard.version.VERSION` | ثابت |
