You have two options: 
1. run a scan to retrieve the patch paired with the phone 
2. connect directly to a patch with its mac address

## Launch a scan
After the creation and the start of the BLE Connection, you can launch a scan of eTact located around the phone or tablet.

* Start scan:

     `myBluetoothConnection.searchEtactDevice();`


* Retrieving the scan result:

When the scan is finished the method `scanFinish()` is called and you can retrieved all the eTact patchs whith the method `getConnectedPatchs()` of your connection.

    @Override

    public void scanFinish() {

        ArrayList<BluetoothDevice> devices = (ArrayList<BluetoothDevice>) myBluetoothConnection.getConnectedPatchs();

    }


## Connection to a patch with the mac address