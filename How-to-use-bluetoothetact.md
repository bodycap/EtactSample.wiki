In a first place, you must declare a variable of type EtactServiceConnection like this: 


`private EtactServiceConnection myBluetoothConnection ;` 



After this, on the onCreate method, you must instantiate this connection:

    BluetoothAdapter bluetoothAdapter = BluetoothAdapter.getDefaultAdapter(); 

    try { 

        myBluetoothConnection = new EtactServiceConnection(MainActivity.this, bluetoothAdapter); 

    } catch (BluetoothAdapterException e) { 

        e.printStackTrace();

    } catch (PermissionsException e) {

        e.printStackTrace();

    }


On the onResume method you must start the connection:

    @Override

    protected void onResume() {

        super.onResume();

        myBluetoothConnection.startConnection();

    }





And stop it on the onPause:

    @Override

    protected void onPause(){

        super.onPause();

        myBluetoothConnection.stopConnection();

    }


