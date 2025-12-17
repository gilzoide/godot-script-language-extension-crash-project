This project is a minimal reproduction project for a crash in Godot.

The crash happens when opening in the editor for the first time a project that has any script written in a custom scripting language (`ScriptLanguageExtension`).

Reproduced in v4.5.1.stable.official.f62fdbde1, v4.5.1.stable.custom_build.f62fdbde1 and v4.6.beta.custom_build.79603b2f2

## Steps to reproduce
1. Remove `.godot` folder if it exists
2. Open this project in the Godot editor
3. Observe the crash 💥

## Sample crash log (with symbols!)
<details>
<summary>v4.5.1.stable.custom_build.f62fdbde1</summary>

```
Godot Engine v4.5.1.stable.custom_build.f62fdbde1 (2025-10-13 19:05:40 UTC) - https://godotengine.org
Metal 3.2 - Forward Mobile - Using Device #0: Apple - Apple M3 (Apple9)


================================================================
handle_crash: Program crashed with signal 11
Engine version: Godot Engine v4.5.1.stable.custom_build (f62fdbde15035c5576dad93e586201f4d41ef0cb)
Dumping the backtrace. Please include this when reporting the bug on: https://github.com/godotengine/godot/issues
[1] 1   libsystem_platform.dylib            0x0000000183dbd6a4 _sigtramp + 56
[2] luagdextension::LuaScript::get_looks_like_godot_script() const
[3] luagdextension::LuaScript::get_looks_like_godot_script() const
[4] luagdextension::LuaScript::_reload(bool)
[5] luagdextension::LuaScript::_set_source_code(godot::String const&)
[6] void godot::call_with_ptr_args_helper<luagdextension::LuaScript, godot::String const&, 0ul>(luagdextension::LuaScript*, void (luagdextension::LuaScript::*)(godot::String const&), void const* const*, godot::IndexSequence<0ul>)
[7] void godot::call_with_ptr_args<luagdextension::LuaScript, godot::String const&>(luagdextension::LuaScript*, void (luagdextension::LuaScript::*)(godot::String const&), void const* const*, void*)
[8] void godot::ScriptExtension::register_virtuals<luagdextension::LuaScript, godot::ScriptExtension>()::'lambda11'(void*, void const* const*, void*)::operator()(void*, void const* const*, void*) const
[9] void godot::ScriptExtension::register_virtuals<luagdextension::LuaScript, godot::ScriptExtension>()::'lambda11'(void*, void const* const*, void*)::__invoke(void*, void const* const*, void*)
[10] ScriptExtension::set_source_code(String const&) (in godot.macos.editor.arm64) (godot/./core/object/script_language_extension.h:75)
[11] void call_with_ptr_args_helper<__UnexistingClass, String const&, 0ul>(__UnexistingClass*, void (__UnexistingClass::*)(String const&), void const**, IndexSequence<0ul>) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:245)
[12] void call_with_ptr_args<__UnexistingClass, String const&>(__UnexistingClass*, void (__UnexistingClass::*)(String const&), void const**) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:493)
[13] MethodBindT<String const&>::ptrcall(Object*, void const**, void*) const (in godot.macos.editor.arm64) (godot/./core/object/method_bind.h:362)
[14] gdextension_object_method_bind_ptrcall(void const*, void*, void const* const*, void*) (in godot.macos.editor.arm64) (godot/core/extension/gdextension_interface.cpp:1337)
[15] void godot::internal::_call_native_mb_no_ret<godot::String const*>(void const*, void*, godot::String const* const&)
[16] godot::Script::set_source_code(godot::String const&)
[17] luagdextension::LuaScriptResourceFormatLoader::_load(godot::String const&, godot::String const&, bool, int) const
[18] void godot::call_with_ptr_args_retc_helper<luagdextension::LuaScriptResourceFormatLoader, godot::Variant, godot::String const&, godot::String const&, bool, int, 0ul, 1ul, 2ul, 3ul>(luagdextension::LuaScriptResourceFormatLoader*, godot::Variant (luagdextension::LuaScriptResourceFormatLoader::*)(godot::String const&, godot::String const&, bool, int) const, void const* const*, void*, godot::IndexSequence<0ul, 1ul, 2ul, 3ul>)
[19] void godot::call_with_ptr_args<luagdextension::LuaScriptResourceFormatLoader, godot::Variant, godot::String const&, godot::String const&, bool, int>(luagdextension::LuaScriptResourceFormatLoader*, godot::Variant (luagdextension::LuaScriptResourceFormatLoader::*)(godot::String const&, godot::String const&, bool, int) const, void const* const*, void*)
[20] void godot::ResourceFormatLoader::register_virtuals<luagdextension::LuaScriptResourceFormatLoader, godot::ResourceFormatLoader>()::'lambda3'(void*, void const* const*, void*)::operator()(void*, void const* const*, void*) const
[21] void godot::ResourceFormatLoader::register_virtuals<luagdextension::LuaScriptResourceFormatLoader, godot::ResourceFormatLoader>()::'lambda3'(void*, void const* const*, void*)::__invoke(void*, void const* const*, void*)
[22] ResourceFormatLoader::load(String const&, String const&, Error*, bool, float*, ResourceFormatLoader::CacheMode) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:163)
[23] ResourceLoader::_load(String const&, String const&, String const&, ResourceFormatLoader::CacheMode, Error*, bool, float*) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:314)
[24] ResourceLoader::_run_load_task(void*) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:396)
[25] ResourceLoader::_load_start(String const&, String const&, ResourceLoader::LoadThreadMode, ResourceFormatLoader::CacheMode, bool) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:661)
[26] ResourceLoader::load(String const&, String const&, ResourceFormatLoader::CacheMode, Error*) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:554)
[27] CoreBind::ResourceLoader::load(String const&, String const&, CoreBind::ResourceLoader::CacheMode) (in godot.macos.editor.arm64) (godot/core/core_bind.cpp:74)
[28] void call_with_ptr_args_ret_helper<__UnexistingClass, Ref<Resource>, String const&, String const&, CoreBind::ResourceLoader::CacheMode, 0ul, 1ul, 2ul>(__UnexistingClass*, Ref<Resource> (__UnexistingClass::*)(String const&, String const&, CoreBind::ResourceLoader::CacheMode), void const**, void*, IndexSequence<0ul, 1ul, 2ul>) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:254)
[29] void call_with_ptr_args_ret<__UnexistingClass, Ref<Resource>, String const&, String const&, CoreBind::ResourceLoader::CacheMode>(__UnexistingClass*, Ref<Resource> (__UnexistingClass::*)(String const&, String const&, CoreBind::ResourceLoader::CacheMode), void const**, void*) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:503)
[30] MethodBindTR<Ref<Resource>, String const&, String const&, CoreBind::ResourceLoader::CacheMode>::ptrcall(Object*, void const**, void*) const (in godot.macos.editor.arm64) (godot/./core/object/method_bind.h:540)
[31] gdextension_object_method_bind_ptrcall(void const*, void*, void const* const*, void*) (in godot.macos.editor.arm64) (godot/core/extension/gdextension_interface.cpp:1337)
[32] godot::Resource* godot::internal::_call_native_mb_ret_obj<godot::Resource, godot::String const*, godot::String const*, long long*>(void const*, void*, godot::String const* const&, godot::String const* const&, long long* const&)
[33] godot::ResourceLoader::load(godot::String const&, godot::String const&, godot::ResourceLoader::CacheMode)
[34] luagdextension::LuaScriptLanguage::_get_global_class_name(godot::String const&) const
[35] void godot::call_with_ptr_args_retc_helper<luagdextension::LuaScriptLanguage, godot::Dictionary, godot::String const&, 0ul>(luagdextension::LuaScriptLanguage*, godot::Dictionary (luagdextension::LuaScriptLanguage::*)(godot::String const&) const, void const* const*, void*, godot::IndexSequence<0ul>)
[36] void godot::call_with_ptr_args<luagdextension::LuaScriptLanguage, godot::Dictionary, godot::String const&>(luagdextension::LuaScriptLanguage*, godot::Dictionary (luagdextension::LuaScriptLanguage::*)(godot::String const&) const, void const* const*, void*)
[37] void godot::ScriptLanguageExtension::register_virtuals<luagdextension::LuaScriptLanguage, godot::ScriptLanguageExtension>()::'lambda57'(void*, void const* const*, void*)::operator()(void*, void const* const*, void*) const
[38] void godot::ScriptLanguageExtension::register_virtuals<luagdextension::LuaScriptLanguage, godot::ScriptLanguageExtension>()::'lambda57'(void*, void const* const*, void*)::__invoke(void*, void const* const*, void*)
[39] ScriptLanguageExtension::get_global_class_name(String const&, String*, String*, bool*, bool*) const (in godot.macos.editor.arm64) (godot/./core/object/script_language_extension.h:662)
[40] EditorFileSystem::_get_global_script_class(String const&, String const&) const (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:2080)
[41] EditorFileSystem::_process_file_system(EditorFileSystem::ScannedDirectory const*, EditorFileSystemDirectory*, EditorFileSystem::ScanProgress&, HashSet<String, HashMapHasherDefault, HashMapComparatorDefault<String>>*) (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:1337)
[42] EditorFileSystem::_scan_filesystem() (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:516)
[43] EditorFileSystem::_thread_func(void*) (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:551)
[44] Thread::thread_callback(void*) (in godot.macos.editor.arm64) (godot/drivers/apple/thread_apple.cpp:57)
[45] 45  libsystem_pthread.dylib             0x0000000183d83c0c _pthread_start + 136
[46] 46  libsystem_pthread.dylib             0x0000000183d7eb80 thread_start + 8
-- END OF C++ BACKTRACE --
================================================================
```
</details>

