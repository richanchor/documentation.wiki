##What is iteration data?
In [wikipedia](https://en.wikipedia.org/wiki/Iteration), I have a definition about iteration: _"Iteration is the act of repeating a process, either to generate an unbounded sequence of outcomes, or with the aim of approaching a desired goal, target or result. Each repetition of the process is also called an "iteration", and the results of one iteration are used as the starting point for the next iteration."_
In Rich Anchor Recomendation System, we do a lot of iteration processes, each iteration has input and output data, output of an iteration will become input of another iteration process.
##Why do we use it?
Output of an iteration can be removed/modified while another process is reading it, so the iteration process use that output has wrong result or stop running.

I have a task, crawl the 300 newest urls of [eva.vn](eva.vn) to recommendation system can show recommend book list for user. Per 5 minutes, the crawler will run to get the 300 newest urls, time to finish crawl among 6 to 8 minutes, in crawler running, widget of Alezaa in eva.vn consecutive request to the recommendation system to get recommend book list. So recommendation system need read the newest crawl data, solution is use soft link in linux, create **current** always point to the newest crawl data, the crawling data is store in **next** soft link. So, recommendation system will read data from /home/thai/crawl/sites/eva.vn/current.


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

![http://i.imgur.com/1UkiFQx.png](example folder )