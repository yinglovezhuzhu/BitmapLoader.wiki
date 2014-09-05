***
### <font color="#33a3dc">加载的图片和ImageWorker中设置的尺寸不一样，出现模糊或OutOfMemory</font>
* **问题原因：** <br>
这个问题是因为加载了同一张图片（url相同）的不同尺寸，而且在本地DiskCache的目录也一致造成的，由于DiskCache的缓存机制，相同的图片在相同的目录下不会缓存两个文件<br>

* **解决办法：** <br>
可以通过设置缓存图片DiskCache的目录来解决。。如下：<br><br>

ImageCacheParams cacheParams = new ImageCacheParams("thumb");<br>
cacheParams.memCacheSize = 1024 * 1024 * Utils.getMemoryClass(context) / 2;<br>
ImageWorker mThumbFetcher = new ImageFetcher(this, 800);<br>
mThumbFetcher.setLoadingImage(R.drawable.ic_avatar);<br>
mThumbFetcher.setImageCache(new ImageCache(this, cacheParams));<br><br>

ImageCacheParams cacheParams2 = new ImageCacheParams("avatar");<br>
cacheParams2.memCacheSize = 1024 * 1024 * Utils.getMemoryClass(context) / 2;<br>
ImageWorker mAvatarFetcher = new ImageFetcher(this, 150);<br>
mAvatarFetcher.setLoadingImage(R.drawable.ic_avatar);<br>
mAvatarFetcher.setImageCache(new ImageCache(this, cacheParams2));<br><br>