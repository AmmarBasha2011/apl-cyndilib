Last updated: 2026-12-20

# مكتبة cyndilib للغة APL

مكتبة cyndilib للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `cyndilib`.

## التثبيت

```
عمار مكتبة تحميل cyndilib
```

أو من داخل مشروعك:

```apl
استورد cyndilib
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `cyndilib`، فلازم تكون متسطبة:

```
pip install cyndilib
```

## الكلمات اللي بتضيفها

**282 عنصراً عربياً** (الدوال: 267، الثوابت: 15).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك` | `cyndilib.audio_reference.AudioReference` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير` | `cyndilib.audio_reference.AudioReferenceConverter` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير_إلى_ندي_اري` | `cyndilib.audio_reference.AudioReferenceConverter.to_ndi_array` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير_إلى_وثير` | `cyndilib.audio_reference.AudioReferenceConverter.to_other` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير_إلى_وثير_اري` | `cyndilib.audio_reference.AudioReferenceConverter.to_other_array` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير_إلى_وثير_اري_ين_بلاك` | `cyndilib.audio_reference.AudioReferenceConverter.to_other_array_in_place` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير_فروم_ندي_اري` | `cyndilib.audio_reference.AudioReferenceConverter.from_ndi_array` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير_كالك_امبليتود` | `cyndilib.audio_reference.AudioReferenceConverter.calc_amplitude` | دالة |
| `سيندي_ليب_اوديو_ريفيرينك_اوديو_ريفيرينك_كونفيرتير_كالك_د_B` | `cyndilib.audio_reference.AudioReferenceConverter.calc_dB` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام` | `cyndilib.audio_frame.AudioRecvFrame` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_جلب_اقرأ_بيانات` | `cyndilib.audio_frame.AudioRecvFrame.get_read_data` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_جلب_اقرأ_شاب` | `cyndilib.audio_frame.AudioRecvFrame.get_read_shape` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_جلب_اقرأ_طول` | `cyndilib.audio_frame.AudioRecvFrame.get_read_length` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_جلب_بوفير_ديبث` | `cyndilib.audio_frame.AudioRecvFrame.get_buffer_depth` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_جلب_فرام_تيميستامبس` | `cyndilib.audio_frame.AudioRecvFrame.get_frame_timestamps` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_جلب_كل_اقرأ_بيانات` | `cyndilib.audio_frame.AudioRecvFrame.get_all_read_data` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_فيل_اقرأ_بيانات` | `cyndilib.audio_frame.AudioRecvFrame.fill_read_data` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_ريكف_فرام_فيل_كل_اقرأ_بيانات` | `cyndilib.audio_frame.AudioRecvFrame.fill_all_read_data` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_سيند_فرام` | `cyndilib.audio_frame.AudioSendFrame` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_سيند_فرام_اكتب_بيانات` | `cyndilib.audio_frame.AudioSendFrame.write_data` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_سيند_فرام_جلب_اكتب_افيلابل` | `cyndilib.audio_frame.AudioSendFrame.get_write_available` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_سيند_فرام_ديستروي` | `cyndilib.audio_frame.AudioSendFrame.destroy` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_سيند_فرام_ضبط_أقصى_نوم_سامبليس` | `cyndilib.audio_frame.AudioSendFrame.set_max_num_samples` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_فرام` | `cyndilib.audio_frame.AudioFrame` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_فرام_تزامن` | `cyndilib.audio_frame.AudioFrameSync` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_فرام_تزامن_جلب_اري` | `cyndilib.audio_frame.AudioFrameSync.get_array` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_فرام_جلب_تيميستامب_بوسيكس` | `cyndilib.audio_frame.AudioFrame.get_timestamp_posix` | دالة |
| `سيندي_ليب_اوديو_فرام_اوديو_فرام_جلب_تيميكود_بوسيكس` | `cyndilib.audio_frame.AudioFrame.get_timecode_posix` | دالة |
| `سيندي_ليب_جلب_تضمين` | `cyndilib.get_include` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير` | `cyndilib.discovery.base_listener.BaseListener` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_أغلق` | `cyndilib.discovery.base_listener.BaseListener.close` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_احذف_بير_رد_نداء` | `cyndilib.discovery.base_listener.BaseListener.remove_peer_callback` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_احذف_يفينت_رد_نداء` | `cyndilib.discovery.base_listener.BaseListener.remove_event_callback` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_افتح` | `cyndilib.discovery.base_listener.BaseListener.open` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_انتظار_فور_بير_تشانج` | `cyndilib.discovery.base_listener.BaseListener.wait_for_peer_change` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_جلب` | `cyndilib.discovery.base_listener.BaseListener.get` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_جلب_بير` | `cyndilib.discovery.base_listener.BaseListener.get_peer` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_جلب_بيرس` | `cyndilib.discovery.base_listener.BaseListener.get_peers` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_جلب_ورل_ادريس` | `cyndilib.discovery.base_listener.BaseListener.get_url_address` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_جلب_يفينتس` | `cyndilib.discovery.base_listener.BaseListener.get_events` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_سوبسكريب` | `cyndilib.discovery.base_listener.BaseListener.subscribe` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_ضبط_بير_رد_نداء` | `cyndilib.discovery.base_listener.BaseListener.set_peer_callback` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_ضبط_يفينت_رد_نداء` | `cyndilib.discovery.base_listener.BaseListener.set_event_callback` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_عناصر` | `cyndilib.discovery.base_listener.BaseListener.items` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_قيم` | `cyndilib.discovery.base_listener.BaseListener.values` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_مفاتيح` | `cyndilib.discovery.base_listener.BaseListener.keys` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_هل_افتح` | `cyndilib.discovery.base_listener.BaseListener.is_open` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_هل_كونيكتيد` | `cyndilib.discovery.base_listener.BaseListener.is_connected` | دالة |
| `سيندي_ليب_ديسكوفيري_أساس_ليستينير_أساس_ليستينير_ونسوبسكريب` | `cyndilib.discovery.base_listener.BaseListener.unsubscribe` | دالة |
| `سيندي_ليب_ديسكوفيري_أنواع_ديسكوفيريد_ريسيفير` | `cyndilib.discovery.types.DiscoveredReceiver` | دالة |
| `سيندي_ليب_ديسكوفيري_أنواع_ديسكوفيريد_سيندير` | `cyndilib.discovery.types.DiscoveredSender` | دالة |
| `سيندي_ليب_ديسكوفيري_أنواع_ريسيف_ليستينير_يفينت` | `cyndilib.discovery.types.ReceiveListenerEvent` | دالة |
| `سيندي_ليب_ديسكوفيري_أنواع_سيند_ليستينير_يفينت` | `cyndilib.discovery.types.SendListenerEvent` | دالة |
| `سيندي_ليب_ديسكوفيري_أنواع_ليستينير_يفينت` | `cyndilib.discovery.types.ListenerEvent` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ريكف_ليستينير` | `cyndilib.discovery.async_listeners.AsyncRecvListener` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_سيند_ليستينير` | `cyndilib.discovery.async_listeners.AsyncSendListener` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس` | `cyndilib.discovery.async_listeners.AsyncListenerBase` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_أغلق` | `cyndilib.discovery.async_listeners.AsyncListenerBase.close` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_افتح` | `cyndilib.discovery.async_listeners.AsyncListenerBase.open` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_انتظار_فور_بير_يفينت` | `cyndilib.discovery.async_listeners.AsyncListenerBase.wait_for_peer_event` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_انتظار_فور_ليستينير_يفينت` | `cyndilib.discovery.async_listeners.AsyncListenerBase.wait_for_listener_event` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_بير_يفينتس` | `cyndilib.discovery.async_listeners.AsyncListenerBase.peer_events` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_جلب` | `cyndilib.discovery.async_listeners.AsyncListenerBase.get` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_جلب_بير` | `cyndilib.discovery.async_listeners.AsyncListenerBase.get_peer` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_جلب_ورل_ادريس` | `cyndilib.discovery.async_listeners.AsyncListenerBase.get_url_address` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_سوبسكريب` | `cyndilib.discovery.async_listeners.AsyncListenerBase.subscribe` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_عناصر` | `cyndilib.discovery.async_listeners.AsyncListenerBase.items` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_قيم` | `cyndilib.discovery.async_listeners.AsyncListenerBase.values` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_ليستينير_يفينتس` | `cyndilib.discovery.async_listeners.AsyncListenerBase.listener_events` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_مفاتيح` | `cyndilib.discovery.async_listeners.AsyncListenerBase.keys` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_هل_افتح` | `cyndilib.discovery.async_listeners.AsyncListenerBase.is_open` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_هل_كونيكتيد` | `cyndilib.discovery.async_listeners.AsyncListenerBase.is_connected` | دالة |
| `سيندي_ليب_ديسكوفيري_اسينك_ليستينيرس_اسينك_ليستينير_أساس_ونسوبسكريب` | `cyndilib.discovery.async_listeners.AsyncListenerBase.unsubscribe` | دالة |
| `سيندي_ليب_ديسكوفيري_ريكف_ليستينير_ريكف_ليستينير` | `cyndilib.discovery.recv_listener.RecvListener` | دالة |
| `سيندي_ليب_ديسكوفيري_سيتينجس_ريسيف_ادفيرتيسير_سيتينجس` | `cyndilib.discovery.settings.ReceiveAdvertiserSettings` | دالة |
| `سيندي_ليب_ديسكوفيري_سيتينجس_ريسيف_ادفيرتيسير_سيتينجس_فول` | `cyndilib.discovery.settings.ReceiveAdvertiserSettingsFull` | دالة |
| `سيندي_ليب_ديسكوفيري_سيتينجس_سيند_ادفيرتيسير_سيتينجس` | `cyndilib.discovery.settings.SendAdvertiserSettings` | دالة |
| `سيندي_ليب_ديسكوفيري_سيتينجس_سيند_ادفيرتيسير_سيتينجس_فول` | `cyndilib.discovery.settings.SendAdvertiserSettingsFull` | دالة |
| `سيندي_ليب_ديسكوفيري_سيند_ليستينير_سيند_ليستينير` | `cyndilib.discovery.send_listener.SendListener` | دالة |
| `سيندي_ليب_ديسكوفيري_شغّل_سيرفير_بلاتفورم` | `cyndilib.discovery.run_server.Platform` | دالة |
| `سيندي_ليب_ديسكوفيري_شغّل_سيرفير_بلاتفورم_كورينت` | `cyndilib.discovery.run_server.Platform.current` | دالة |
| `سيندي_ليب_ديسكوفيري_شغّل_سيرفير_جلب_شغّل_سيرفير_مسار` | `cyndilib.discovery.run_server.get_run_server_path` | دالة |
| `سيندي_ليب_ديسكوفيري_شغّل_سيرفير_شغّل` | `cyndilib.discovery.run_server.run` | دالة |
| `سيندي_ليب_ديسكوفيري_يكسيبتيونس_ديسكوفيري_سيرفير_نوت_فاوند_خطأ` | `cyndilib.discovery.exceptions.DiscoveryServerNotFoundError` | دالة |
| `سيندي_ليب_ديسكوفيري_يكسيبتيونس_ديسكوفيري_سيرفير_ونافيلابل_خطأ` | `cyndilib.discovery.exceptions.DiscoveryServerUnavailableError` | دالة |
| `سيندي_ليب_ديسكوفيري_يكسيبتيونس_ينفاليد_حالة_خطأ` | `cyndilib.discovery.exceptions.InvalidStateError` | دالة |
| `سيندي_ليب_راوتير_راوتير` | `cyndilib.router.Router` | دالة |
| `سيندي_ليب_راوتير_راوتير_أغلق` | `cyndilib.router.Router.close` | دالة |
| `سيندي_ليب_راوتير_راوتير_افتح` | `cyndilib.router.Router.open` | دالة |
| `سيندي_ليب_راوتير_راوتير_جلب_نوم_كونيكتيونس` | `cyndilib.router.Router.get_num_connections` | دالة |
| `سيندي_ليب_راوتير_راوتير_راوتينج_امسح` | `cyndilib.router.Router.routing_clear` | دالة |
| `سيندي_ليب_راوتير_راوتير_راوتينج_تشانج` | `cyndilib.router.Router.routing_change` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس` | `cyndilib.router.RoutingMatrix` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_أضف_راوتير` | `cyndilib.router.RoutingMatrix.add_router` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_أضف_راوتير_حسب_اسم` | `cyndilib.router.RoutingMatrix.add_router_by_name` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_أغلق` | `cyndilib.router.RoutingMatrix.close` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_احذف_راوتير` | `cyndilib.router.RoutingMatrix.remove_router` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_احذف_راوتير_حسب_اسم` | `cyndilib.router.RoutingMatrix.remove_router_by_name` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_افتح` | `cyndilib.router.RoutingMatrix.open` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_امسح_راوت` | `cyndilib.router.RoutingMatrix.clear_route` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_جلب_راوتير_حسب_اسم` | `cyndilib.router.RoutingMatrix.get_router_by_name` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_جلب_راوتينج_تابل` | `cyndilib.router.RoutingMatrix.get_routing_table` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_راوتير_يكسيستس` | `cyndilib.router.RoutingMatrix.router_exists` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_ضبط_راوتينج_تابل` | `cyndilib.router.RoutingMatrix.set_routing_table` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_ضبط_فيندير_رد_نداء` | `cyndilib.router.RoutingMatrix.set_finder_callback` | دالة |
| `سيندي_ليب_راوتير_راوتينج_ماتريكس_ماك_راوت` | `cyndilib.router.RoutingMatrix.make_route` | دالة |
| `سيندي_ليب_رد_نداء_رد_نداء` | `cyndilib.callback.Callback` | دالة |
| `سيندي_ليب_رد_نداء_ضعيف_ميثود` | `cyndilib.callback.WeakMethod` | دالة |
| `سيندي_ليب_ريسيفير_PTZ` | `cyndilib.receiver.PTZ` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_اوتوفوكوس` | `cyndilib.receiver.PTZ.autofocus` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_بان` | `cyndilib.receiver.PTZ.pan` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_بان_اند_تيلت` | `cyndilib.receiver.PTZ.pan_and_tilt` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_تيلت` | `cyndilib.receiver.PTZ.tilt` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ريكال_بريسيت` | `cyndilib.receiver.PTZ.recall_preset` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_زوم` | `cyndilib.receiver.PTZ.zoom` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ستور_بريسيت` | `cyndilib.receiver.PTZ.store_preset` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ضبط_بان_اند_تيلت_قيم` | `cyndilib.receiver.PTZ.set_pan_and_tilt_values` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ضبط_زوم_ليفيل` | `cyndilib.receiver.PTZ.set_zoom_level` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ضبط_فوكوس` | `cyndilib.receiver.PTZ.set_focus` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ضبط_وهيت_بالانك` | `cyndilib.receiver.PTZ.set_white_balance` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ضبط_يكسبوسور_فين` | `cyndilib.receiver.PTZ.set_exposure_fine` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_ضبط_يكسبوسور_كورس` | `cyndilib.receiver.PTZ.set_exposure_coarse` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_فوكوس` | `cyndilib.receiver.PTZ.focus` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_وهيت_بالانك_اوتدور` | `cyndilib.receiver.PTZ.white_balance_outdoor` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_وهيت_بالانك_اوتو` | `cyndilib.receiver.PTZ.white_balance_auto` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_وهيت_بالانك_ونيشوت` | `cyndilib.receiver.PTZ.white_balance_oneshot` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_وهيت_بالانك_يندور` | `cyndilib.receiver.PTZ.white_balance_indoor` | دالة |
| `سيندي_ليب_ريسيفير_PTZ_يكسبوسور_اوتو` | `cyndilib.receiver.PTZ.exposure_auto` | دالة |
| `سيندي_ليب_ريسيفير_ريسيف_فرام_نوع` | `cyndilib.receiver.ReceiveFrameType` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير` | `cyndilib.receiver.Receiver` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_جلب_ادفيرتيسير_سيتينجس` | `cyndilib.receiver.Receiver.get_advertiser_settings` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_جلب_بيرفورمانك_بيانات` | `cyndilib.receiver.Receiver.get_performance_data` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_جلب_نوم_كونيكتيونس` | `cyndilib.receiver.Receiver.get_num_connections` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ديسكونيكت` | `cyndilib.receiver.Receiver.disconnect` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ريسيف` | `cyndilib.receiver.Receiver.receive` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ريكونيكت` | `cyndilib.receiver.Receiver.reconnect` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ضبط_اوديو_فرام` | `cyndilib.receiver.Receiver.set_audio_frame` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ضبط_ساورك` | `cyndilib.receiver.Receiver.set_source` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ضبط_ساورك_تالي_بروجرام` | `cyndilib.receiver.Receiver.set_source_tally_program` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ضبط_ساورك_تالي_بريفيو` | `cyndilib.receiver.Receiver.set_source_tally_preview` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ضبط_ساورك_تشانج_رد_نداء` | `cyndilib.receiver.Receiver.set_source_change_callback` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ضبط_فيديو_فرام` | `cyndilib.receiver.Receiver.set_video_frame` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_ضبط_ميتاداتا_فرام` | `cyndilib.receiver.Receiver.set_metadata_frame` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_كونيكت_إلى` | `cyndilib.receiver.Receiver.connect_to` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_هل_بتز_سوبورتيد` | `cyndilib.receiver.Receiver.is_ptz_supported` | دالة |
| `سيندي_ليب_ريسيفير_ريسيفير_هل_كونيكتيد` | `cyndilib.receiver.Receiver.is_connected` | دالة |
| `سيندي_ليب_ريسيفير_ريكف_إنشاء` | `cyndilib.receiver.RecvCreate` | دالة |
| `سيندي_ليب_ريسيفير_ريكف_ثريد` | `cyndilib.receiver.RecvThread` | دالة |
| `سيندي_ليب_ريسيفير_ريكف_ثريد_إيقاف` | `cyndilib.receiver.RecvThread.stop` | دالة |
| `سيندي_ليب_ريسيفير_ريكف_ثريد_شغّل` | `cyndilib.receiver.RecvThread.run` | دالة |
| `سيندي_ليب_ريسيفير_ريكف_ثريد_ضبط_انتظار_يفينت` | `cyndilib.receiver.RecvThread.set_wait_event` | دالة |
| `سيندي_ليب_ريسيفير_ريكف_ثريد_ضبط_رد_نداء` | `cyndilib.receiver.RecvThread.set_callback` | دالة |
| `سيندي_ليب_ريسيفير_ريكف_ثريد_وركير` | `cyndilib.receiver.RecvThreadWorker` | دالة |
| `سيندي_ليب_سيندير_سيندير` | `cyndilib.sender.Sender` | دالة |
| `سيندي_ليب_سيندير_سيندير_أغلق` | `cyndilib.sender.Sender.close` | دالة |
| `سيندي_ليب_سيندير_سيندير_افتح` | `cyndilib.sender.Sender.open` | دالة |
| `سيندي_ليب_سيندير_سيندير_اكتب_اوديو` | `cyndilib.sender.Sender.write_audio` | دالة |
| `سيندي_ليب_سيندير_سيندير_اكتب_فيديو` | `cyndilib.sender.Sender.write_video` | دالة |
| `سيندي_ليب_سيندير_سيندير_اكتب_فيديو_اسينك` | `cyndilib.sender.Sender.write_video_async` | دالة |
| `سيندي_ليب_سيندير_سيندير_اكتب_فيديو_اند_اوديو` | `cyndilib.sender.Sender.write_video_and_audio` | دالة |
| `سيندي_ليب_سيندير_سيندير_جلب_ادفيرتيسير_سيتينجس` | `cyndilib.sender.Sender.get_advertiser_settings` | دالة |
| `سيندي_ليب_سيندير_سيندير_جلب_نوم_كونيكتيونس` | `cyndilib.sender.Sender.get_num_connections` | دالة |
| `سيندي_ليب_سيندير_سيندير_حدّث_تالي` | `cyndilib.sender.Sender.update_tally` | دالة |
| `سيندي_ليب_سيندير_سيندير_سيند_اوديو` | `cyndilib.sender.Sender.send_audio` | دالة |
| `سيندي_ليب_سيندير_سيندير_سيند_فيديو` | `cyndilib.sender.Sender.send_video` | دالة |
| `سيندي_ليب_سيندير_سيندير_سيند_فيديو_اسينك` | `cyndilib.sender.Sender.send_video_async` | دالة |
| `سيندي_ليب_سيندير_سيندير_سيند_ميتاداتا` | `cyndilib.sender.Sender.send_metadata` | دالة |
| `سيندي_ليب_سيندير_سيندير_سيند_ميتاداتا_فرام` | `cyndilib.sender.Sender.send_metadata_frame` | دالة |
| `سيندي_ليب_سيندير_سيندير_ضبط_اوديو_فرام` | `cyndilib.sender.Sender.set_audio_frame` | دالة |
| `سيندي_ليب_سيندير_سيندير_ضبط_فيديو_فرام` | `cyndilib.sender.Sender.set_video_frame` | دالة |
| `سيندي_ليب_غلاف_ندي_ريكف_ريكف_باندويدث` | `cyndilib.wrapper.ndi_recv.RecvBandwidth` | دالة |
| `سيندي_ليب_غلاف_ندي_ريكف_ريكف_كولور_فورمات` | `cyndilib.wrapper.ndi_recv.RecvColorFormat` | دالة |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC` | `cyndilib.wrapper.ndi_structs.FourCC` | دالة |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فرام_فورمات` | `cyndilib.wrapper.ndi_structs.FrameFormat` | دالة |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فرام_نوع` | `cyndilib.wrapper.ndi_structs.FrameType` | دالة |
| `سيندي_ليب_فراميسينك_اوديو_وركير` | `cyndilib.framesync.AudioWorker` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن` | `cyndilib.framesync.FrameSync` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_اوديو_سامبليس_افيلابل` | `cyndilib.framesync.FrameSync.audio_samples_available` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_ثريد` | `cyndilib.framesync.FrameSyncThread` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_ثريد_إيقاف` | `cyndilib.framesync.FrameSyncThread.stop` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_ثريد_احذف_رد_نداء` | `cyndilib.framesync.FrameSyncThread.remove_callback` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_ثريد_شغّل` | `cyndilib.framesync.FrameSyncThread.run` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_ثريد_ضبط_رد_نداء` | `cyndilib.framesync.FrameSyncThread.set_callback` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_ضبط_اوديو_فرام` | `cyndilib.framesync.FrameSync.set_audio_frame` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_ضبط_فيديو_فرام` | `cyndilib.framesync.FrameSync.set_video_frame` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_كابتور_افيلابل_اوديو` | `cyndilib.framesync.FrameSync.capture_available_audio` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_كابتور_اوديو` | `cyndilib.framesync.FrameSync.capture_audio` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_كابتور_فيديو` | `cyndilib.framesync.FrameSync.capture_video` | دالة |
| `سيندي_ليب_فراميسينك_فرام_تزامن_وركير` | `cyndilib.framesync.FrameSyncWorker` | دالة |
| `سيندي_ليب_فراميسينك_فيديو_وركير` | `cyndilib.framesync.VideoWorker` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_ريكف_فرام` | `cyndilib.video_frame.VideoRecvFrame` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_ريكف_فرام_بوفير_فول` | `cyndilib.video_frame.VideoRecvFrame.buffer_full` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_ريكف_فرام_جلب_بوفير_ديبث` | `cyndilib.video_frame.VideoRecvFrame.get_buffer_depth` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_ريكف_فرام_جلب_عرض_عدد` | `cyndilib.video_frame.VideoRecvFrame.get_view_count` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_ريكف_فرام_سكيب_فراميس` | `cyndilib.video_frame.VideoRecvFrame.skip_frames` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_ريكف_فرام_فيل_ب_بيانات` | `cyndilib.video_frame.VideoRecvFrame.fill_p_data` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_سيند_فرام` | `cyndilib.video_frame.VideoSendFrame` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_سيند_فرام_اكتب_بيانات` | `cyndilib.video_frame.VideoSendFrame.write_data` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_سيند_فرام_جلب_اكتب_افيلابل` | `cyndilib.video_frame.VideoSendFrame.get_write_available` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_سيند_فرام_ديستروي` | `cyndilib.video_frame.VideoSendFrame.destroy` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام` | `cyndilib.video_frame.VideoFrame` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_تزامن` | `cyndilib.video_frame.VideoFrameSync` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_تزامن_جلب_اري` | `cyndilib.video_frame.VideoFrameSync.get_array` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_بوفير_حجم` | `cyndilib.video_frame.VideoFrame.get_buffer_size` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_بيانات_حجم` | `cyndilib.video_frame.VideoFrame.get_data_size` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_تيميستامب_بوسيكس` | `cyndilib.video_frame.VideoFrame.get_timestamp_posix` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_تيميكود_بوسيكس` | `cyndilib.video_frame.VideoFrame.get_timecode_posix` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_ريسولوتيون` | `cyndilib.video_frame.VideoFrame.get_resolution` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_سطر_ستريد` | `cyndilib.video_frame.VideoFrame.get_line_stride` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_فاورك` | `cyndilib.video_frame.VideoFrame.get_fourcc` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_فرام_معدل` | `cyndilib.video_frame.VideoFrame.get_frame_rate` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_جلب_فورمات_نص` | `cyndilib.video_frame.VideoFrame.get_format_string` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_ضبط_بروجريسيف` | `cyndilib.video_frame.VideoFrame.set_progressive` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_ضبط_ريسولوتيون` | `cyndilib.video_frame.VideoFrame.set_resolution` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_ضبط_فاورك` | `cyndilib.video_frame.VideoFrame.set_fourcc` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_ضبط_فرام_فورمات` | `cyndilib.video_frame.VideoFrame.set_frame_format` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_ضبط_فرام_معدل` | `cyndilib.video_frame.VideoFrame.set_frame_rate` | دالة |
| `سيندي_ليب_فيديو_فرام_فيديو_فرام_ضبط_ميتاداتا` | `cyndilib.video_frame.VideoFrame.set_metadata` | دالة |
| `سيندي_ليب_فيندير_ساورك` | `cyndilib.finder.Source` | دالة |
| `سيندي_ليب_فيندير_ساورك_حدّث` | `cyndilib.finder.Source.update` | دالة |
| `سيندي_ليب_فيندير_ساورك_ضبط_بروجرام_تالي` | `cyndilib.finder.Source.set_program_tally` | دالة |
| `سيندي_ليب_فيندير_ساورك_ضبط_بريفيو_تالي` | `cyndilib.finder.Source.set_preview_tally` | دالة |
| `سيندي_ليب_فيندير_فيندير` | `cyndilib.finder.Finder` | دالة |
| `سيندي_ليب_فيندير_فيندير_أغلق` | `cyndilib.finder.Finder.close` | دالة |
| `سيندي_ليب_فيندير_فيندير_افتح` | `cyndilib.finder.Finder.open` | دالة |
| `سيندي_ليب_فيندير_فيندير_انتظار` | `cyndilib.finder.Finder.wait` | دالة |
| `سيندي_ليب_فيندير_فيندير_انتظار_فور_ساورسيس` | `cyndilib.finder.Finder.wait_for_sources` | دالة |
| `سيندي_ليب_فيندير_فيندير_تكرار_ساورسيس` | `cyndilib.finder.Finder.iter_sources` | دالة |
| `سيندي_ليب_فيندير_فيندير_ثريد` | `cyndilib.finder.FinderThread` | دالة |
| `سيندي_ليب_فيندير_فيندير_ثريد_إيقاف` | `cyndilib.finder.FinderThread.stop` | دالة |
| `سيندي_ليب_فيندير_فيندير_ثريد_شغّل` | `cyndilib.finder.FinderThread.run` | دالة |
| `سيندي_ليب_فيندير_فيندير_ثريد_وركير` | `cyndilib.finder.FinderThreadWorker` | دالة |
| `سيندي_ليب_فيندير_فيندير_ثريد_وركير_إيقاف` | `cyndilib.finder.FinderThreadWorker.stop` | دالة |
| `سيندي_ليب_فيندير_فيندير_جلب_ساورك` | `cyndilib.finder.Finder.get_source` | دالة |
| `سيندي_ليب_فيندير_فيندير_جلب_ساورك_ناميس` | `cyndilib.finder.Finder.get_source_names` | دالة |
| `سيندي_ليب_فيندير_فيندير_حدّث_ساورسيس` | `cyndilib.finder.Finder.update_sources` | دالة |
| `سيندي_ليب_فيندير_فيندير_ضبط_تشانج_رد_نداء` | `cyndilib.finder.Finder.set_change_callback` | دالة |
| `سيندي_ليب_لوكس_R_قفل` | `cyndilib.locks.RLock` | دالة |
| `سيندي_ليب_لوكس_شرط` | `cyndilib.locks.Condition` | دالة |
| `سيندي_ليب_لوكس_شرط_اكوير` | `cyndilib.locks.Condition.acquire` | دالة |
| `سيندي_ليب_لوكس_شرط_انتظار` | `cyndilib.locks.Condition.wait` | دالة |
| `سيندي_ليب_لوكس_شرط_انتظار_فور` | `cyndilib.locks.Condition.wait_for` | دالة |
| `سيندي_ليب_لوكس_شرط_ريليس` | `cyndilib.locks.Condition.release` | دالة |
| `سيندي_ليب_لوكس_شرط_نوتيفي` | `cyndilib.locks.Condition.notify` | دالة |
| `سيندي_ليب_لوكس_شرط_نوتيفي_كل` | `cyndilib.locks.Condition.notify_all` | دالة |
| `سيندي_ليب_لوكس_قفل` | `cyndilib.locks.Lock` | دالة |
| `سيندي_ليب_لوكس_قفل_اكوير` | `cyndilib.locks.Lock.acquire` | دالة |
| `سيندي_ليب_لوكس_قفل_ريليس` | `cyndilib.locks.Lock.release` | دالة |
| `سيندي_ليب_لوكس_يفينت` | `cyndilib.locks.Event` | دالة |
| `سيندي_ليب_لوكس_يفينت_امسح` | `cyndilib.locks.Event.clear` | دالة |
| `سيندي_ليب_لوكس_يفينت_انتظار` | `cyndilib.locks.Event.wait` | دالة |
| `سيندي_ليب_لوكس_يفينت_ضبط` | `cyndilib.locks.Event.set` | دالة |
| `سيندي_ليب_لوكس_يفينت_هل_ضبط` | `cyndilib.locks.Event.is_set` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_ريكف_فرام` | `cyndilib.metadata_frame.MetadataRecvFrame` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_سيند_فرام` | `cyndilib.metadata_frame.MetadataSendFrame` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_سيند_فرام_امسح` | `cyndilib.metadata_frame.MetadataSendFrame.clear` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_سيند_فرام_حدّث` | `cyndilib.metadata_frame.MetadataSendFrame.update` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_سيند_فرام_ضبط_تاج` | `cyndilib.metadata_frame.MetadataSendFrame.set_tag` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام` | `cyndilib.metadata_frame.MetadataFrame` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_جلب` | `cyndilib.metadata_frame.MetadataFrame.get` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_جلب_تاج` | `cyndilib.metadata_frame.MetadataFrame.get_tag` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_جلب_تيميكود` | `cyndilib.metadata_frame.MetadataFrame.get_timecode` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_جلب_تيميكود_بوسيكس` | `cyndilib.metadata_frame.MetadataFrame.get_timecode_posix` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_ضبط_تاج` | `cyndilib.metadata_frame.MetadataFrame.set_tag` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_عناصر` | `cyndilib.metadata_frame.MetadataFrame.items` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_قيم` | `cyndilib.metadata_frame.MetadataFrame.values` | دالة |
| `سيندي_ليب_ميتاداتا_فرام_ميتاداتا_فرام_مفاتيح` | `cyndilib.metadata_frame.MetadataFrame.keys` | دالة |
| `سيندي_ليب_غلاف_ندي_ريكف_ريكف_كولور_فورمات_BGRX_BGRA` | `cyndilib.wrapper.ndi_recv.RecvColorFormat.BGRX_BGRA` | ثابت |
| `سيندي_ليب_غلاف_ندي_ريكف_ريكف_كولور_فورمات_RGBX_RGBA` | `cyndilib.wrapper.ndi_recv.RecvColorFormat.RGBX_RGBA` | ثابت |
| `سيندي_ليب_غلاف_ندي_ريكف_ريكف_كولور_فورمات_UYVY_BGRA` | `cyndilib.wrapper.ndi_recv.RecvColorFormat.UYVY_BGRA` | ثابت |
| `سيندي_ليب_غلاف_ندي_ريكف_ريكف_كولور_فورمات_UYVY_RGBA` | `cyndilib.wrapper.ndi_recv.RecvColorFormat.UYVY_RGBA` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_BGRA` | `cyndilib.wrapper.ndi_structs.FourCC.BGRA` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_BGRX` | `cyndilib.wrapper.ndi_structs.FourCC.BGRX` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_I420` | `cyndilib.wrapper.ndi_structs.FourCC.I420` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_NV12` | `cyndilib.wrapper.ndi_structs.FourCC.NV12` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_P216` | `cyndilib.wrapper.ndi_structs.FourCC.P216` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_PA16` | `cyndilib.wrapper.ndi_structs.FourCC.PA16` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_RGBA` | `cyndilib.wrapper.ndi_structs.FourCC.RGBA` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_RGBX` | `cyndilib.wrapper.ndi_structs.FourCC.RGBX` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_UYVA` | `cyndilib.wrapper.ndi_structs.FourCC.UYVA` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_UYVY` | `cyndilib.wrapper.ndi_structs.FourCC.UYVY` | ثابت |
| `سيندي_ليب_غلاف_ندي_ستروكتس_فاور_CC_YV12` | `cyndilib.wrapper.ndi_structs.FourCC.YV12` | ثابت |
