#Introduction
Welcome to the ccncaching wiki!
ccncaching is a extension of ns-3 for ccn
it only test in ns-3.18.1

#Installation ns-3.18.1

##Download ns-3.18.1 

```shell
$ wget https://www.nsnam.org/release/ns-allinone-3.18.1.tar.bz2

$ tar -xvf ns-allinone-3.18.1.tar.bz

$ cd ns-allinone-3.18.1
```

## Modify point-to-point module
```shell
$ vi ns-3.18.1/src/point-to-point/model/point-to-point-net-device.cc +603
```

You should add ccn protocol support code as follows
```cpp
uint16_t
PointToPointNetDevice::PppToEther (uint16_t proto)
{
  switch(proto)
    {
    case 0x0021: return 0x0800;   //IPv4
    case 0x0057: return 0x86DD;   //IPv6
    case 0x0061: return 0x88DD;   //ccn
    default: NS_ASSERT_MSG (false, "PPP Protocol number not defined!");
    }
  return 0;
}

uint16_t
PointToPointNetDevice::EtherToPpp (uint16_t proto)
{
  switch(proto)
    {
    case 0x0800: return 0x0021;   //IPv4
    case 0x86DD: return 0x0057;   //IPv6
    case 0x88DD: return 0x0061;   //IPv6
    default: NS_ASSERT_MSG (false, "PPP Protocol number not defined!");
    }
  return 0;
}
```

```shell
vi ns-3.18.1/src/point-to-point/model/ppp-header.cc +70
```
Add ccn support in PppHeader::Print function!
```cpp
void
PppHeader::Print (std::ostream &os) const
{
  std::string proto;

  switch(m_protocol)
    {
    case 0x0021: /* IPv4 */
      proto = "IP (0x0021)";
      break;
    case 0x0057: /* IPv6 */
      proto = "IPv6 (0x0057)";
      break;
    case 0x0061: /* ccn */
      proto = "IPv6 (0x0061)";
      break;
    default:
      NS_ASSERT_MSG (false, "PPP Protocol number not defined!");
    }
  os << "Point-to-Point Protocol: " << proto;
}
```
##Build ns-3
Run the command as follows:
```shell
$ ./build.py
```


#Install ccncaching module

##Download ccncaching source code
```shell
$ cd ns-3.18.1/src/
```

```shell
$ git clone https://github.com/melon-li/ccncaching.git
```




##configure and make it

```shell
$ cd ../../
$ CXXFLAGS="-std=c++11" LINKFLAGS="-lbf -lpthread" ./waf configure --enable-test
$ ./waf
```
#Note
If there is not libbf library, please install it as [libbf github wiki](https://github.com/melon-li/libbf)