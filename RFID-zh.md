本页面对插件的 RFID 相关功能做一些简单介绍


## RFID 标签数据结构

本插件的功能都是围绕 RFID 标签而设计开发，了解一些 RFID 标签的基本信息，可以更好的去理解 RFID 相关功能。

RFID 标签的的基本数据区域大致如下如所示：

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

1. [RESERVED](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#reserved) 
   包含 `kill` 和 `access` 两个密码数据，长度都为 32 bit，默认密码都是 `00000000`

2. [EPC](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#epc) 
   包含三个部分：
   - `crc` : 循环冗余校验
   - `pc` : `epc` 标签长度控制字
   - `epc` : 具体的 epc 用户数据。
  
   盘点时读取到 `epc` 数据长度取决于 `pc` 的***高 5 位值***，`epc`长度转为为`pc`值示例：
   > `epc` 长度为 6 个字 (96 bit)：
   > ***6*** 字 = ***0011 0***000 0000 0000 = 0x3000
   > 
   > `epc` 长度为 9 个字 (144 bit)：
   > ***9*** 字 = ***0100 1***000 0000 0000 = 0x4800
   > 
   > `epc` 长度为 15 个字 (240 bit)：
   > ***15*** 字 = ***0111 1***000 0000 0000 = 0x7800

3. [TID](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#tid) 区域均为 `tid` 数据。一般来说，tid 长度为 96 bit, 是唯一且无法修改的

4. [USER](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#user) 区域均为 `user` 数据，其长度取决于具体标签，不同类型标签的 USER 区域容量可能不同

<br/>

插件中，[RfidBank](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html) 描述的就是上方图中的标签区域，
盘点返回的标签数据对象 [RfidTagInfo](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidTagInfo-class.html) 描述的也是上方图中的标签数据。


## 初始化和释放 RFID 模块

对 RFID 标签进行盘点、读写数据等操作都依赖于硬件设备 `RFID 模块`。

因此使用 RFID 相关功能前，需要先调用 [init](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/init.html) 方法来连接 RFID 模块，并进行一些必要的初始化工作。

不再需要使用 RFID 相关功能后，需要调用 [free](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/free.html) 方法释放资源，并断开与 RFID 模块的连接，以节省电量消耗。  


## 盘点 RFID 标签

盘点 RFID 标签是一种快速读取大量 RFID 标签数据的功能，插件中可以通过调用 [startInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/startInventory.html) 方法开启盘点功能。

盘点过程中，除了少数命令，如停止盘点 [stopInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/stopInventory.html)，模块不会处理其他命令请求，因此盘点过程中请勿向模块发送其他命令。

盘点到的标签数据 [RfidTagInfo](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidTagInfo-class.html) 通过 [rfidTagStream](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/rfidTagStream.html) 信息流返回。因此开始盘点前，请先设置好该信息流回调。

RFID 标签有多个区域的数据，可以通过先调用 [setInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setInventoryMode.html) 方法来决定需要盘点的标签区域 ，再开启盘点。


## 过滤标签

盘点标签过滤功能 可以在开启盘点前调用 [setFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setFilter.html) 方法设置标签过滤条件，也可以在 [startInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/startInventory.html) 方法中传入 [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) 参数，这两种方法效果一致。

所有 [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) 参数，都应符合以下规则：

**过滤规则**：按 EPC、TID、USER 区域的数据内容来过滤标签。  
比如，需要过滤 epc 数据以 `1111` 为开头的标签(`1111`222233334444)，则 [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) 各参数应为：

```
{
    "enable": true,
    "bank": RfidBank.epc,   // 指定过滤 EPC 区域
    "offset": 32,           // 前 32 bit 为控制位数据，从 32 bit 开始
    "length": 16,           // "1111" 对应的长度为 16 bit
    "data": "1111"          // 具体的过滤数据内容
}
```

再比如，需要过滤 user 数据 16-48 bit 的数据为 `22223333` 的 RFID 标签(1111`22223333`4444)，则 [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) 各参数应为：

```
{
    "enable": true,
    "bank": RfidBank.user,  // 指定过滤 EPC 区域
    "offset": 16,           // 从 16 bit 开始
    "length": 32,           // "22223333" 对应的长度为 32 bit
    "data": "22223333"      // 具体的过滤数据内容
}
```

若不需要设置了过滤，需要取消过滤，则 [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) 各参数应为：

```
{
    "enable": false      // 其他参数可以忽略
}
```


## 读写标签数据

[readData](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/readData.html) 命令可以读取一次 RFID 标签任意指定区域的数据内容，这与盘点标签命令 [startInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/startInventory.html) 有所区别。  
[readData](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/readData.html) 命令的应用场景是 读取一次任意区域的数据，比如 EPC 区域的控制位 `pc` 数据，盘点标签命令无法实现  
[startInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/startInventory.html) 命令的应用场景是 快速读取大量标签数据。

[writeData](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/writeData.html) 命令可以对修改指定 RFID 标签区域的数据。  
需要注意，如果写入的标签区域已被锁定，[writeData](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/writeData.html) 命令修改时需要 `access` 密码(不能用默认密码`00000000`)


## 锁定和解锁标签

[lockTag](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/lockTag.html) 命令可以锁定和解锁指定的 RFID 标签区域。  
被锁定的标签区域，将不能被随意更改，可起到保护标签数据被篡改的作用

[lockTag](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/lockTag.html) 命令要求输入 RESERVED 区域的 `access` 密码，并且要求 access 不能为默认密码 `00000000`


## 销毁标签

[killTag](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/killTag.html) 命令可以销毁 RFID 标签，销毁后的标签将不可再使用

**注意该操作不可逆**


## RFID 模块参数

### 功率

读写器天线发射信号的强度（单位：dBm），参数范围：`[1, 30]` dBm

功率越高，读写距离越远，但可能干扰其他设备或违反法规上限  
低功率适合近距离精准读取

**接口**：[setPower](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setPower.html), [getPower](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getPower.html)

### 频率

读写器工作时使用的无线电波频段（单位：MHz）

| 参数取值 |        插件枚举参数         |     频率范围 (MHz)     | 地区/标准  |
| :------: | :-------------------------: | :--------------------: | :--------: |
|   0x01   |   `RfidFrequency.china1`    |       840 ~ 845        |  中国标准  |
|   0x02   |   `RfidFrequency.china2`    |       920 ~ 925        |  中国标准  |
|   0x04   | `RfidFrequency.etsi_lower`  |       865 ~ 868        | ETSI_LOWER |
|   0x08   |     `RfidFrequency.usa`     |       902 ~ 928        |  美国标准  |
|   0x16   |    `RfidFrequency.korea`    |       917 ~ 923        |    韩国    |
|   0x32   |    `RfidFrequency.japan`    |      916.8~920.8       |    日本    |
|   0x33   | `RfidFrequency.southAfrica` |       915 ~ 919        |    南非    |
|   0x34   |   `RfidFrequency.taiwan`    |       920 ~ 928        |    台湾    |
|   0x35   |   `RfidFrequency.vietnam`   |       918 ~ 923        |    越南    |
|   0x36   |    `RfidFrequency.peru`     |       915 ~ 928        |    秘鲁    |
|   0x37   |   `RfidFrequency.russia`    |      860 ~ 867.6       |   俄罗斯   |
|   0x3B   |  `RfidFrequency.malaysia`   |       919 ~ 923        |  马来西亚  |
|   0x3C   |   `RfidFrequency.brazil`    | 902 ~ 907.5, 915 ~ 928 |    巴西    |
|   0x3D   | `RfidFrequency.etsi_upper`  |       915 ~ 921        | ETSI_UPPER |
|   0x3E   |  `RfidFrequency.australia`  |       920 ~ 926        |  澳大利亚  |
|   0x3F   |  `RfidFrequency.indonesia`  |       920 ~ 923        | 印度尼西亚 |
|   0x40   |   `RfidFrequency.israel`    |       915 ~ 917        |   以色列   |
|   0x41   |  `RfidFrequency.hongKong`   |       920 ~ 925        |    香港    |
|   0x42   | `RfidFrequency.newZealand`  |       920 ~ 928        |   新西兰   |

不同地区法规限制不同频率范围，需匹配当地无线电规范

**接口**：[setFrequency](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setFrequency.html), [getFrequency](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getFrequency.html)

### 盘点模式

盘点模式参数 [RfidInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInventoryMode-class.html) 用于指定盘点标签时读取的 RFID 标签数据区域

**接口**：[setInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setInventoryMode.html), [getInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getInventoryMode.html)

### RF链路

读写器与标签之间的通信协议参数组合，影响通信速率和稳定性

| 参数取值 |           插件枚举参数           |       组合描述        |
| :------: | :------------------------------: | :-------------------: |
|   0x00   | `RfidRfLink.prAskMiller8_160KHz` | PR_ASK/Miller8/160KHz |
|   0x01   | `RfidRfLink.prAskMiller4_250KHz` | PR_ASK/Miller4/250KHz |
|   0x02   | `RfidRfLink.prAskMiller4_320KHz` | PR_ASK/Miller4/320KHz |
|   0x03   | `RfidRfLink.prAskMiller4_640KHz` | PR_ASK/Miller4/640KHz |
|   0x04   | `RfidRfLink.prAskMiller2_320KHz` | PR_ASK/Miller2/320KHz |
|   0x05   | `RfidRfLink.prAskMiller2_640KHz` | PR_ASK/Miller2/640KHz |
|   0x0A   | `RfidRfLink.gen2xMiller8_160KHz` | Gen2X/Miller8/160KHz  |
|   0x0B   | `RfidRfLink.gen2xMiller4_250KHz` | Gen2X/Miller4/250KHz  |
|   0x0C   | `RfidRfLink.gen2xMiller4_320KHz` | Gen2X/Miller4/320KHz  |
|   0x0D   | `RfidRfLink.gen2xMiller4_640KHz` | Gen2X/Miller4/640KHz  |
|   0x0E   | `RfidRfLink.gen2xMiller2_320KHz` | Gen2X/Miller2/320KHz  |
|   0x0F   | `RfidRfLink.gen2xMiller2_640KHz` | Gen2X/Miller2/640KHz  |

**接口**: [setRfLink](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setRfLink.html), [getRfLink](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/getRfLink.html).


### 其他参数

其他参数的描述与作用请咨询相关负责人员
