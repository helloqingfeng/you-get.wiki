## Member-only videos

To download member only videos (such as [this one](http://www.bilibili.com/video/av2987444/) and [this one](http://www.bilibili.com/video/av3057394/)), it is required to preload cookies from your browser, using the `-c` option:

```
$ you-get -i -c ~/.mozilla/firefox/gggfz9xl.default/cookies.sqlite \
  http://www.bilibili.com/video/av2987444
```

Note: at this point, only `cookies.txt` and Mozilla-style `cookies.sqlite` are supported. Loading Chrome cookies would be possible in the future but [not a priority](https://github.com/soimort/you-get/pull/686#issuecomment-148879122).

## I got an empty (0.0 MiB) video. Why?

[As reported](https://github.com/soimort/you-get/issues/688#issuecomment-147031370), some videos on Bilibili are known to have [region restrictions](https://github.com/soimort/you-get/wiki/Region-Restrictions). Use a proxy.

With an European IP:

```
λ  you-get-develop [develop] ./you-get -i http://www.bilibili.com/video/av1652964/
Video Site: bilibili.com
Title:      【10月】黑服物语 01 中岛健人-佐佐木希-山本裕典-柏木由纪【人人字幕】
Type:       Unknown type ()
Size:       0.0 MiB (0 Bytes)
```

With a proxy of American IP:

```
λ  you-get-develop [develop] proxychains -q ./you-get -i http://www.bilibili.com/video/av1652964/
Video Site: bilibili.com
Title:      【10月】黑服物语 01 中岛健人-佐佐木希-山本裕典-柏木由纪【人人字幕】
Type:       Flash video (video/x-flv)
Size:       183.8 MiB (192725874 Bytes)
```