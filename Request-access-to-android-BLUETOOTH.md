This method is deprecated:
```
val enableBtIntent = Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE)
startActivityForResult(enableBtIntent, 123)
```

This method will cause a crash in Android 13:
```
val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted: Boolean ->
    // ...
}
val enableBtIntent = Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE)
requestPermissionLauncher.launch(enableBtIntent)
```

This is the correct method:
```
val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted: Boolean ->
    // ...
}
requestPermissionLauncher.launch(Manifest.permission.BLUETOOTH_CONNECT)
```