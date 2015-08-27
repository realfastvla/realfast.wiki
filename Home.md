Welcome to the realfast wiki!

## FAQ

Q. Why does my job fail with "ValueError: could not broadcast input array from shape (3990,300,256,2) into shape (3990,325,256,2)"?

A. The XML metadata (parsed by sdmpy) says there are a different number of baselines/antennas than the sdmreader/bdf parser. Likely means that number of antennas in the array was changed by observer. Common during test time.