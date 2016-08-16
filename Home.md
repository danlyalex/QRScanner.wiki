# this project is a util to scan the QRcode
   这个app是我瞎写的.界面很丑很简单.主要功能就是:

 1 通过PDA的红外头扫描二维码,然后识别如果是个网页就打开.

 2 识别NFC的卡,并读取数据.(然并卵).

  由于还是一个demo.所以,就写的特别不规范.基本没有按照基本法来实现.
里面用到的内容有一个RxBroadcast.要特别感谢一下
[cantrowitz/RxBroadcast](https://github.com/cantrowitz/RxBroadcast)
提供的Rx封装Broadcast帮我解决了 一个难题:就是在我订阅红外线扫描发送的广播的时候,由于红外头持续不断扫描,每扫描一次就会发送很多条相同的广播,因此我在ScannerActivity中注册的广播接受者就会接收到多条相同广播,但是我想处理下只需要接收一条,把其他的过滤掉,因此想到了RxJava中的distinct()操作符,可以过滤重复的信息,但因为我技术太菜不会封装广播变成observable,所以就用到了这个开源库,完美解决了我这个问题.也要感谢小天司机的帮忙.靴靴.

* 里面用的webview是由我老大封装过的.我就直接拿过来用了,不知道有没有侵他的权..如果上升到侵权了.请不要抓我.我没有用到商业用途啊.