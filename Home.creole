Welcome to the ccncaching wiki!
# ccncaching
cache simulation in ns3 for ccn
only test in ns-3.18.1

Installation

1、download ns-3.18.1:

`wget https://www.nsnam.org/release/ns-allinone-3.18.1.tar.bz2`

`tar -xvf ns-allinone-3.18.1.tar.bz`

`cd ns-allinone-3.18.1`

vi ns-3.18.1/src/point-to-point/model/point-to-point-net-device.cc +603

add ccn protocol support code as follows
`uint16_t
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
`

vi ns-3.18.1/src/point-to-point/model/ppp-header.cc +70

add ccn support in PppHeader::Print function!

`void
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
`

`./build.py`


2.download ccncaching

`cd ns-3.18.1/src/`

`git clone https://github.com/melon-li/ccncaching.git`


3.modify point-to-point model

3.configure and make ns3

`cd ../../`

`CXXFLAGS="-std=c++11" LINKFLAGS="-lbf -lpthread" ./waf configure --enable-test`

`./waf`


if there is not libbf library, please install it as libbf github wifi
https://github.com/mavam/libbf