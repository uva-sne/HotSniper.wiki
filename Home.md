### Anuj asked me to check on the buffering of heartbeats

To check if heartbeats are not buffered I ran a heartbeat experiment and executed this command at the same time:
`x1[78]:~/projects/HotSniper/benchmarks [master]$ while (true); do ls --full-time 0.hb.log;  done | uniq > uniq_timestamps.txt`

Because the number of entries in `uniq_timestamps.txt` matched the number of entries in `0.hb.log` (off by one) it showed that every heartbeat is immediately written to file.
The timestamps in `0.hb.log` match the simulation output, ie. the timestamp in the log file matches the current time in the console during the experiment.

This makes sense because `heartbeat_init()` is called with a `buffer_depth` of 1 in all benchmarks.

### Misc

Script that help with automatic installation of hotsniper:

`/home/spolstra/ownCloud/notes/hotsniper/automatic-install-part1.sh`
`/home/spolstra/ownCloud/notes/hotsniper/automatic-install-part2.sh`

The current fix for the `wget` certificate error on `rhino` is unfortunately still to disable certifcate checking with: `patch -p1 < ~/Makefile.parsec.patch`
