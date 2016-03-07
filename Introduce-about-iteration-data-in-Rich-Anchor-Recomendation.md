##What is iteration data?
In [wikipedia](https://en.wikipedia.org/wiki/Iteration), we have a definition about iteration: _"Iteration is the act of repeating a process, either to generate an unbounded sequence of outcomes, or with the aim of approaching a desired goal, target or result. Each repetition of the process is also called an "iteration", and the results of one iteration are used as the starting point for the next iteration."_
In Rich Anchor Recomendation System, we do a lot of iteration processes, each iteration has input and output data, output of an iteration will become input of another iteration process.
##Why do we use it?
Output of an iteration can be removed/modified while another process is reading it, so the iteration process use that output has wrong result or stop running.

We have a task, crawl the 300 newest urls of [eva.vn](eva.vn) to recommendation system can show recommend book list for user. Per 5 minutes, the crawler will run to get the 300 newest urls, time to finish crawl among 6 to 8 minutes, in crawler running, widget of Alezaa in eva.vn consecutive request to the recommendation system to get recommend book list. So recommendation system need read the newest crawl data, solution is use soft link in linux, create **current** always point to the newest crawl data, the crawling data is store in **next** soft link. So, recommendation system will read data from /home/thai/crawl/sites/eva.vn/current.


##How to use it?
We will show a example about how to use iteration data in crawling eva.vn content. We have to get the set of newest url in eva.vn, include a set of information of a url: url link, tag, category, time post, event content of url.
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
Okie, We finished initial for crawl eva.vn
Now, let's see the code we use to iteration data.

We have a class EvaVn.java, it will crawl data from eva.vn by crawFresh method.
```
public void crawlFresh(
			@Argument(name = "root") @DefaultValue(value = "null") File root,
			@Argument(name = "iterationDelay") @DefaultValue(value = "30") int delaySecs,
			@Argument(name = "maxDataVersion") @DefaultValue(value = "-1") int maxVersions
	) throws Exception {
		CrawlerData rootData = new CrawlerData(root);
		NewsCrawler crawler = new EvaVn(rootData);
		if (maxVersions > 0) {
			rootData.keepMaximumVersions(maxVersions);
		}
		crawler.runForever(delaySecs * Timer.ONE_SECOND);
	}
```
**CrawlerData** class extends from **IOIterationData** class.
**IOIterationData** class extends from **IterationData** class.
In **IOIterationData** class, we override two methods of **IterationData** class to create 4 folder (input, output, data, temp) in each version of iteration data. So, look like:
```
public IOIterationData(File root) {
		super(root);
		mkdirsNext();
	}

	@Override
	protected void mkdirsNext() {
		if (!next().isDirectory()) {
			try {
				super.mkdirsNext();
				FileUtils.mkdirs(nextDatabaseDir());
				FileUtils.mkdirs(nextOutputDir());
				FileUtils.mkdirs(nextInputDir());
				FileUtils.mkdirs(nextTempDir());
				if (current() != null && current().exists()) {
					FileUtils.mkdirs(new File(next(), current().getName()));
				}
			} catch (IOException e) {
				throw new RuntimeException("Can't create next directory: " + e, e);
			}
		}
	}

	/**
	 * remove next data and create a new one
	 */
	public File refreshNext() throws IOException {
		super.refreshNext();
		mkdirsNext();
		return next();
	}
```

In **IterationData** class we have to create _current_ and _next_ soft link, they are _iterateCurrent()_ method and _iterateNext()_ method:
```
	protected void iterateCurrent() throws IOException {
		Files.deleteIfExists(current);
		Files.createSymbolicLink(current, next().toPath());
	}

	protected void iterateNext() throws IOException {
		Files.deleteIfExists(next);
		File newTarget = new File(root, getTimestampDateString());
		Files.createSymbolicLink(next, newTarget.toPath());
	}

	public synchronized void iterate() throws IOException {
		iterateCurrent();
		iterateNext();
	}

	public File refreshNext() throws IOException {
		if (next().exists()) {
			FileUtils.deleteRecursively(next());
		}
		iterateNext();
		return next();
	}
```
And to avoid have too much of iteration data, we have a methods to limit the number of data version:
```
/**
	 * Run a monitor which keep some versions only
	 * This is called once only
	 */
	public void keepMaximumVersions(final int maxVersions) {
		if (maxVersions <= 2) {
			throw new RuntimeException("Iteration data need at least two versions of data");
		}
		if (this.maxVersions < 0) {
			this.maxVersions = maxVersions;
			new Thread(() -> {
				new Timer().scheduleAtFixedRate(new TimerTask() {
					@Override
					public void run() {
						if (root.list().length <= maxVersions) {
							return;
						}
						List<File> files = new ArrayList<>();
						for (File file : root.listFiles()) {
							String name = file.getName();
							try {
								Date d = DATE_FORMAT.parse(name);
								if (d != null) {
									files.add(file);
								}
							} catch (ParseException e) {
								// ignore the parse error
							}
						}
						if (files.size() > maxVersions) {
							Collections.sort(files, (f1, f2) -> f1.getName().compareTo(f2.getName()));
							for (int i = 0; i < files.size() - maxVersions; i++) {
								File removedFile = files.get(i);
								if (!removedFile.getAbsolutePath().equals(current().getAbsolutePath())
										&& !removedFile.getAbsolutePath().equals(next().getAbsolutePath())) {
									try {
										FileUtils.deleteRecursively(removedFile);
									} catch (IOException e) {
										LOG.error("Error while trying to delete aged data {} - {}", removedFile, ExceptionUtils.getFullStackTrace(e));
									}
								}
							}
						}
					}

				}, 0L, TimeUnit.MINUTES.toMillis(1));

			}).start();
		} else {
			LOG.warn("A monitor is keeping {} version of data for {} already", maxVersions, root.getPath());
		}
	}

```
Final, when running the EvaVn, the results like this:
![Example folder](http://i.imgur.com/1UkiFQx.png)

##Conclude
Iteration data is a good solution to create, read and manage data, which have a lot of versions. But only with not too big data, because with a large of data, store many version of data can eat a lot of storage. Github also using iteration data to [save snapshot](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics) of code commit, but with large files, they also have [other method](https://help.github.com/articles/versioning-large-files/) to save storage and bandwidth.