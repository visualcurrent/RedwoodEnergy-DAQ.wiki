1. Power connector
2. Overwrite device image
3. Connect to LAN with internet access
4. Set a permanent IP in router
    1. set corresponding port forwards
5. Configure with ADAM utility
	1. default UN/PW root/00000000
	3. Flash device to latest firmware
	2. Note MAC addresses for eth0 and eth1 for records
	4. Configuration>Time Set/calibrate device time to GMT while internet access is available
	5. Then adjust local time zone
	6. Configuration>Account>Change Password
	7. I/O Status>Configuration> On/Off and sensor settings
7. Add a fresh SD card
8. SSH to Gateway
9. Install InfluxDB nodes
	1. `cd .node-red`
	2. `npm install node-red-contrib-influxdb`
	3. Update [node-red-contrib-modbus (node) - Node-RED](https://flows.nodered.org/node/node-red-contrib-modbus). Probably `npm install node-red-contrib-modbus@5.16.0`
10. Confirm and note SD card path
