
* No time correction: there is a drift from -30 to +14 ppm depending on the board.
  https://github.com/iot-lab/control-node-clock-drift/wiki/Images/
[[/Images/images_ptpd_mailing_list/no_time_correction.png]]
* NTP: times offset goes from 12 to 20 ms maximum depending on the node. With an average drift of less that 1ms. So time is synchronized.
[[/Images/images_ptpd_mailing_list/ntp.png]]
* PTP: drifts looks like there is no time correction:

I tried

Try 1:
[[/Images/images_ptpd_mailing_list/ptp_1.png]]
```
a8_ptp_saved/node-a8-50-ci: Drift  -7.305 ppm.
a8_ptp_saved/node-a8-52-ci: Drift  -4.396 ppm.
a8_ptp_saved/node-a8-54-ci: Drift  -0.944 ppm.
a8_ptp_saved/node-a8-56-ci: Drift -11.659 ppm.
a8_ptp_saved/node-a8-59-ci: Drift  -2.607 ppm.
a8_ptp_saved/node-a8-60-ci: Drift  -2.108 ppm.
a8_ptp_saved/node-a8-61-ci: Drift  -4.402 ppm.
a8_ptp_saved/node-a8-62-ci: Drift  -2.407 ppm.
```

Try 2:
[[/Images/images_ptpd_mailing_list/ptp_1.png]]
```
a8_ptp/node-a8-50-ci: Drift -15.286 ppm.
a8_ptp/node-a8-54-ci: Drift   5.303 ppm.
a8_ptp/node-a8-56-ci: Drift  -8.351 ppm.
a8_ptp/node-a8-59-ci: Drift  -0.136 ppm.
a8_ptp/node-a8-60-ci: Drift  -4.088 ppm.
a8_ptp/node-a8-61-ci: Drift   4.439 ppm.
a8_ptp/node-a8-62-ci: Drift  14.497 ppm.
```

Configuration:

* [PTPD slave](https://raw.githubusercontent.com/wiki/iot-lab/control-node-clock-drift/Images/images_ptpd_mailing_list/ptpd_slave.conf)
* [PTPD master]( https://raw.githubusercontent.com/wiki/iot-lab/control-node-clock-drift/Images/images_ptpd_mailing_list/ptpd_master.conf)

Logs:

* [ptpd2.log](https://raw.githubusercontent.com/wiki/iot-lab/control-node-clock-drift/Images/images_ptpd_mailing_list/ptpd2.log)
* [ptpd2.stat](https://raw.githubusercontent.com/wiki/iot-lab/control-node-clock-drift/Images/images_ptpd_mailing_list/ptpd2.stat)
* [ptpd2.status](https://raw.githubusercontent.com/wiki/iot-lab/control-node-clock-drift/Images/images_ptpd_mailing_list/ptpd2.status)