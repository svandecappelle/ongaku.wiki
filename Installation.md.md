* Install nodejs

| version | Note |
| ------- | ---- |
| > 4.0 | work well (do not install, libgroove as a dependency, this is an optional dependency and it doesn't compatible with node >= 4) |


* Clone the project

   ``` git clone git@github.com:svandecappelle/ongaku.git ```

* Install project dependencies
   * Redis: 
      * Ubuntu / Debian

        ``` sudo apt-get install redis ```

      * RedHat / CentOs / 

        ``` yum install redis ```

      * Archlinux

        ``` pacman -S redis ```

      * Unix FreeBSD

        ``` cd /usr/ports/databases/redis/ && make install clean ```

      * Windows:
        Install redis windows ports downloadable from [https://github.com/MSOpenTech/redis/releases](https://github.com/MSOpenTech/redis/releases)

      * Others:
        Follow instruction on redis page: [here](http://redis.io/download)

* Choose one of this dependencies if some library elements are non streamable (streamable are mp3/wav/ogg formats):
  * ffmpeg (recommended)
  * libgroove (Not compatible with nodejs >= 4)
* Run: npm install

Note: if you want to use waveforms themes on visualizations you need to install ffmpeg first