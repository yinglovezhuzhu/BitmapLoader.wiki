***
### <font color="#33a3dc">加载的图片和ImageWorker中设置的尺寸不一样，出现模糊或OutOfMemory</font>
* **问题原因：** <br>
这个问题是因为加载了同一张图片（url相同）的不同尺寸（如果原图的尺寸较大，可能会出现OutOfMemory），而且在本地DiskCache的目录也一致造成的，由于DiskCache的缓存机制，相同的图片在相同的目录下不会缓存两个文件，另外看ImageWorker的源码会发现，在ImageWorkder中图片缓存对象ImageCache是一个静态变量，也就是无论多少个都是ImageWorker都是同一个缓冲对象。<br>

* **解决办法：** <br>
可以通过设置禁用DiskCache来解决。如下：<br><br>

ImageCacheParams cacheParams = new ImageCacheParams("thumb");<br>
cacheParams.memCacheSize = 1024 * 1024 * Utils.getMemoryClass(context) / 2;<br>
cacheParams.diskCacheEnabled = false; //1)这个非常重要<br>
ImageWorker mThumbFetcher = new ImageFetcher(this, 800);<br>
mThumbFetcher.setLoadingImage(R.drawable.thumb_default);<br>
mThumbFetcher.setImageCache(new ImageCache(this, cacheParams));<br><br>

ImageCacheParams cacheParams2 = new ImageCacheParams("avatar");<br>
cacheParams2.memCacheSize = 1024 * 1024 * Utils.getMemoryClass(context) / 2;<br>
cacheParams2.diskCacheEnabled = false; //1)这个非常重要<br>
ImageWorker mAvatarFetcher = new ImageFetcher(this, 150);<br>
mAvatarFetcher.setLoadingImage(R.drawable.avatar_default);<br>
mAvatarFetcher.setImageCache(new ImageCache(this, cacheParams2));<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;这样，就不会有DiskCache缓存的影响，每次加载图片都是从HttpCache中加载已下载的图片（未下载或者已经删除，重新下载），这样有有点也有缺点，如果一些图片不是经常性重复使用的（比如某些大图），还是可以的，如果是经常性使用的大图，这个方法也会加大一定的流量损耗，针对这个问题，你可以把经常性循环使用的那个图片的cacheParams2.diskCacheEnabled = true，因为一个图片加载器有DiskCache是不会受到干扰的。<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;综上所述，在不是经常性循环使用的图片（例如一些大图的浏览），可以关闭DiskCache，经常循环使用的图片（例如头像），启用DiskCache。这样可以解决以上的问题。

<font color="#FF0000" size="3"> &nbsp;&nbsp;&nbsp;&nbsp;注意：用ImageResizer加载图片是加载本地的图片，这个可以考虑禁用DiskCache，不但可以省去不必要的缓冲浪费存储空间，也可以避免了以上所说的问题。</font>