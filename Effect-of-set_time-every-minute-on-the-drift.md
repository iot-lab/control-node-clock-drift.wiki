We set up a periodic set_time command: every minute a set_time is sent to the control_node so it synchronizes it's time with the gateway. We can see the NTP clock synchronization of the gateway clock effect: the time drifts because of NTP not being precise enough.


[[/Images/set_time_60s.png|alt=set_time]]