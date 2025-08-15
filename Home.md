RFID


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

[RESERVED](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#reserved) 区域包含 `kill` 和 `access` 两个密码数据，`kill` 和 `access` 长度都为 32 bit，默认密码都是 `00000000`

[EPC](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#epc) 区域包含为 `crc`、`pc` 和 `epc` 数据。`crc` 为循环冗余校验，`pc` 为 epc 标签长度控制字，`epc` 才是具体的 epc 用户数据。
盘点时读取到 epc 数据长度取决于 `pc` 的值

[TID](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#tid) 区域均为 tid 数据。一般来说，tid 长度为 96 bit, 是唯一且无法修改的

[USER](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#user) 区域均为 user 数据，其长度取决于具体标签，不同类型标签的 USER 区域容量可能不同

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

RFID 标签有多个区域的数据，可以通过先调用 [setInventoryMode](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setInventoryMode.html) 方法来决定需要盘点的标签区域 ，再开启盘点。

### 标签过滤

标签过滤功能 可以通过调用 [setFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/setFilter.html) 方法设置标签过滤条件，再开启盘点，也可以在 [startInventory](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidInterface/startInventory.html) 方法中传入 [RfidFilter](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidFilter-class.html) 参数，这两种方法效果一致。

## 读写 RFID 标签数据

