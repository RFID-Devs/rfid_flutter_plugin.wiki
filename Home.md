Welcome to the rfid_flutter_plugin wiki!

## RFID 标签数据区域

RFID 标签的的数据区域大致如下如所示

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

[EPC](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#epc) 区域包含为 `crc`、`pc` 和 `epc` 数据。`crc` 为循环冗余校验，`pc` 为 epc 标签长度控制字，epc 才是具体的 epc 用户数据。
盘点时读取到 epc 数据长度取决于 `pc` 的值

[TID](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#tid) 区域均为 tid 数据。一般来说，tid 长度为 96 bit, 是唯一且无法修改的

[USER](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html#user) 区域均为 user 数据，其长度取决于具体标签，不同类型标签的 USER 区域容量可能不同

插件中的命令操作都是围绕这些RFID标签数据进行开发的，  
[RfidBank](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidBank.html) 描述的就是上方图中的标签区域，  
盘点返回的标签数据对象 [RfidTagInfo](https://pub.dev/documentation/rfid_flutter_core/latest/rfid_flutter_core/RfidTagInfo-class.html) 描述的就是上方图中的标签数据。
