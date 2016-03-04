##What is iteration data?

##Why do we use it?

##How do use it?
I will show a example about use iteration data in crawl eva.vn content, include a set of information of a url: url link, tag, category, time post, event content of url.
Assume that you will save data in /home/thai/crawl/sites/eva.vn
The first, create two folder like yyyy_MM_dd_HH_mm_ss:
```
mkdir 2016_03_04_13_44_00
mkdir 2016_03_04_13_45_00
```
Create soft link current and next to these folder:
```
ln -s /home/thai/crawl/sites/eva.vn/2016_03_04_13_44_00 current
ln -s /home/thai/crawl/sites/eva.vn/2016_03_04_13_45_00 next
```
Create input folder in 2016_03_04_13_44_00, and create file crawler.config.xml to archive config of sites:
```
mkdir 2016_03_04_13_44_00/input
cp conf/crawler/site-crawler.xml /home/thai/crawl/sites/eva.vn/2016_03_04_13_44_00/input/crawler.config.xml
```
After that, edit file crawler.config.xml to set variable to eva.vn site.
Okie, I finished initial for crawl eva.vn
Now, let's see the code I use to iteration data.