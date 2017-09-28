After the creation and the start of the BLE Connection, you have two options: 
1. Run a scan to retrieve the patch paired with the phone 
2. Connect directly to a patch with its mac address

## Launch a scan

* Start scan:

     `myBluetoothConnection.searchEtactDevice();`


* Retrieving the scan result:

When the scan is finished the method `scanFinish()` is called and you can retrieved all the eTact patchs whith the method `getConnectedPatchs()` of your connection.

    @Override

    public void scanFinish() {

        ArrayList<BluetoothDevice> devices = (ArrayList<BluetoothDevice>) myBluetoothConnection.getConnectedPatchs();

    }


## Connection to a patch with the mac address
* Just call the function:

Replace the X with the mac address

    myBluetoothConnection.connectToEtact("XX:XX:XX:XX:XX:XX");
