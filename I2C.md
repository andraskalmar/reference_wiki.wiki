# I2C Library

This wiki page briefly introduces the general designing concepts of I2C communication and Yanzi's I2C library. I2C is a multi-master, multi-slave, single-ended, serial computer bus. It is typically used for attaching lower-speed peripheral ICs to CPUs and/or microcontrollers for intra-board communication.


## I2C general design concepts

I2C uses only two bidirectional open-drain lines: **Serial Data Line (SDA)** and **Serial Clock Line (SCL)** which are pulled up with resistors. Typical voltages values that are used +5V or +3.3V.


![I2C architecture](https://upload.wikimedia.org/wikipedia/commons/3/3e/I2C.svg) [1](https://en.wikipedia.org/wiki/I%C2%B2C)

Open-drain refers to the outputs of the attached devices, that can either pull the bus down to a voltage (typically to ground), or release the bus and let it be pulled up by a pull-up resistor. If the bus being
released by the master or a slave the pull-up resistor (RPU) on the line is responsible for pulling the bus
voltage up to the power rail. This is how logical "0" and "1" can be put on the bus by the devices.

The I2C bus is a standard bidirectional communication interface that needs at least one coordinator entity mostly referred as the master or the controller to communicate with the "non-cordinator" slave devices. Usually a slave doesn't transmit data unless it has been addressed by the master.

Each device on the I2C bus has a specific "I2C device address" that is used to differentiate the device from other devices
on the same bus. Many slave devices will require configuration upon startup to set the
behavior of the device. This is typically done when the master accesses the slave's internal register maps which have unique register addresses. A device can have one or more (unique) registers where data can be stored, written and read.

As it was mentioned, the I2C infrastructure consists of the serial data (SDA) and the serial clock (SCL) lines. Both of them must be connected to VCC through a pull-up resistor. Data transfer can be initiated only when the bus is in idle state. A bus is considered being in idle state if both the SDA and the SCL lines are on high (electric) potential (pulled up) before any transmissions or after a STOP condition is being sent by one of the devices.

The general procedure for a master to access a slave through the I2C bus is the following (for simplicity it is assumed that 7 bits long addresses are used):

1. If a master wants to send data to a slave:


   * It should send a START condition and should address the slave (the last bit of this address byte called the **R/~W bit**, that represent the desired operation, 1: read 0: write)

   * The slave acknowledges its address and its presence on the bus (by sending an ACK message) 

   * The master sends data to the slave  (each byte should be acknowledged back by the slave)

   * After the data transmission the master should terminate the transfer with a STOP condition


2.  If a master wants to receive/read data from a slave:

   * The master should send a START condition and should address the slave (the last bit of this address byte called the **R/~W bit**, that represent the desired operation, 1: read 0: write)

   * The slave acknowledges its address and its presence on the bus (by sending an ACK message), 

   * the master sends the requested "unique" register to the slave, that it wants to read

   * the slave sends data to the master  (each byte should be acknowledged back by the master)

   * After the data transmission the master should terminate the transfer with a STOP condition  

As it can be seen - since the master coordinates the communication - the two cases are very similar. The only difference between them is that in the latter case there is an additional step for the master to send the unique register address of the slave and the direction of the data transfer is the opposite for the two cases.

### START/STOP conditions

The START condition is a high-to-low transition on the SDA line while the SCL is high. The STOP condition is a low-to-high transition on the SDA line while the SCL is high.

![I2C start/stop conditions](http://www.best-microcontroller-projects.com/images/i2c-tutorial-star-stop.png)
[2] (http://www.ti.com/lit/an/slva704/slva704.pdf) 

### Data transfer

During each clock period of the Serial Clock Line (SCL) one data bit is being transferred. Every transferred byte is followed by an ACK bit. A byte can be a device address, register address or data written to or read from a slave. Data bytes are transferred in the Most Significant Bit (MSB) first order. There is no limit in the number of bytes that can be transferred between the START and STOP conditions.

**ACK/NACK**

As it was mentioned in the former paragraph each byte should be acknowledged back by the receiver. The ACK itself is a bit being sent by the receiver and NACK is the missing of this bit (or more precisely the presence of the opposite logical value). 

![I2C ACK NACK] (https://upload.wikimedia.org/wikipedia/commons/thumb/d/d8/I2C_ACK.svg/451px-I2C_ACK.svg.png)

After every sent byte there is a so called ACK/NACK clock period in which at the low phase the receiver shall pull down the SDA line so the SDA line can be stable low during the high phase of the clock. It follows that in this ACK/NACK clock period the sender should release SDA line. So ACK means that the SDA line is pulled down (logical 0) during the high phase of the ACK/NACK clock period, otherwise it is interpreted as a NACK (logical 1).


**Timing**

![I2C architecture] (https://upload.wikimedia.org/wikipedia/commons/6/64/I2C_data_transfer.svg)
[1](https://en.wikipedia.org/wiki/I%C2%B2C)

1. Data Transfer is initiated with the START condition 

2. SDA sets the first data bit level while keeping SCL low (during blue bar time.)

3. The data is sampled (received) when SCL rises (green) for the first bit (B1).

4. This process repeats, SDA transitioning while SCL is low, and the data being read while SCL is high (B2, Bn).

5. A STOP bit (P) is signaled when SDA is pulled high while SCL is high.

Data on the Serial Data Line (SDA) must remain stable during the high phase of the clock period, as any change in the data line state during the high state of the Serial Clock Line (SCL) is interpreted as a control command (START or STOP).


## Yanzi's I2C library
In this section we introduce Yanzi's I2C library and its usage.

###Device and bus representation 
In this library every I2C device represented by a so called **i2c_device_t** structure. This structure contains four parameters: 
* _address_: The address refers to the I2C address of the device.
 
* _timeout_:  The timeout defines a timeout interval (in milliseconds), that is used to determine the maximum "bus lock time" for that specific device ( i.e. if the device doesn't finish its I2C operation within this time the driver releases the bus and produces an BUS_STATUS_TIMEOUT error message.)


* _bus_: It is a pointer to an **i2c_bus_t** structure. That defines the channel, the lock state of the bus and a pointer to an i2c_device that - in the case the bus is locked - points to the locking I2C device otherwise is a NULL pointer.
 
* _speed_: This parameter configures the I2C communication speed to use for this specific device in Hz. The constants I2C_NORMAL_BUS_SPEED can be used for 100 kHz (normal speed) and I2C_FAST_BUS_SPEED for 400 kHz (fast speed).


The I2C buses represented by a so called **i2c_bus_t** structure. This structure contains three parameters: 

* _lock_device_: a pointer to an i2c_device that - in the case the bus is locked - points to the locking I2C device otherwise is a NULL pointer.

* _lock_: Represents the lock state of the bus. If 1 the bus is locked, otherwise it is not.

* _config_: It is a **i2c_bus_config_t** type parameter that is architecture dependent.

The **i2c_bus_config_t** structure represents the configuration settings of the I2C buses (i2c_bus_t structure). It is defined as needed for each architecture. For STM32W, it includes:

* _lock_time_: If the bus locked this parameter represents the time point when the bus was locked, otherwise is equal to '0'.

* _channel_: Stands for the I2C channel that assigned to this I2C bus.

The I2C driver in the operating system makes it possible for the upper layer applications to communicate easily with I2C peripherals (typically different kind of sensors) while it hides the details of the communication. In the operating system every I2C peripheral is represented by an **i2c_device_t** structure. The upper layer applications through this structures can communicate with the actual devices with the using of the I2C library functions. If an application wants to communicate with a peripheral it needs to acquire the specific I2C bus (channel) from the OS core that runs the I2C driver. The core then checks the current state of that channel and if it is free, then the specific bus (represented by **i2c_bus_t** structure) state set to "locked" and the I2C device and the I2C bus structures are being assigned to each other by pointers. (If the bus was locked the driver returns with a BUS_STATUS_BUS_LOCKED error message.)

![I2C driver] (http://s17.postimg.org/k2x747sxb/Screen_Shot_2016_09_25_at_3_34_24_PM.png)

After this assignment the application can communicate with the peripheral on the I2C bus through the using of the I2C library functions.  It has a predefined milliseconds (defined in the timeout parameter of **i2c_device_t** structure that represents the actual peripheral an the OS) to finish the communication. If this time has passed (and the application havent released the bus) the OS core unlocks the bus and eliminates the assignment. Anytime the I2C communication finishes the application must release the bus with a specific I2C function.

**It's important to note that anytime the I2C driver returns with an error, the application should release the bus!**

### I2C driver functions 
**Returning values of I2C library functions**

Every function in this library results in one of the following states (the results are returned as bytes):

* BUS_STATUS_OK (value = 0): 

  Everything went well, the operation was successful.

* BUS_STATUS_TIMEOUT (value = 1): 

  The CPU couldn't finish the submitted I2C operation in a given predefined "timeout" time. It can indicate that the application run out of time because of the too many I2C operation, a possible error on the bus itself or on the connection between the CPU and the I2C bus.

* BUS_STATUS_EINVAL (value = 2): 

  One of the input parameters of the function was invalid.
* BUS_STATUS_ADDRESS_NACK   (value = 3)

  The submitted address for the I2C operation does not exist, more precisely none of the connected devices answered for the request.

* BUS_STATUS_DATA_NACK      (value = 4)

 There was an error during the data transfer. One of the data packets has not been acknowledged back.
* BUS_STATUS_BUS_LOCKED     (value = 5)

  The submitted I2C operation could not be started, since the bus was locked by another device.





**I2C library functions**

*  i2c_dev_has_bus (const i2c_device_t *dev)

This function takes an i2c_device_t structure pointer as an input parameter and returns 1, if the I2C device represented by this structure currently using a I2C bus.

*  i2c_dev_acquire(i2c_device_t *dev)

This function takes an i2c_device_t structure pointer as an input parameter and  returns "BUS_STATUS_OK" if the bus is unlocked and can be assigned to this I2C device.

* i2c_dev_release(i2c_device_t *dev)

This function takes an i2c_device_t structure pointer as an input parameter and  returns "BUS_STATUS_OK" if the bus is released (from this device) and their assignment has been eliminated. 

* i2c_dev_restart_timeout(i2c_device_t *dev)

This function takes an i2c_device_t structure pointer as an input parameter and  returns "BUS_STATUS_OK" if the _lock_time_ (i2c_bus.config.locktime) parameter is updated to the current time. i.e. the timout timer is restarted  

* i2c_dev_write_byte(i2c_device_t *dev, uint8_t data)

This function takes an i2c_device_t structure pointer and an (uint8_t) data variable as an input parameters and returns "BUS_STATUS_OK" if the data is successfully sent to the I2C device. 

*  i2c_dev_read_byte(i2c_device_t *dev, uint8_t *data)

This function takes an i2c_device_t structure pointer and an (uint8_t) data pointer variable as an input parameters and returns "BUS_STATUS_OK" if the (uin8_t) data successfully received and stored in the byte pointed by the *data. 

* i2c_dev_write(i2c_device_t *dev, const uint8_t *data, int size)

This function takes an i2c_device_t structure pointer, an (uint8_t) data pointer (array) and an (int) size variable as an input parameters and returns "BUS_STATUS_OK" if the first "size" number of bytes successfully transmitted to the I2C device. 


* i2c_dev_read(i2c_device_t *dev, uint8_t *data, int size);

This function takes an i2c_device_t structure pointer, an (uint8_t) data pointer (array) and an (int) size variable as an input parameters and returns "BUS_STATUS_OK" if the "size" number of bytes successfully received from the I2C device. 

*  i2c_dev_write_register(i2c_device_t *dev, uint8_t reg, uint8_t value)

This function takes an i2c_device_t structure pointer, an (uint8_t) register address as "reg" (that is a unique address of a register that belongs to the I2C device), and an (uint8_t) value and returns "BUS_STATUS_OK" if the value is being written to the addressed unique register of the I2C device.

* i2c_dev_write_register_buf(i2c_device_t *dev, uint8_t reg, const uint8_t *data, int size)

This function takes an i2c_device_t structure pointer, an (uint8_t) register address as "reg" (that is a unique address of a register that belongs to the I2C device), an (uint8_t) array called data and a (uint8_t) size parameter and returns "BUS_STATUS_OK" if the first "size" number of bytes successfully transmitted from the data array to the unique register of the I2C device.

* i2c_dev_read_register(i2c_device_t *dev, uint8_t reg, uint8_t *data, int size)

This function takes an i2c_device_t structure pointer, an (uint8_t) register address as "reg" (that is a unique address of a register that belongs to the I2C device), an (uint8_t) array called data and a (uint8_t) size parameter and returns "BUS_STATUS_OK" if the first "size" number of bytes successfully received from the unique register of the I2C device to the data array.


**Example code**

This is a short example code that represents how can be 9 bytes read from the IAQ_Core CO2 sensor.


    uint8_t data[9];

    if(i2c_dev_acquire(&IAQ_CORE_I2C_DEVICE) != BUS_STATUS_OK) {
      PRINTF("Could not get the BUS\n");
      return 1;
    }
    
    if(i2c_dev_read(&IAQ_CORE_I2C_DEVICE, data, 9) != BUS_STATUS_OK) {
      PRINTF("Could not read from the device\n");
      i2c_dev_release(&IAQ_CORE_I2C_DEVICE);
      return 1;
    }
    
    i2c_dev_release(&IAQ_CORE_I2C_DEVICE);
    
    printf("Read data is: ");
    for(i=0; i < 9; i++) {
      printf("%d ",data[i]);
    }
    printf("\n");


#References
[Wikipedia] (https://en.wikipedia.org/wiki/I%C2%B2C) [1]

[Texas Instruments I2C application report] (http://www.ti.com/lit/an/slva704/slva704.pdf) [2]