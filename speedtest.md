## speedtest

## 使用
* 下载[speedtest-cli](https://github.com/sivel/speedtest-cli)

* 生成服务器节点中中国节点列表
```
./speedtest-cli --list | grep China > china
```
* 生成中国节点列表编号
```
awk -F ')' '{print $1}' china > china_num
```