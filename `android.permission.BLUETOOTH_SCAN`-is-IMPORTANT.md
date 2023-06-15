If it's not added, some BluetoothGattCharacteristic might not be working.

In documentation, it's
`Required to be able to discover and pair nearby Bluetooth devices.`

However, I'm able to scan and connect to my BLE device even if I didn't require this permission.
It just make my app failed to write my BluetoothGattCharacteristic.