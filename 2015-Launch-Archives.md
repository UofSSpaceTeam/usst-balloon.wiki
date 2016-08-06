# Sensor List
Sensor wishlist:( in progress)

http://www.robotshop.com/ca/en/uv-light-sensor-ml8511.html (UV sensor)

http://www.robotshop.com/ca/en/hih6130-humidity-temperature-sensor-breakout-board.html (humidity/temp)

http://www.robotshop.com/ca/en/mpl3115a2-i2c-barometric-pressure-temperaturealtitude-sensor-breakout-board.html (Altitude/pressure)

http://www.robotshop.com/ca/en/copernicus-ii-dip-gps-module-breakout-board.html (GPS)

http://www.robotshop.com/ca/en/quectel-l10-gps-click-board.html (GPS) *

Cameras (stand alone, Mobius cam?)


# General Parts
CHASSIS MATERIALS:

-Insulation foam

-Gorilla Glue

-Bubble Wrap

-Packing Tape

-Wood Pole/Battery Holders


ELECTRONIC SYSTEMS:

-Dual Mobius Action Cameras

-Geiger Counter
    
    SEN-11345 from Sparkfun
    5V Logic
    Total Current 30mA
    LND712 Geiger Tube @ 560V
    ATMega328 Microcontroller
    FTDI USB Interface
    On Board Power and Status LEDs
    TTL (Active High) Output Pin from Tube

-Altitude/Pressure Sensor

    MPL3115A2 from Sparkfun
    1.95V to 3.6V Supply Voltage, internally regulated by LDO
    1.6V to 3.6V Digital Interface Supply Voltage
    Fully Compensated internally
    Direct Reading, Compensated
        Pressure: 20-bit measurement (Pascals)
        Altitude: 20-bit measurement (meters)
        Temperature: 12-bit measurement (degrees Celsius)
    Programmable Events
    Autonomous Data Acquisition
    Resolution down to 1 ft. / 30 cm
    32 Sample FIFO
    Ability to log data up to 12 days using the FIFO
    1 second to 9 hour data acquisition rate
    I2C digital output interface (operates up to 400 kHz)

-Temp & Humidity Sensor

    HIH6130 from Sparkfun
    Operating Voltage: 2.3-5.5v
    Compensated humidity range: 10-90% RH
    Compensated temp. range 5-50°C
    True temperature-compensated digital I2C output
    Wide operating temperature range allows for use in many applications

-Accelerometer & Gyroscope

    MPU-9150 from Sparkfun
    Tri-Axis angular rate sensor (gyro) with a sensitivity up to 131 LSBs/dps and a full-scale range of ±250, ±500, ±1000, and ±2000dps
    Tri-Axis accelerometer with a programmable full scale range of ±2g, ±4g, ±8g and ±16g
    Tri-axis compass with a full scale range of ±1200µT
    Reduced settling effects and sensor drift by elimination of board-level cross-axis alignment errors between accelerometer, gyroscope, and compass
    VDD Supply voltage range of 2.4V–3.46V; VLOGIC of 1.8V±5% or VDD
    Gyro operating current: 3.6mA (full power, gyro at all rates)
    Gyro + Accel operating current: 3.8mA (full power, gyro at all rates, accel at 1kHz sample rate)
    Gyro + Accel + Compass + DMP operating current: 4.25mA (full power, gyro at all rates, accel at 1kHz sample rate, compass at 8Hz rate)
    Accel low power mode operating current: 10uA at 1Hz, 20uA at 5Hz, 70uA at 20Hz, 140uA at 40Hz
    Full Chip Idle Mode Supply Current: 8µA
    400kHz Fast Mode I²C serial host interface
    On-chip timing generator with ±1% frequency variation over full temperature range
    10,000g shock tolerant
    I2C Pullup Resistors populated on board.
    All Pins Broken Out to Standard 0.1" Spaced Headers
    Solder Jumper for Switching LSB of I2C Address

-UV/IR Sensor

    SI1145 from Adafruit
    http://www.adafruit.com/product/1777
    IR Sensor Spectrum: Wavelength: 550nm-1000nm (centered on 800)
    Visible Light Sensor Spectrum: Wavelength: 400nm-800nm (centered on 530)
    Voltage Supply: Power with 3-5VDC
    Output Type: I2C address 0x60 (7-bit)
    Operating Temperature: -40°C ~ 85°C

-Cell Batteries

-*****Changed****SD card reader
  part no. RB-Spa-656
OpenLog Data Logger
Found on http://www.robotshop.com/ca/en/openlog-data-logger.html
It's easier to work with in for wiring purposes in the design. If you have any questions, just ask Thomas.