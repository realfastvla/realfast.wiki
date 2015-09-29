Welcome to the realfast wiki!

## Stack
- rtpipe: search pipeline
- rq/redis: queue system for pipeline and tracking jobs
- supervisord: controls everything and daemonizes monitors

## Scheme
- mcaf_monitor (daemonized) watches for correlator "obs" packets per scan
-- info for each scan is parsed to determine if it should be run through transient pipeline
-- rsync of data from standard area to working area
-- if searched, many jobs submitted to rq. id number of last job from the scan is saved in separate database.
- queue_monitor (daemonized) watches rq and scan queue (sometimes called "tail job")
-- each completed tail job triggers cleanup process (many segments per scan potentially)
-- if archiving in production mode, the scans are selected according to those with transients
-- new copy of sdm is made in working area and copied to archive area
-- bdfs are linked from no_archive space to archive space
- one final "obs" packet sent at termination of scheduling block to notify that it has completed

## Command Line Tools
- supervisorctl: 'status', 'start', 'stop', 'update' and other options (uses supervisord.conf file)
- mcaf_monitor: runs mcaf_monitor
- queue_monitor: runs queue_monitor
- rqinfo_monitor: prints rqinfo
- queue_status: summarizes jobs in rq and tail queues
- queue_reset: clears rq and tail queue
- queue_failed: prints error message of jobs in failed queu
- queue_empty <qname>: empties that rq queue
- rq info: summarizes rq queue

## Performance

- 84x realtime for 1 dt. should be 168x for all dt.
- 20 s scan should be ready in about 1 hour.
- 1.8 ms/image, as expected for 512 pix images.
- for all dms/dts, one node can process 8min of data per day and keep up.
- 24 nodes can process 3.4 hours per day and keep up.

## Things to watch for

- Restarting workers (`supervisorctl restart workers:work1`) will produce multiple rq workers on the node. Must go and kill manually (`ssh cbe-node-01 pkill rq`).
- ****DO NOT RESTART WORKERS WHILE DATA IS PROCESSING OR WHILE MCAF MONITOR IS RUNNING.**** This will cause loss of data and incomplete segments aggregation.

## FAQ

Q. Why does my job fail with "ValueError: could not broadcast input array from shape (3990,300,256,2) into shape (3990,325,256,2)"?

A. The XML metadata (parsed by sdmpy) says there are a different number of baselines/antennas than the sdmreader/bdf parser. Likely means that number of antennas in the array was changed by observer. Common during test time.