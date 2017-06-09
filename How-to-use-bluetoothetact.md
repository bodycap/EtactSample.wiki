First, you must declare a variable of type EtactServiceConnection like the next example: 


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


In the onResume method you must start the connection:

    @Override

    protected void onResume() {

        super.onResume();

        myBluetoothConnection.startConnection();

    }





And stop it in the onPause:

    @Override

    protected void onPause(){

        super.onPause();

        myBluetoothConnection.stopConnection();

    }


