Add OWASP ZAP root certificate to emulated device (API < 29 required):

```
$ openssl x509 -inform PEM -subject_hash_old -in owasp_zap_root_ca.pem | head -1
9e86394f
$ ln -s owasp_zap_root_ca.pem 9e86394f.0
$ ~/Android/Sdk/emulator/emulator -avd S9_API_28 -writable-system
$ adb root
$ adb remount
$ adb push 9e86394f.0 /system/etc/security/cacerts
$ adb shell "chmod 644 /system/etc/security/cacerts/9e86394f.0"
$ adb reboot
```

Extract APK from phone:

```
$ adb shell pm list packages
$ adb shell pm path <package>
$ adb pull <path>
```

Install APK on emulated device:

```
adb install <file.apk>
```