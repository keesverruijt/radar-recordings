# radar-recordings

To replay under Linux:

```
gunzip -k navico/halo_and_0183.pcap.gz
tcpreplay -q -T select -l 0 -i lo navico/halo_and_0183.pcap
```

The corresponding command line for the [Mayara](https://github.com/keesverruijt/mayara) radar server to receive that would be

```
mayara -i lo --replay
```

## navico/halo/halo20plus-722*

A HALO20+ under way off Fiji, 2026-10-20 21:46–21:59 UTC, recorded by Stig
Dreyer for mayara-server issue #722 on the radar network and the NMEA 2000
bus on the same clock. Mayara's ARPA regression test replays it.

- `halo20plus-722.pcap.gz`: both halves of the posted capture, merged. The
  capture has no beacon, so a HALO beacon naming this radar (192.168.88.229,
  serial 130026820) is injected every 10 s, starting just before the first
  packet.
- `halo20plus-722-own-ship.csv`: own-ship position, COG and SOG from the
  NMEA 2000 bus (PGNs 129025/129029/129026).
- `halo20plus-722-ais.csv`: every AIS report in the window except own ship's
  (PGNs 129038/129039), re-timed to the second of each fix.

## furuno/moin/drs4dnxt-anchor-approaching*

A DRS4D-NXT (firmware 01.05) at anchor behind a reef off Fiji, 2026-10-29
19:35:19–19:55:44 UTC, while two catamarans motor in and anchor nearby,
both with AIS. Recorded on the Raspberry Pi that runs mayara, for
mayara-server issue #839. Mayara's ARPA regression test replays it.

- `drs4dnxt-anchor-approaching.pcap.gz`: everything to and from the radar
  (172.31.3.212), the NavNet broadcasts and the spoke multicast; 0 packets
  dropped. Range A at 1.5 NM with Target Analyzer on Target throughout,
  range B in standby. It starts with a mayara restart, so the beacon
  exchange is in it.
- `drs4dnxt-anchor-approaching-own-ship.csv`: own-ship position, COG and
  SOG from Signal K, once a second, 19:35:19–19:55:59 UTC. Signal K
  restarted during the capture, so it has no rows from 19:53:51 to
  19:54:58.
- `drs4dnxt-anchor-approaching-ais.csv`: every AIS report Signal K received
  except own ship's, timed when Signal K received it. It opens with the
  last report Signal K held for each vessel when the capture started (61
  rows, the oldest from 18:04:09), then runs to 19:55:53 UTC. Across the
  restart it has no rows from 19:53:45 to 19:54:35. The two boats are
  WILD THING 2 (MMSI 228071090) and OHANA II (347019890).

## furuno/moin/drs4dnxt-anchor-guard-zone*

The same DRS4D-NXT at the same anchorage, 2026-10-29 17:42:43–17:45:35 UTC,
with a guard zone all round, for mayara-server issues #848 and #849. No AIS
vessel within 6 km moved faster than 1 kn. Recorded on the Raspberry Pi
that runs mayara.

- `drs4dnxt-anchor-guard-zone.pcap.gz`: everything to and from the radar,
  the NavNet broadcasts and the spoke multicast; 0 packets dropped. Range A
  at 1.5 NM with Target Analyzer off, ARPA Max Speed Medium, Doppler Auto
  Track on and guard zone 1 all round from 300 to 2,500 m; range B in
  standby. It starts with a mayara restart, so the beacon exchange is in
  it, and ends at 17:45:35, a second before Target Analyzer went back on.
- `drs4dnxt-anchor-guard-zone-own-ship.csv`: own-ship position, COG and
  SOG from Signal K, once a second, 17:42:45–17:46:30 UTC.
- `drs4dnxt-anchor-guard-zone-ais.csv`: every AIS report Signal K held
  except own ship's, timed by the report's position timestamp, so it opens
  with reports from before the capture. KIAPA NUI (MMSI 367589460) lies
  141 m off and MMSI 368383510 383 m off; both report every three minutes.

## raymarine/RD418HD/nobby444/rd418hd-e90w.pcap.gz

An RD418HD radome on SeaTalkHS behind an E90W, recorded for mayara-server
issue #928: 14 s of the radome's own traffic (10.3.21.151), with no packets
from the MFD. Its "Digital Radar" identity beacon (subtype 0x0a) is 54
bytes, two short of the usual 56. Also in the capture: the address beacons
(subtypes 0x01, 0x1b and 0x24) and the report/spoke stream to
224.98.178.226:2572.

## koden/mds51r/mds51r-session.pcap.gz

A Koden MDS-51R 4 kW dome on an MDS5 control box (192.168.0.1, MAC
00:0d:8e:00:00:42, ROM C), recorded in the radar lab for mayara-server
PR #935 with mayara as its client (192.168.0.200). 3½ minutes from
power-on: the 115 s warm-up, standby, transmit at 1/8 NM, 1 NM and 3 NM,
and standby again. Images are 512 × 4096, 4 spokes to a 1068-byte frame.
Once its client asks, the radar sends nothing by broadcast: everything is
unicast to 192.168.0.200:10001 (and a few packets to 192.168.4.200, the
client's other address on the link). mayara-server's fixture generator
readdresses those packets to 255.255.255.255:10001 for its replay test.
