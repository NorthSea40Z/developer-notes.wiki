Root cause is that the `android.permission.READ_EXTERNAL_STORAGE` is a runtime permission (dangerous permission) and an application should request it on runtime.

```
    private val MY_PERMISSIONS_REQUEST_STORAGE_PERMISSIONS = 10
    private fun requestStoragePermission() {
        val permissions = arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE)
        ActivityCompat.requestPermissions(this, permissions,
            MY_PERMISSIONS_REQUEST_STORAGE_PERMISSIONS)
    }

    override fun onRequestPermissionsResult(
        requestCode: Int,
        permissions: Array<String?>,
        grantResults: IntArray
    ) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        if (requestCode != MY_PERMISSIONS_REQUEST_STORAGE_PERMISSIONS) {
            super.onRequestPermissionsResult(requestCode, permissions, grantResults)
            return
        }
        if (grantResults.size != 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            Log.d("MainActivity", "Storage permission granted")
        } else {
            Toast.makeText(
                this,
                "You must Grants Storage Permission to continue",
                Toast.LENGTH_LONG
            ).show()
        }
    }
```