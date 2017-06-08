When the scan return a list of Bluetooth devices connected to your phone or tablet, you can ask to the patch that’s it start the data notifications. This notifications will return the patch’s sensor values like temperature, activity, or battery value. 

* Start notifications:

`myBluetoothConnection.activateDataNotification(mDevice.getAddress());`

* Recover datas:

All the patch’s sensor values will arrive in the method `patchDatasReceived`

     @Override
     public void patchDatasReceived(String macAddress, float battery, float temperature, float xAxis, float yAxis,float zAxis, float activity) {
     
     }


* Stop notifications:

` myBluetoothConnection.disableDataNotification(mDevice.getAddress());`
