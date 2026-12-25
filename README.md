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

## raymarine/Raymarine_E-120_Analogue/spidgrou/e120-rd424.pcap.gz

An analog RD424 radome (4 kW) shared over SeaTalkHS by an E120 Classic
(10.0.236.163), contributed by the reporter of mayara-server issue #926,
with OpenCPN's radar_pi driving the radar and mayara stopped. Filtered to
`host 10.0.236.163`. About 10 s of standby, a minute of transmit with one
range change and one gain change, then 10 s of standby again. Its identity
beacon has subtype 0x00, where the E120 of issue #579 sends 0x01. Reports
and spokes share 224.29.148.101:2564, heading goes to
224.29.148.100:2563, and commands to 10.0.236.163:2057.

## garmin/gmr18hd/gmr18hd.pcap.gz

A Garmin GMR 18 HD (firmware 3.60, 172.16.2.0) connected to a GPSMAP 4008,
captured unfiltered on a spare port of the 4008 by the reporter of
mayara-server issue #929: 3–4 minutes, 2,421 packets. The radar, the 4008
(172.16.6.0) and a third device (172.16.7.0) all send the older V1 CDM
heartbeat, 24 bytes to 239.254.2.2:50050 every 5 s, with no unique id.
The radar transmits in two short bursts about 70 s apart, with spokes on
239.254.2.0:50100. There is no command traffic.

## navico/halo/halo20plus-zeus3-*.pcap.gz, halo20plus-every-setting-mayara.pcap.gz, navico/4g/4g-zeus3-menus.pcap.gz

A HALO20+ (firmware 7.2.0) aboard a sailing yacht, and the radar lab's 4G,
each worked from a B&G Zeus3 over a relay, contributed by the reporter of
mayara-server issues #941, #943, #944 and #950 (December 2026). These are the
protocol only: what the radar reported, and what the Zeus3 (192.168.178.84)
or mayara (192.168.178.47) sent to the radar's multicast groups. The relay
gives the radar the address 10.0.0.1. None of them has a radar picture: three
were recorded without one, and the spokes were removed from the one named
`-no-spokes` to keep it small. The HALO's serial number is altered to
1999990007; the 4G's is its own. Rewritten from raw-IP captures as Ethernet frames with zeroed
MAC addresses, and UDP checksums cleared where the serial was changed.

- `halo20plus-zeus3-menus` (51 min): nearly every Zeus3 menu for the HALO,
  one setting at a time, the Zone 1 alarm included.
- `halo20plus-every-setting-mayara` (15 min): a script sets every control
  on ranges A and B through mayara, then puts each back.
- `halo20plus-zeus3-power-save-no-spokes` (60 min): range B beside A, the
  HALO's own functions and Power Save cycles. Recorded while transmitting;
  its 1.5 GB of spokes are removed.
- `4g-zeus3-menus` (15 min): the 4G's menus from the Zeus3, with target
  boost, target expansion and sea clutter Harbour and Offshore.

## raymarine/Quantum2/E704980862751-mayara-lab/q24d-doppler-approaching-*.pcap.gz

A Quantum Q24D (E70498 0862751, 198.18.3.150) in the radar lab, recorded for
mayara-server PR #968 on 2026-12-15 with mayara as its only client
(198.18.0.2), so no Raymarine plotter is on the network. One ship comes in
towards the radar and is marked approaching (`0xff` in the spokes). Each
capture has Doppler on for 40 s, then off, on, off and on for 25 s each. No
Doppler pixels appear while it is off.

- `q24d-doppler-approaching-1` (2.5 min, range 2778 m): 844 approaching marks
  from 1.20 to 0.96 NM. mayara's own boat data still has the id the radar
  ignores (`0x28000018`); a script sends it as `0x00280020` alongside.
- `q24d-doppler-approaching-2` (2.5 min, range 1852 m): 610 approaching marks
  from 0.75 to 0.55 NM, with the build of PR #968 sending `0x00280020` itself.
