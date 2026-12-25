# Home Assistant App: modbus-proxy

Connect several clients to one modbus device.

Most modbus devices accept one connection only. This app connects to the
device and shares it: Home Assistant, a wallbox and other clients can read it
at the same time.

For slow devices it can answer repeated reads from memory, serve one client
before the others and keep the connection when a reply is missed.

Setup and all options: see the **Documentation** tab.
