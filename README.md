# Arduino M-BUS Master node for Arduino MBUS Master Shield

This software will read out a M-BUS slave device connected to an Arduino UNO R4 oder Adafruit Metro board equipped with our [Arduino M-BUS Master shield](https://www.hwhardsoft.de/english/projects/m-bus-arduino-shield/).

![My image]((https://github.com/HWHardsoft/M-BUS-Master-for-Arduino-UNO/blob/main/Media/Arduino_MBUS_Master_Shield.jpg)


## Data decoding
The decoded data is output in JSON format via Serial (USB port) and can be viewed via the serial monitor of the Arduino IDE.
Make sure to adjust the primary MBUS address of the slave and the baud rate of the slave in the program.


## Credits
[MbusinoLib](https://github.com/Zeppelin500/MBusino) by Zeppelin500 


Based on the awesome work of [Open energy monitor](https://github.com/openenergymonitor/HeatpumpMonitor) code by Trystan Lea, Glyn Hudson, and others

[emonMbus](https://github.com/btm/emonMbus) by Bryan McLellan  <btm@loftninjas.org>



## License

This library is free software; you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation; either version 2.1 of the License, or (at your option) any later version.

This library is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public License along with this library; if not, write to the Free Software Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA 02110-1301 USA