- `*-ais.csv`: that ship's AIS reports during the capture, as range and true
  bearing from the radar. Spoke azimuth 0 points to 57° true.

`0x00280030` is the Doppler setting; `0x00280031` says whether Doppler is
active, which needs a speed over ground in `0x00280020`.

## raymarine/Quantum2/E704980862751-mayara-lab/q24d-doppler-passage.*

25 minutes of harbour traffic past the same Q24D, recorded on 2026-12-15 from
15:59 UTC for mayara-server issue #837: Doppler on and active throughout, 11
moving ships, some coming in and some leaving, and moored ones around them.
Range 2778 m, coastal mode, manual gain 92, rain filter off. The radar stands
still.

- `.pcap.gz`: everything to and from the radar. mayara is the only client and
  sends the boat data as `0x00280020`.
- `-own-ship.csv`: the radar's fixed position, once a second.
- `-ais.csv`: every AIS position report within 6 NM, stamped on arrival. Same
  columns as the HALO 20+ files.

The radar has a bearing alignment of -8° here, so spoke azimuth 0 points to
65° true, the bow to 245°, which is also the heading in the boat data. Its
no-transmit sector leaves about 160° to 326° true in view. Of 5,055 Doppler
marks, 3,921 lie on seven of these ships and 99% of those have the right
direction. Most of the rest fit ships that do have AIS: before their first or
after their last report, or in the north-west (about 295-315° true), where
echoes lie 10-15° anticlockwise of AIS. The raw spokes show that too, so it
comes from the radar or its surroundings; the cause is not known. In the
south-west they agree within 2°.

Ignore the first AIS report of MMSI 244770838 (`t_ms` 1797350459992): its
position is about two minutes old.

## navico/lauwersoog/halo3006-lauwersoog-ais-20261225T131707Z*

A shore-based HALO3000 (firmware 8.1.0, serial 2311951033, 192.168.1.179) at
Lauwersoog harbour, 2026-12-25 13:17:07–13:37:07 UTC, recorded to test ARPA on
difficult cases. Range A at 2 NM, range B at 16 NM, Doppler on for both.
OpenCPN's radar_pi drives the radar and tracks targets at the same time.

- `.pcap.gz`: the radar's beacon, report, command and spoke multicast, the
  heading packets OpenCPN sends it, and OpenCPN's NMEA 0183 on UDP 10110 (own
  position and AIS). Packet headers are rebuilt by the recorder.
- `-own-ship.csv`: the station's position, once a second. It stands still at
  53.4130 N, 6.2354 E, heading 29° true.
- `-ais.csv`: every AIS position report, stamped on arrival. Same columns as
  the HALO 20+ files.
- `-radar-pi.csv`: radar_pi's own ARPA tracks, in the same columns. They are
  in the pcap as AIVDM with made-up MMSIs from 500001 up; anything reading AIS
  from the pcap should skip MMSIs below 1000000.

Seconds below count from 13:17:07 UTC (`t_ms` 1798204627000).

- MONNIK (MMSI 244710740) comes in at 8 kn and turns into the harbour. From
  about 428 s its echo joins the harbour's.
- MMSI 244100670 leaves at about 784 s, turns hard while speeding up to 22 kn
  and passes about 75 m from buoy Z 15 at 930 s. Its echo is clear of the
  harbour from about 890 s.

The no-transmit sector blanks about 77° to 248° true. Echoes on range A lie
about 1.3–1.8% short of AIS; radar_pi's tracks are corrected for that
(`RangeAdjustment=18`), the spokes are not.

## navico/lauwersoog/halo3006-lauwersoog-ais-20261225T143707Z*

The same radar and settings, 2026-12-25 14:37:07–14:57:07 UTC, with the same
four files (mayara-server issue #1030). MONNIK (MMSI 244710740) leaves the
harbour at up to 11 kn: under way from about 60 s, clear of the harbour's
echoes by about 245 s. In many sweeps a second, smaller Doppler echo lies
beside it at the same range, anticlockwise.

The radar's first beacon comes 11.6 s into the capture, so a replay needs
longer than that to find the radar.
