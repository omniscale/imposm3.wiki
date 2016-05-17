Do you have some performance numbers? Please add them here!

Don't forget to state:

- CPU, RAM, HDD (SSD?)
- Imposm version
- OSM file (size, date and region, if it is an extract)
- used mapping ([create a gist](https://gist.github.com/))
- complete command line
- important lines from the output ([or complete output as a gist](https://gist.github.com/))
- `du -h /tmp/imposm3_cache`

## Results

### Intel Xeon Quad Core, 32 GB RAM, 480 GB Samsung SSD RAID 1
* Imposm 3, build 20140702
* full planet file
* example mapping + a few additions
* diff mode
* size of cache: 52 GB
* total time: **4h53m**
    * read: 22m
    * write: 3h23

### Amazon EC2 i2.xlarge instance, 30.5GB RAM, 800 GB instancestore
* Imposm 3, build 20140702
* full planet file
* example mapping
* Non-diff mode
* size of cache: 42 GB
* total time: **9h17m**
    * read: 49m
    * write: 3h59m
    * generalize: 41m
    * index: 1h1m
    * optimize: 2h46m

### MacBook Pro (middle 2014); 2,2 GHz Intel Core i7, 16 GB RAM, 256 SSD (cache on outer 500GB store) 
* Imposm3 0.2.0 (built with homebrew including brew python) 
* full planet file (**33,82GB** 20160505)
* full admin_level extraction https://gist.github.com/127/e658eafde6166b55399480985c4643b8
* imposm3 import -config config.json -read planet-latest.osm.pbf -write -optimize 
* caching **1h7m**; full time: **23h3m**  other important lines https://gist.github.com/127/e4c7cf5f34a59fd5b507f1c0d5005385
* outers storage cache https://gist.github.com/127/63e042019eabae416bb9aa4142605ca3