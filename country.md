# Country

Country 字段标注了 IP 所属的国家或地区，参考标准为 [ISO-3166-1](https://en.wikipedia.org/wiki/ISO_3166-1)

以下为例外特殊情况。

## 1. 中国港澳台地区标注

为了网络调度与国际标准保持一致，中国港澳台地区的 `country` 字段命名规则统一如下：

|country|province|city|
|---|---|---|
|中国香港|香港特别行政区|香港特别行政区|
|中国澳门|澳门特别行政区|澳门特别行政区|
|台湾|台湾|参见 https://www.iso.org/obp/ui/#iso:code:3166:TW|

## 2. 保留地址标注

针对保留 IP 地址段，参考标准 [Reserved_IP_addresses](https://en.wikipedia.org/wiki/Reserved_IP_addresses)，字段命名规则统一如下：

|country|province|city|
|---|---|---|
|保留地址|保留地址||
|私有网络|私有网络||
|本机网络|本机网络||