<details>
<summary>v4.6.beta.custom_build.79603b2f2</summary>

```
Godot Engine v4.6.beta.custom_build.79603b2f2 (2025-12-17 21:27:30 UTC) - https://godotengine.org
Metal 3.2 - Forward Mobile - Using Device #0: Apple - Apple M3 (Apple9)

2025-12-17 18:55:52.462 godot.macos.editor.arm64[56168:1294940] WARNING: Add NSCameraUseContinuityCameraDeviceType to your Info.plist to use AVCaptureDeviceTypeContinuityCamera.
2025-12-17 18:55:52.929 godot.macos.editor.arm64[56168:1294940] WARNING: AVCaptureDeviceTypeExternal is deprecated for Continuity Cameras. Please use AVCaptureDeviceTypeContinuityCamera and add NSCameraUseContinuityCameraDeviceType to your Info.plist.

================================================================
handle_crash: Program crashed with signal 11
Engine version: Godot Engine v4.6.beta.custom_build (79603b2f28fdd8b0dce14064e488a3783d51d1ff)
Dumping the backtrace. Please include this when reporting the bug on: https://github.com/godotengine/godot/issues
[1] 1   libsystem_platform.dylib            0x0000000183dbd6a4 _sigtramp + 56
[2] luagdextension::LuaScript::get_looks_like_godot_script() const
[3] luagdextension::LuaScript::get_looks_like_godot_script() const
[4] luagdextension::LuaScript::_reload(bool)
[5] luagdextension::LuaScript::_set_source_code(godot::String const&)
[6] void godot::call_with_ptr_args_helper<luagdextension::LuaScript, godot::String const&, 0ul>(luagdextension::LuaScript*, void (luagdextension::LuaScript::*)(godot::String const&), void const* const*, godot::IndexSequence<0ul>)
[7] void godot::call_with_ptr_args<luagdextension::LuaScript, godot::String const&>(luagdextension::LuaScript*, void (luagdextension::LuaScript::*)(godot::String const&), void const* const*, void*)
[8] void godot::ScriptExtension::register_virtuals<luagdextension::LuaScript, godot::ScriptExtension>()::'lambda11'(void*, void const* const*, void*)::operator()(void*, void const* const*, void*) const
[9] void godot::ScriptExtension::register_virtuals<luagdextension::LuaScript, godot::ScriptExtension>()::'lambda11'(void*, void const* const*, void*)::__invoke(void*, void const* const*, void*)
[10] ScriptExtension::set_source_code(String const&) (in godot.macos.editor.arm64) (godot/./core/object/script_language_extension.h:75)
[11] void call_with_ptr_args_helper<__UnexistingClass, String const&, 0ul>(__UnexistingClass*, void (__UnexistingClass::*)(String const&), void const**, IndexSequence<0ul>) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:246)
[12] void call_with_ptr_args<__UnexistingClass, String const&>(__UnexistingClass*, void (__UnexistingClass::*)(String const&), void const**) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:494)
[13] MethodBindT<String const&>::ptrcall(Object*, void const**, void*) const (in godot.macos.editor.arm64) (godot/./core/object/method_bind.h:362)
[14] gdextension_object_method_bind_ptrcall(void const*, void*, void const* const*, void*) (in godot.macos.editor.arm64) (godot/core/extension/gdextension_interface.cpp:1349)
[15] void godot::internal::_call_native_mb_no_ret<godot::String const*>(void const*, void*, godot::String const* const&)
[16] godot::Script::set_source_code(godot::String const&)
[17] luagdextension::LuaScriptResourceFormatLoader::_load(godot::String const&, godot::String const&, bool, int) const
[18] void godot::call_with_ptr_args_retc_helper<luagdextension::LuaScriptResourceFormatLoader, godot::Variant, godot::String const&, godot::String const&, bool, int, 0ul, 1ul, 2ul, 3ul>(luagdextension::LuaScriptResourceFormatLoader*, godot::Variant (luagdextension::LuaScriptResourceFormatLoader::*)(godot::String const&, godot::String const&, bool, int) const, void const* const*, void*, godot::IndexSequence<0ul, 1ul, 2ul, 3ul>)
[19] void godot::call_with_ptr_args<luagdextension::LuaScriptResourceFormatLoader, godot::Variant, godot::String const&, godot::String const&, bool, int>(luagdextension::LuaScriptResourceFormatLoader*, godot::Variant (luagdextension::LuaScriptResourceFormatLoader::*)(godot::String const&, godot::String const&, bool, int) const, void const* const*, void*)
[20] void godot::ResourceFormatLoader::register_virtuals<luagdextension::LuaScriptResourceFormatLoader, godot::ResourceFormatLoader>()::'lambda3'(void*, void const* const*, void*)::operator()(void*, void const* const*, void*) const
[21] void godot::ResourceFormatLoader::register_virtuals<luagdextension::LuaScriptResourceFormatLoader, godot::ResourceFormatLoader>()::'lambda3'(void*, void const* const*, void*)::__invoke(void*, void const* const*, void*)
[22] ResourceFormatLoader::load(String const&, String const&, Error*, bool, float*, ResourceFormatLoader::CacheMode) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:163)
[23] ResourceLoader::_load(String const&, String const&, String const&, ResourceFormatLoader::CacheMode, Error*, bool, float*) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:314)
[24] ResourceLoader::_run_load_task(void*) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:396)
[25] ResourceLoader::_load_start(String const&, String const&, ResourceLoader::LoadThreadMode, ResourceFormatLoader::CacheMode, bool) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:661)
[26] ResourceLoader::load(String const&, String const&, ResourceFormatLoader::CacheMode, Error*) (in godot.macos.editor.arm64) (godot/core/io/resource_loader.cpp:554)
[27] CoreBind::ResourceLoader::load(String const&, String const&, CoreBind::ResourceLoader::CacheMode) (in godot.macos.editor.arm64) (godot/core/core_bind.cpp:78)
[28] void call_with_ptr_args_ret_helper<__UnexistingClass, Ref<Resource>, String const&, String const&, CoreBind::ResourceLoader::CacheMode, 0ul, 1ul, 2ul>(__UnexistingClass*, Ref<Resource> (__UnexistingClass::*)(String const&, String const&, CoreBind::ResourceLoader::CacheMode), void const**, void*, IndexSequence<0ul, 1ul, 2ul>) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:255)
[29] void call_with_ptr_args_ret<__UnexistingClass, Ref<Resource>, String const&, String const&, CoreBind::ResourceLoader::CacheMode>(__UnexistingClass*, Ref<Resource> (__UnexistingClass::*)(String const&, String const&, CoreBind::ResourceLoader::CacheMode), void const**, void*) (in godot.macos.editor.arm64) (godot/./core/variant/binder_common.h:504)
[30] MethodBindTR<Ref<Resource>, String const&, String const&, CoreBind::ResourceLoader::CacheMode>::ptrcall(Object*, void const**, void*) const (in godot.macos.editor.arm64) (godot/./core/object/method_bind.h:540)
[31] gdextension_object_method_bind_ptrcall(void const*, void*, void const* const*, void*) (in godot.macos.editor.arm64) (godot/core/extension/gdextension_interface.cpp:1349)
[32] godot::Resource* godot::internal::_call_native_mb_ret_obj<godot::Resource, godot::String const*, godot::String const*, long long*>(void const*, void*, godot::String const* const&, godot::String const* const&, long long* const&)
[33] godot::ResourceLoader::load(godot::String const&, godot::String const&, godot::ResourceLoader::CacheMode)
[34] luagdextension::LuaScriptLanguage::_get_global_class_name(godot::String const&) const
[35] void godot::call_with_ptr_args_retc_helper<luagdextension::LuaScriptLanguage, godot::Dictionary, godot::String const&, 0ul>(luagdextension::LuaScriptLanguage*, godot::Dictionary (luagdextension::LuaScriptLanguage::*)(godot::String const&) const, void const* const*, void*, godot::IndexSequence<0ul>)
[36] void godot::call_with_ptr_args<luagdextension::LuaScriptLanguage, godot::Dictionary, godot::String const&>(luagdextension::LuaScriptLanguage*, godot::Dictionary (luagdextension::LuaScriptLanguage::*)(godot::String const&) const, void const* const*, void*)
[37] void godot::ScriptLanguageExtension::register_virtuals<luagdextension::LuaScriptLanguage, godot::ScriptLanguageExtension>()::'lambda57'(void*, void const* const*, void*)::operator()(void*, void const* const*, void*) const
[38] void godot::ScriptLanguageExtension::register_virtuals<luagdextension::LuaScriptLanguage, godot::ScriptLanguageExtension>()::'lambda57'(void*, void const* const*, void*)::__invoke(void*, void const* const*, void*)
[39] ScriptLanguageExtension::get_global_class_name(String const&, String*, String*, bool*, bool*) const (in godot.macos.editor.arm64) (godot/./core/object/script_language_extension.h:661)
[40] EditorFileSystem::_get_global_script_class(String const&, String const&) const (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:2080)
[41] EditorFileSystem::_process_file_system(EditorFileSystem::ScannedDirectory const*, EditorFileSystemDirectory*, EditorFileSystem::ScanProgress&, HashSet<String, HashMapHasherDefault, HashMapComparatorDefault<String, void>>*) (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:1337)
[42] EditorFileSystem::_scan_filesystem() (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:516)
[43] EditorFileSystem::_thread_func(void*) (in godot.macos.editor.arm64) (godot/editor/file_system/editor_file_system.cpp:551)
[44] Thread::thread_callback(void*) (in godot.macos.editor.arm64) (godot/drivers/apple/thread_apple.cpp:57)
[45] 45  libsystem_pthread.dylib             0x0000000183d83c0c _pthread_start + 136
[46] 46  libsystem_pthread.dylib             0x0000000183d7eb80 thread_start + 8
-- END OF C++ BACKTRACE --
================================================================
```
</summary>