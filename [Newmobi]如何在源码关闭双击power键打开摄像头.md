评论:
现在系统默认是打开此功能的，希望默认关闭
找到packages\apps\Settings\src\com\android\settings\DisplaySettings.java这支文件，修改约418行处mCameraDoubleTapPowerGesturePreference.setChecked(value == 0);为mCameraDoubleTapPowerGesturePreference.setChecked(false);即可，下载编译验证。
测试过未生效，显示选项里面的状态是关的了，但实际操作还是可以的
找到上述文件，在if(mCameraDoubleTapPowerGesturePreference != null){

}这个分支里面添加上代码
Settings.Secure.putInt(getContentResolver(), CAMERA_DOUBLE_TAP_POWER_GESTURE_DISABLED,
1 /* Backwards because setting is for disabling */);
在int value = Settings.Secure.getInt(
getContentResolver(), CAMERA_DOUBLE_TAP_POWER_GESTURE_DISABLED, 0);之前添加
编译再验证一次。
是否编译验证有效？
谢谢解答。实测是可以的，后来我这样修改了
1.在frameworks/base/packages/SettingsProvider/res/values/defaults.xml文件下添加内容

true

2.修改frameworks/base/packages/SettingsProvider/src/com/android/providers/settings/SettingsProvider.java文件

// v120: Add double tap to wake setting.
if (currentVersion == 119) {
SettingsState secureSettings = getSecureSettingsLocked(userId);
secureSettings.insertSettingLocked(Settings.Secure.DOUBLE_TAP_TO_WAKE,
getContext().getResources().getBoolean(
R.bool.def_double_tap_to_wake) ? "1" : "0",
SettingsState.SYSTEM_PACKAGE_NAME);

//由linca添加设置双击power键默认不打开摄像头
secureSettings.insertSettingLocked(Settings.Secure.CAMERA_DOUBLE_TAP_POWER_GESTURE_DISABLED,
getContext().getResources().getBoolean(
R.bool.def_camera_double_tap_power_gesture_disabled) ? "1" : "0",
SettingsState.SYSTEM_PACKAGE_NAME);
//由linca添加设置双击power键默认不打开摄像头
currentVersion = 120;
}