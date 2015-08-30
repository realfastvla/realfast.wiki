Welcome to the realfast wiki!

## Performance

- 84x realtime for 1 dt. should be 168x for all dt.
- 20 s scan should be ready in about 1 hour.
- 1.8 ms/image, as expected for 512 pix images.
- for all dms/dts, one node can process 8min of data per day and keep up.
— 24 nodes can process 3.4 hours per day and keep up.

## FAQ

Q. Why does my job fail with "ValueError: could not broadcast input array from shape (3990,300,256,2) into shape (3990,325,256,2)"?

A. The XML metadata (parsed by sdmpy) says there are a different number of baselines/antennas than the sdmreader/bdf parser. Likely means that number of antennas in the array was changed by observer. Common during test time.