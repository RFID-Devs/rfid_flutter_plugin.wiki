This page provides a brief introduction to the RFID-related features of the plugin.

## RFID Tag Data Structure

The plugin's functionality is designed and developed around RFID tags. Understanding some basic information about RFID tags can help better comprehend the RFID-related features.

The basic data areas of an RFID tag are roughly as shown below:

```mermaid
block-beta
    columns 9

    reservedStr["RESERVED"]:2
    blockArrowId<[" "]>(right):1
    kill["kill"]:2
    access["access"]:2
    space:2

    epcStr["EPC"]:2
    blockArrowId2<[" "]>(right):1
    crc["crc"]:1
    pc["pc"]:1
    epc["epc"]:4

    tidStr["TID"]:2
    blockArrowId3<[" "]>(right):1
    tid["tid"]:6

    userStr["USER"]:2
    blockArrowId4<[" "]>(right):1
    user["user"]:6

```

### Data Regions Explanation:
1. **[RESERVED](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#reserved)**  
   Contains two password fields: `kill` and `access`, each 32 bits long. Default password is `00000000`.

2. **[EPC](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#epc)**  
   Contains three components:
   - `crc`: Cyclic Redundancy Check
   - `pc`: `epc` length control word
   - `epc`: Actual EPC user data
   
   The length of the `epc` data read during inventory is determined by **the upper 5 bits of the `pc` value**.  
   Examples of `epc` length to `pc` value conversion:  
   > For an `epc` length of 6 words (96 bits)：
   > ***6*** word = ***0011 0***000 0000 0000 = 0x3000
   > 
   > For an `epc` length of 9 words (144 bits)：
   > ***9*** word = ***0100 1***000 0000 0000 = 0x4800
   > 
   > For an `epc` length of 15 words (240 bits)：
   > ***15*** word = ***0111 1***000 0000 0000 = 0x7800

3. **[TID](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#tid)**  
   Contains only `tid` data. Typically 96 bits, unique and unmodifiable.

4. **[USER](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#user)**  
   Contains only `user` data. Length varies by tag type.

In the plugin, [RfidBank](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html) represents these tag regions, and inventory results are returned as [RfidTagInfo](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidTagInfo-class.html) objects.



## Initializing and Releasing the RFID Module

Operations such as inventory, reading, and writing data to RFID tags rely on the hardware device `RFID module`.

Therefore, before using RFID-related features, you need to call the [init](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/init.html) method to connect to the RFID module and perform some necessary initialization work.

When RFID-related features are no longer needed, call the [free](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/free.html) method to release resources and disconnect from the RFID module to save power.

## RFID Tag Inventory

RFID tag inventory is a feature for quickly reading data from a large number of RFID tags. In the plugin, you can start the inventory function by calling the [startInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/startInventory.html) method.  

**Important**:
- Most commands are blocked during inventory (except [stopInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/stopInventory.html)).
- Results are streamed via [rfidTagStream](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/rfidTagStream.html) - set up listeners first.
- Configure scanned regions using [setInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setInventoryMode.html).


## Filtering Tags

Set filters via [setFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setFilter.html) before starting inventory, or by passing the [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) parameter in the [startInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/startInventory.html) method. These two methods have the same effect.

All [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) parameters should follow these rules:

**Filtering Rule**: Filter tags based on the data content in the EPC, TID, or USER areas.  
For example, to filter tags with EPC data starting with `1111` (`1111`222233334444), the [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) parameters should be:

```
{
    "enable": true,
    "bank": RfidBank.epc,   // Specifies the EPC memory bank for filtering
    "offset": 32,           // First 32 bits are control bits, start filtering from bit 32
    "length": 16,           // "1111" corresponds to a 16-bit length
    "data": "1111"          // Actual filter data content
}
```

Filter tags with USER data "22223333" at bits 16-48 (1111`22223333`4444)
```
{
    "enable": true,
    "bank": RfidBank.user,  // Specifies the USER memory bank for filtering
    "offset": 16,           // Start filtering from bit 16
    "length": 32,           // "22223333" corresponds to a 32-bit length
    "data": "22223333"      // Actual filter data content
}
```

If filtering is no longer needed, to Disable filtering

```
{
    "enable": false  // Other parameters can be ignored
}
```

## Reading and Writing Tag Data

The [readData](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/readData.html) command can read specific tag regions (e.g., EPC control bits). Precise single reads that inventory can't perform.

The [writeData](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/writeData.html) command can modify data in a specified area of an RFID tag.  
Note that requires `access` password if tag is locked (default: `00000000`).

## Locking and Unlocking Tags

[lockTag](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/lockTag.html): Protects regions from unauthorized writes.

*Requirements*:
- Valid `access` password (not default `00000000`)
- Current `access` password

## Destroying Tags

[killTag](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/killTag.html): Permanently disables a tag. 

*Warning*: Irreversible operation!

## RFID Module Parameters

### Power

The strength of the signal emitted by the reader's antenna (unit: dBm), parameter range: `[1, 30]` dBm.

Higher power results in longer reading distance but may interfere with other devices or violate regulatory limits.  
Lower power is suitable for precise short-distance reading.

**Methods**: [setPower](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setPower.html), [getPower](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getPower.html).

### Frequency

The radio wave frequency band used by the reader during operation (unit: MHz).

Available frequency band options:

| Value |    Plugin Enum Parameter    | Frequency Range (MHz)  | Region/Standard |
| :---: | :-------------------------: | :--------------------: | :-------------: |
| 0x01  |   `RfidFrequency.china1`    |       840 ~ 845        | China Standard  |
| 0x02  |   `RfidFrequency.china2`    |       920 ~ 925        | China Standard  |
| 0x04  | `RfidFrequency.etsi_lower`  |       865 ~ 868        |   ETSI_LOWER    |
| 0x08  |     `RfidFrequency.usa`     |       902 ~ 928        |  USA Standard   |
| 0x16  |    `RfidFrequency.korea`    |       917 ~ 923        |      Korea      |
| 0x32  |    `RfidFrequency.japan`    |       952 ~ 953        |      Japan      |
| 0x33  | `RfidFrequency.southAfrica` |       915 ~ 919        |  South Africa   |
| 0x34  |   `RfidFrequency.taiwan`    |       920 ~ 928        |     Taiwan      |
| 0x35  |   `RfidFrequency.vietnam`   |       918 ~ 923        |     Vietnam     |
| 0x36  |    `RfidFrequency.peru`     |       915 ~ 928        |      Peru       |
| 0x37  |   `RfidFrequency.russia`    |      860 ~ 867.6       |     Russia      |
| 0x3B  |  `RfidFrequency.malaysia`   |       919 ~ 923        |    Malaysia     |
| 0x3C  |   `RfidFrequency.brazil`    | 902 ~ 907.5, 915 ~ 928 |     Brazil      |
| 0x3D  | `RfidFrequency.etsi_upper`  |       915 ~ 921        |   ETSI_UPPER    |
| 0x3E  |  `RfidFrequency.australia`  |       920 ~ 926        |    Australia    |
| 0x3F  |  `RfidFrequency.indonesia`  |       920 ~ 923        |    Indonesia    |
| 0x40  |   `RfidFrequency.israel`    |       915 ~ 917        |     Israel      |
| 0x41  |  `RfidFrequency.hongKong`   |       920 ~ 925        |    Hong Kong    |
| 0x42  | `RfidFrequency.newZealand`  |       920 ~ 928        |   New Zealand   |

Different regions have different regulatory limits on frequency ranges, which must comply with local radio regulations.

**Methods**: [setFrequency](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setFrequency.html), [getFrequency](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getFrequency.html)


### Inventory Mode

The inventory mode parameter [RfidInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInventoryMode-class.html) is used to specify which RFID tag data areas to read during inventory.

**Methods**: [setInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setInventoryMode.html), [getInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getInventoryMode.html).

### RF Link

The communication protocol parameter combination between the reader and tags, affecting communication speed and stability.

| Value |      Plugin Enum Parameter       | Combination Description |
| :---: | :------------------------------: | :---------------------: |
| 0x00  | `RfidRfLink.prAskMiller8_160KHz` |  PR_ASK/Miller8/160KHz  |
| 0x01  | `RfidRfLink.prAskMiller4_250KHz` |  PR_ASK/Miller4/250KHz  |
| 0x02  | `RfidRfLink.prAskMiller4_320KHz` |  PR_ASK/Miller4/320KHz  |
| 0x03  | `RfidRfLink.prAskMiller4_640KHz` |  PR_ASK/Miller4/640KHz  |
| 0x04  | `RfidRfLink.prAskMiller2_320KHz` |  PR_ASK/Miller2/320KHz  |
| 0x05  | `RfidRfLink.prAskMiller2_640KHz` |  PR_ASK/Miller2/640KHz  |
| 0x0A  | `RfidRfLink.gen2xMiller8_160KHz` |  Gen2X/Miller8/160KHz   |
| 0x0B  | `RfidRfLink.gen2xMiller4_250KHz` |  Gen2X/Miller4/250KHz   |
| 0x0C  | `RfidRfLink.gen2xMiller4_320KHz` |  Gen2X/Miller4/320KHz   |
| 0x0D  | `RfidRfLink.gen2xMiller4_640KHz` |  Gen2X/Miller4/640KHz   |
| 0x0E  | `RfidRfLink.gen2xMiller2_320KHz` |  Gen2X/Miller2/320KHz   |
| 0x0F  | `RfidRfLink.gen2xMiller2_640KHz` |  Gen2X/Miller2/640KHz   |

**Methods**: [setRfLink](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setRfLink.html), [getRfLink](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getRfLink.html).

### Other Parameters

For other parameters, please consult relevant personnel.