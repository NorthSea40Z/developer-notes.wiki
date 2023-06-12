```
class MainActivity : ComponentActivity() {
    private val SCAN_PERIOD: Long = 10000
    private val enableScanFlow = MutableStateFlow(false)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Zsdk_example_jsonzmqclientTheme {
                // A surface container using the 'background' color from the theme
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    Row {
                        Greeting("Android", Modifier.weight(4f))
                        val enableScanBtn by enableScanFlow.collectAsState()
                        Button(enabled = enableScanBtn, onClick = {
                            enableBTAndScanLE()
                        }, modifier = Modifier.weight(1f).testTag("BtnScanBTLE")) {
                            Text("Scan\nBTLE") }
                    }
                }
            }
        }
        Timber.plant(Timber.DebugTree())
        requestBTConnectPermission()
    }

    private fun requestBTConnectPermission() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            val permission = ActivityCompat.checkSelfPermission(
                this@MainActivity,
                Manifest.permission.BLUETOOTH_CONNECT
            )
            Timber.d("Manifest.permission.BLUETOOTH_CONNECT: $permission")
            if (permission != PackageManager.PERMISSION_GRANTED) {
                val requestPermissionLauncher =
                    registerForActivityResult(
                        ActivityResultContracts.RequestPermission()
                    ) { isGranted: Boolean ->
                        Timber.d("isGranted: $isGranted")
                        if (isGranted) {
                            requestBTScanPermission()
                        } else {
                            Toast.makeText(this@MainActivity,
                                "BLUETOOTH_CONNECT is NOT Granted",
                                Toast.LENGTH_LONG).show()
                        }
                    }
                requestPermissionLauncher.launch(Manifest.permission.BLUETOOTH_CONNECT)
            } else {
                requestBTScanPermission()
            }
        } else {
            val permission = ActivityCompat.checkSelfPermission(
                this@MainActivity,
                Manifest.permission.BLUETOOTH
            )
            Timber.d("Manifest.permission.BLUETOOTH_CONNECT: $permission")
            if (permission != PackageManager.PERMISSION_GRANTED) {
                val requestPermissionLauncher =
                    registerForActivityResult(
                        ActivityResultContracts.RequestPermission()
                    ) { isGranted: Boolean ->
                        Timber.d("isGranted: $isGranted")
                        if (isGranted) {
                            requestFineLocation()
                        } else {
                            Toast.makeText(this@MainActivity,
                                "BLUETOOTH_CONNECT is NOT Granted",
                                Toast.LENGTH_LONG).show()
                        }
                    }
                requestPermissionLauncher.launch(Manifest.permission.BLUETOOTH)
            } else {
                requestFineLocation()
            }
        }
    }

    @RequiresApi(Build.VERSION_CODES.S)
    private fun requestBTScanPermission() {
        val permission = ActivityCompat.checkSelfPermission(
            this@MainActivity,
            Manifest.permission.BLUETOOTH_SCAN
        )
        Timber.d("Manifest.permission.BLUETOOTH_SCAN: $permission")
        if (permission != PackageManager.PERMISSION_GRANTED) {
            val requestPermissionLauncher =
                registerForActivityResult(
                    ActivityResultContracts.RequestPermission()
                ) { isGranted: Boolean ->
                    Timber.d("isGranted: $isGranted")
                    if (isGranted) {
                        requestFineLocation()
                    } else {
                        Toast.makeText(this@MainActivity,
                            "BLUETOOTH_SCAN is NOT Granted",
                            Toast.LENGTH_LONG).show()
                    }
                }
            requestPermissionLauncher.launch(Manifest.permission.BLUETOOTH_SCAN)
        } else {
            requestFineLocation()
        }
    }

    private fun requestFineLocation() {
        val permission = ActivityCompat.checkSelfPermission(
            this@MainActivity,
            Manifest.permission.ACCESS_FINE_LOCATION
        )
        Timber.d("Manifest.permission.ACCESS_FINE_LOCATION: $permission")
        if (permission != PackageManager.PERMISSION_GRANTED) {
            val requestPermissionLauncher =
                registerForActivityResult(
                    ActivityResultContracts.RequestPermission()
                ) { isGranted: Boolean ->
                    Timber.d("isGranted: $isGranted")
                    if (isGranted) {
                        Timber.d("enableScanFlow.emit(true)")
                        lifecycleScope.launch { enableScanFlow.emit(true) }
                    } else {
                        Toast.makeText(this@MainActivity,
                            "ACCESS_FINE_LOCATION is NOT Granted",
                            Toast.LENGTH_LONG).show()
                    }
                }
            requestPermissionLauncher.launch(Manifest.permission.ACCESS_FINE_LOCATION)
        } else {
            Timber.d("enableScanFlow.emit(true)")
            lifecycleScope.launch { enableScanFlow.emit(true) }
        }
    }

    private val bluetoothAdapter: BluetoothAdapter by lazy(LazyThreadSafetyMode.NONE) {
        val bluetoothManager = getSystemService(Context.BLUETOOTH_SERVICE) as BluetoothManager
        bluetoothManager.adapter
    }
    private val requestBluetooth =
        registerForActivityResult(ActivityResultContracts.StartActivityForResult()) {
            Timber.i("requestBluetooth: ${it.resultCode}")
            if (it.resultCode == Activity.RESULT_OK) {
                scanBTLE()
            } else {
                Toast.makeText(this@MainActivity, "requestBluetooth: ${it.resultCode}",
                    Toast.LENGTH_LONG).show()
            }
        }
    private fun enableBTAndScanLE() {
        Timber.d("bluetoothAdapter.isDisabled: ${!bluetoothAdapter.isEnabled}")
        if (!bluetoothAdapter.isEnabled) {
            val enableBtIntent = Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE)
            requestBluetooth.launch(enableBtIntent)
        } else {
            scanBTLE()
        }
    }


    private val scanCallback = object: ScanCallback() {
        @SuppressLint("MissingPermission")
        override fun onScanResult(
            callbackType: Int,
            result: ScanResult?
        ) {
            Timber.d("onScanResult callbackTyp: $callbackType; " +
                    "deviceName: ${result?.device?.name}; rssi: ${result?.rssi}")
        }

        @SuppressLint("MissingPermission")
        override fun onBatchScanResults(results: List<ScanResult?>?) {
            val sb = StringBuilder()
            results?.onEach {
                it?.apply {
                    sb.append("\ndeviceName: ${device?.name}; rssi: $rssi")
                }
            }
            Timber.d("onBatchScanResults: $sb")
        }

        override fun onScanFailed(errorCode: Int) {
            Timber.d("onScanFailed: $errorCode")
        }
    }
    @SuppressLint("MissingPermission")
    private fun scanBTLE() {
        lifecycleScope.launch {
            Timber.d("enableScanFlow.emit(false)")
            enableScanFlow.emit(false)
            delay(SCAN_PERIOD)
            bluetoothAdapter.bluetoothLeScanner.stopScan(scanCallback)
            Timber.d("enableScanFlow.emit(true)")
            enableScanFlow.emit(true)
        }
        bluetoothAdapter.bluetoothLeScanner.startScan(scanCallback)
    }
}


@Composable
fun Greeting(name: String, modifier: Modifier = Modifier) {
    Text(
        text = "Hello $name!",
        modifier = modifier
    )
}
```