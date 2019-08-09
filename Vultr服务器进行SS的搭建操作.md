<p>本教程是利用<a href="https://www.vultrblog.com/" target="_blank" rel="noopener">Vultr</a>的服务器来进行SS的搭建操作，国外VPS服务商除了搬瓦工可以在VPS管理后台进行一键搭建SS外，其它的商家还没有发现有这个额外的功能，都需要我们手动执行命令（代码）来进行操作。</p>
<p>使用命令（代码）搭建SS，对于有点linux基础知识的网友来说并不是什么难事，但是对于不懂代码的网友可能觉得这个我不行，我看不懂，看这个就好比看天书一般。</p>
<p>没关系，小编可以在这里保证：大家只要认真的阅读这篇文章，即便你什么都不懂，什么都不会，只要你能认识这几个汉字，我都能保证大家都可以搭建成功！</p>
<h2>一、选购VPS方案</h2>
<p>大家可以通过《<a href="https://www.vultrblog.com/purchasing-tutorials.html" target="_blank" rel="noopener">Vultr 新用户注册购买图文指导教程</a>》进行注册账号以及选购合适的VPS配置方案，Vultr服务器的价格很低，几乎很少有优惠码发放，不过偶尔也会有促销活动，如果你刚好赶上Vultr在搞新用户促销，那么优惠力度还是蛮不错的。</p>
<h3>1、Vultr目前可用的新用户注册优惠活动：</h3>
<blockquote><p>①、<a href="https://www.vultrblog.com/go/25usd/" target="_blank" rel="noopener">Vultr注册送$25美金点击进入</a>（冲10美元送25美元-限时活动）</p>
<p>②、<a href="https://www.vultrblog.com/go/100usd/" target="_blank" rel="noopener">Vultr冲100美金送100美金活动</a>（冲100美元送100美元-限时活动）</p></blockquote>
<p>如果能够打开以上优惠链接，说明Vultr优惠活动还在，如果打开链接失效，则说明活动已经取消，下次记得赶早不如赶巧。</p>
<h3>2、Vultr新用户优惠注册教程</h3>
<h4>2.1、Vultr注册送25美金</h4>
<p>点击此处优惠链接：<a href="https://www.vultrblog.com/go/25usd/" target="_blank" rel="noopener">点我！点我！点我！</a>打开专属25美金优惠通道，进入页面后如图（点击看大图）：</p>
<div id="attachment_309" style="width: 469px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/1.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-309 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/1.png" alt="Vultr搭建SS教程" alt="Vultr新用户赠送25美元" width="459" height="690" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/1.png 459w, https://www.vultrblog.com/wp-content/uploads/2018/07/1-200x300.png 200w" sizes="(max-width: 459px) 100vw, 459px" /></a><p class="wp-caption-text">Vultr新用户赠送25美元</p></div>
<p>&nbsp;</p>
<h4>2.2、Vultr冲100美金送100美金</h4>
<p>点击此处优惠链接：<a href="https://www.vultrblog.com/go/100usd/" target="_blank" rel="noopener">点我！点我！点我！</a>打开专属100美金优惠通道，进入页面后如图（点击看大图）：</p>
<div id="attachment_310" style="width: 1181px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/2.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-310 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/2.png" alt="Vultr搭建SS教程" alt="Vultr新用户赠送100美元" width="1171" height="515" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/2.png 1171w, https://www.vultrblog.com/wp-content/uploads/2018/07/2-300x132.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/2-768x338.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/2-1024x450.png 1024w" sizes="(max-width: 1171px) 100vw, 1171px" /></a><p class="wp-caption-text">Vultr新用户赠送100美元</p></div>
<p>&nbsp;</p>
<h4>2.3、密码必须设置复杂</h4>
<p>Vultr的密码要求必须要包含（大写字母+小写字母+数字=密码最少十位），如果密码过于简单则会出现下图提示（点击看大图）：</p>
<div id="attachment_311" style="width: 428px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/3.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-311 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/3.png" alt="Vultr搭建SS教程" alt="Vultr密码必须设置复杂" width="418" height="690" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/3.png 418w, https://www.vultrblog.com/wp-content/uploads/2018/07/3-182x300.png 182w" sizes="(max-width: 418px) 100vw, 418px" /></a><p class="wp-caption-text">Vultr密码必须设置复杂</p></div>
<p>&nbsp;</p>
<h4>2.4、验证邮箱</h4>
<p>进入你的注册邮箱进行验证，进入邮箱后如果没发现系统发出的邮件请检查垃圾邮件，打开邮件点击链接进行验证，如图（点击看大图）：</p>
<div id="attachment_312" style="width: 1034px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/4.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-312 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/4.png" alt="Vultr搭建SS教程" alt="验证邮箱" width="1024" height="494" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/4.png 1024w, https://www.vultrblog.com/wp-content/uploads/2018/07/4-300x145.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/4-768x371.png 768w" sizes="(max-width: 1024px) 100vw, 1024px" /></a><p class="wp-caption-text">验证邮箱</p></div>
<p>&nbsp;</p>
<h4>2.5、登录Vultr账号</h4>
<p>邮箱验证完成后会自动跳转到Vultr官网，输入邮箱地址和密码进行登录账号，如图（点击看大图）：</p>
<div id="attachment_313" style="width: 534px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/5.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-313 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/5.png" alt="Vultr搭建SS教程" alt="登录Vultr账号" width="524" height="651" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/5.png 524w, https://www.vultrblog.com/wp-content/uploads/2018/07/5-241x300.png 241w" sizes="(max-width: 524px) 100vw, 524px" /></a><p class="wp-caption-text">登录Vultr账号</p></div>
<p>&nbsp;</p>
<h3>充值Vultr账户</h3>
<p>到这里我们的账号已经注册完成并成功登录Vultr官网，接下来我们需要先给Vultr账户充值余额，只有先充值余额才能够进行消费已经获赠Vultr官方的优惠活动金额。</p>
<p>我记得验证过邮箱，登录后是直接看到的充值页面，如果不是请点击当前页面的面板左侧，选择 “Billing” ，然后选择支付方式和充值金额，最后确认付款，如图（点击看大图）：</p>
<div id="attachment_314" style="width: 1323px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/6.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-314 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/6.png" alt="Vultr搭建SS教程" alt="充值Vultr账户" width="1313" height="557" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/6.png 1313w, https://www.vultrblog.com/wp-content/uploads/2018/07/6-300x127.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/6-768x326.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/6-1024x434.png 1024w" sizes="(max-width: 1313px) 100vw, 1313px" /></a><p class="wp-caption-text">充值Vultr账户</p></div>
<p>&nbsp;</p>
<p>以支付宝为例，非常的方便，按照当日的汇率进行扣款，目前美元汇率在6块多，支付页面如图（点击看大图）：</p>
<div id="attachment_315" style="width: 710px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/7.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-315 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/7.png" alt="Vultr搭建SS教程" alt="Vultr支付宝付款" width="700" height="490" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/7.png 700w, https://www.vultrblog.com/wp-content/uploads/2018/07/7-300x210.png 300w" sizes="(max-width: 700px) 100vw, 700px" /></a><p class="wp-caption-text">Vultr支付宝付款</p></div>
<p>&nbsp;</p>
<p>可以通过手机支付宝扫码付款，也可以登录电脑端进行付款，付款完成就可以在Vultr官网看到我们账户里的余额了。</p>
<h3>创建VPS服务器</h3>
<p>当我们账户里有了余额后就可以开始创建VPS服务器了。</p>
<p>点击当前页面左边状态栏最上方的“</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">Servers</div></div>
<p>”，在页面右上方可以看到一个蓝色的“+”号，点击“+”号创建VPS服务器。</p>
<h4>1、选择机房位置</h4>
<p>Vultr共有15个数据中心，分别是（东京、新加坡、阿姆斯特丹、法兰克福、纽约（NJ）、芝加哥、达拉斯、亚特兰大、洛杉矶、迈阿密、西雅图、硅谷、悉尼、伦敦、巴黎），按照国内网友的使用体验以及各个机房的速度测试，日本东京机房和美国洛杉矶机房在国内连接速度最好，不过日本东京机房用的人数比较多，晚高峰可能会比较拥挤，建议美国洛杉矶机房，如图（点击看大图）：</p>
<div id="attachment_317" style="width: 1344px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/8.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-317 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/8.png" alt="Vultr搭建SS教程" alt="Vultr机房位置选择" width="1334" height="686" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/8.png 1334w, https://www.vultrblog.com/wp-content/uploads/2018/07/8-300x154.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/8-768x395.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/8-1024x527.png 1024w" sizes="(max-width: 1334px) 100vw, 1334px" /></a><p class="wp-caption-text">Vultr机房位置选择</p></div>
<p>&nbsp;</p>
<h4>2、选择系统</h4>
<p>选择你熟悉的操作系统，如果不懂那就跟着我选择，如下图这样子（点击看大图）：</p>
<div id="attachment_318" style="width: 1314px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/9.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-318 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/9.png" alt="Vultr搭建SS教程" alt="Vultr操作系统选择" width="1304" height="388" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/9.png 1304w, https://www.vultrblog.com/wp-content/uploads/2018/07/9-300x89.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/9-768x229.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/9-1024x305.png 1024w" sizes="(max-width: 1304px) 100vw, 1304px" /></a><p class="wp-caption-text">Vultr操作系统选择</p></div>
<p>&nbsp;</p>
<h4>3、选择服务器配置</h4>
<p>我这里选择的是1G内存的配置，价格是5美元/月，目前Vultr新推出了2.5美元的低价配置方案，但是2.5美元的低价配置方案是不分配IPv4地址的，所以建议大家选择5美元/月的方案，如图（点击看大图）：</p>
<div id="attachment_319" style="width: 1271px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/10.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-319 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/10.png" alt="Vultr搭建SS教程" alt="Vultr服务器配置选择" width="1261" height="559" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/10.png 1261w, https://www.vultrblog.com/wp-content/uploads/2018/07/10-300x133.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/10-768x340.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/10-1024x454.png 1024w" sizes="(max-width: 1261px) 100vw, 1261px" /></a><p class="wp-caption-text">Vultr服务器配置选择</p></div>
<p>&nbsp;</p>
<h4>4、以下默认不选</h4>
<p>以下4、5、6、7项直接跳过，不予选择，如图（点击看大图）：</p>
<div id="attachment_320" style="width: 1282px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/11.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-320 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/11.png" alt="Vultr搭建SS教程" alt="默认不选" width="1272" height="760" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/11.png 1272w, https://www.vultrblog.com/wp-content/uploads/2018/07/11-300x179.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/11-768x459.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/11-1024x612.png 1024w" sizes="(max-width: 1272px) 100vw, 1272px" /></a><p class="wp-caption-text">默认不选</p></div>
<p>&nbsp;</p>
<h4>5、确认创建</h4>
<p>最后点击页面右下角的“Deploy Now”确认创建实例，如图（点击看大图）：</p>
<div id="attachment_321" style="width: 1378px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/12.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-321 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/12.png" alt="Vultr搭建SS教程" alt="确认创建" width="1368" height="93" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/12.png 1368w, https://www.vultrblog.com/wp-content/uploads/2018/07/12-300x20.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/12-768x52.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/12-1024x70.png 1024w" sizes="(max-width: 1368px) 100vw, 1368px" /></a><p class="wp-caption-text">确认创建</p></div>
<p>&nbsp;</p>
<h4>6、创建成功</h4>
<p>可以看到下图正在安装，大约1分钟左右就可以安装完成，如图（点击看大图）：</p>
<div id="attachment_322" style="width: 1250px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/113.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-322 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/113.png" alt="Vultr搭建SS教程" alt="创建成功" width="1240" height="516" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/113.png 1240w, https://www.vultrblog.com/wp-content/uploads/2018/07/113-300x125.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/113-768x320.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/113-1024x426.png 1024w" sizes="(max-width: 1240px) 100vw, 1240px" /></a><p class="wp-caption-text">创建成功</p></div>
<p>&nbsp;</p>
<p>当安装完成后就可以看到VPS的基本信息了，包括：root密码、IP地址以及内存、硬盘等各项信息，如图（点击看大图）：</p>
<div id="attachment_323" style="width: 1250px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/14.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-323 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/14.png" alt="Vultr搭建SS教程" alt="VPS基本信息" width="1240" height="373" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/14.png 1240w, https://www.vultrblog.com/wp-content/uploads/2018/07/14-300x90.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/14-768x231.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/14-1024x308.png 1024w" sizes="(max-width: 1240px) 100vw, 1240px" /></a><p class="wp-caption-text">VPS基本信息</p></div>
<p>&nbsp;</p>
<p>到目前为止购买教程已经结束了，下面就是怎样利用Vultr的VPS搭建SS了。</p>
<h2>二、远程连接VPS服务器</h2>
<p>首先我们需要用到一个远程连接工具，在本地连接上VPS，这里推荐使用Xshell远程连接软件，博客里也有介绍怎么操作，为了时间关系不在本文中重复讲解，不懂的可以看这里《<a href="https://www.vultrblog.com/windows-xshell-vultr-vps/.html" target="_blank" rel="noopener">Windows 环境下利用 Xshell 软件远程连接 Vultr VPS 教程</a>》，文中的Xshell下载地址好像已经失效，大家可以百度搜索进行下载以及安装。</p>
<p>Xshell连接成功后可以看到下图这个样子（点击看大图）：</p>
<div id="attachment_324" style="width: 710px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/15.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-324 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/15.png" alt="Vultr搭建SS教程" alt="远程连接VPS服务器" width="700" height="257" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/15.png 700w, https://www.vultrblog.com/wp-content/uploads/2018/07/15-300x110.png 300w" sizes="(max-width: 700px) 100vw, 700px" /></a><p class="wp-caption-text">远程连接VPS服务器</p></div>
<p>&nbsp;</p>
<p>连接成功后可以看到上图红框中的字样root@vult（root@ubuntu），然后直接在绿色光标处粘贴以下代码即可。</p>
<h2>三、Vultr搭建SS步骤</h2>
<h3>1.自动一键安装SS</h3>
<p>1.1、在绿色光标处中输入以下命令：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">wget --no-check-certificate -O shadowsocks.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadowsocks.sh<br />
chmod +x shadowsocks.sh<br />
./shadowsocks.sh 2&amp;gt;&amp;amp;1 | tee shadowsocks.log</div></div>
<p>&nbsp;</p>
<p>1.2、按照下图输入SS的密码，端口和加密方式（点击看大图）：</p>
<div id="attachment_325" style="width: 748px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/16.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-325 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/16.png" alt="Vultr搭建SS教程" alt="输入SS的密码，端口和加密方式" width="738" height="511" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/16.png 738w, https://www.vultrblog.com/wp-content/uploads/2018/07/16-300x208.png 300w" sizes="(max-width: 738px) 100vw, 738px" /></a><p class="wp-caption-text">输入SS的密码，端口和加密方式</p></div>
<p>&nbsp;</p>
<p>1.3、加密方式我这里选择的是“7”如图（点击看大图）：</p>
<div id="attachment_326" style="width: 889px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/17.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-326 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/17.png" alt="Vultr搭建SS教程" alt="加密方式选择" width="879" height="358" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/17.png 879w, https://www.vultrblog.com/wp-content/uploads/2018/07/17-300x122.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/17-768x313.png 768w" sizes="(max-width: 879px) 100vw, 879px" /></a><p class="wp-caption-text">加密方式选择</p></div>
<p>&nbsp;</p>
<p>1.4、安装可能需要时间，大家不必心急，耐心等待，等安装成功就会显示你SS的所有信息，如图（点击看大图）：</p>
<div id="attachment_327" style="width: 587px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/18.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-327 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/18.png" alt="Vultr搭建SS教程" alt="安装完成" width="577" height="222" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/18.png 577w, https://www.vultrblog.com/wp-content/uploads/2018/07/18-300x115.png 300w" sizes="(max-width: 577px) 100vw, 577px" /></a><p class="wp-caption-text">安装完成</p></div>
<p>&nbsp;</p>
<p>到这里一键安装SS已经完成，填写好配置信息就可以上网啦。</p>
<h3>2、手动安装SS</h3>
<p>2.1 、安装依赖包<br />
在XShell的控制台输入：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">curl &quot;https://bootstrap.pypa.io/get-pip.py&quot; -o &quot;get-pip.py&quot;</div></div>
<p>回车，再次输入：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">python get-pip.py</div></div>
<p>如图（点击看大图）：</p>
<div id="attachment_328" style="width: 844px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/19.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-328 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/19.png" alt="Vultr搭建SS教程" alt="安装依赖包" width="834" height="356" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/19.png 834w, https://www.vultrblog.com/wp-content/uploads/2018/07/19-300x128.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/19-768x328.png 768w" sizes="(max-width: 834px) 100vw, 834px" /></a><p class="wp-caption-text">安装依赖包</p></div>
<p>&nbsp;</p>
<p>2.2、安装SS</p>
<p>依次输入，以下代码（分两次输入，一段一次）：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">pip install --upgrade pip<br />
pip install shadowsocks</div></div>
<p>如图（点击看大图）：</p>
<div id="attachment_329" style="width: 844px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/20.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-329 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/20.png" alt="Vultr搭建SS教程" alt="安装SS" width="834" height="304" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/20.png 834w, https://www.vultrblog.com/wp-content/uploads/2018/07/20-300x109.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/20-768x280.png 768w" sizes="(max-width: 834px) 100vw, 834px" /></a><p class="wp-caption-text">安装SS</p></div>
<p>&nbsp;</p>
<p>2.3、创建SS配置文件</p>
<p>单用户配置方法：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">vi /etc/shadowsocks.json</div></div>
<p>输入以下内容，然后点ESC后输入:wq保存退出：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">{<br />
&quot;server&quot;: &quot;0.0.0.0&quot;,<br />
&quot;server_port&quot;: 2018,<br />
&quot;password&quot;: &quot;12345678&quot;,<br />
&quot;method&quot;: &quot;aes-256-cfb&quot;<br />
}</div></div>
<p>多用户配置方法：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">{<br />
&quot;server&quot;: &quot;0.0.0.0&quot;,<br />
&quot;port_password&quot;: {<br />
&quot;8381&quot;: &quot;password1&quot;,<br />
&quot;8382&quot;: &quot;password2&quot;,<br />
&quot;8383&quot;: &quot;password3&quot;,<br />
&quot;8384&quot;: &quot;password4&quot;<br />
},<br />
&quot;timeout&quot;: 300,<br />
&quot;method&quot;: &quot;aes-256-cfb&quot;<br />
}</div></div>
<p>以下以单用户配置方法为例，大家可以看着配置，如图（点击看大图）：</p>
<div id="attachment_330" style="width: 718px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/21.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-330 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/21.png" alt="Vultr搭建SS教程" alt="SS单用户配置方" width="708" height="203" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/21.png 708w, https://www.vultrblog.com/wp-content/uploads/2018/07/21-300x86.png 300w" sizes="(max-width: 708px) 100vw, 708px" /></a><p class="wp-caption-text">SS单用户配置方</p></div>
<p>&nbsp;</p>
<p>复制代码粘贴在Xshell里面，点击“ESC”后输入:wq保存退出，如图（点击看大图）：</p>
<div id="attachment_331" style="width: 821px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/22.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-331 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/22.png" alt="Vultr搭建SS教程" alt="点击“ESC”后输入:wq保存退出" width="811" height="492" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/22.png 811w, https://www.vultrblog.com/wp-content/uploads/2018/07/22-300x182.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/22-768x466.png 768w" sizes="(max-width: 811px) 100vw, 811px" /></a><p class="wp-caption-text">点击“ESC”后输入:wq保存退出</p></div>
<p>&nbsp;</p>
<p>2.4、配置防火墙</p>
<p>输入代码：</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">systemctl stop firewalld.service</div></div>
<p>如图（点击看大图）：</p>
<div id="attachment_332" style="width: 477px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/23.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-332 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/23.png" alt="Vultr搭建SS教程" alt="配置防火墙" width="467" height="34" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/23.png 467w, https://www.vultrblog.com/wp-content/uploads/2018/07/23-300x22.png 300w" sizes="(max-width: 467px) 100vw, 467px" /></a><p class="wp-caption-text">配置防火墙</p></div>
<p>&nbsp;</p>
<p>2.5、启动SS服务</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">ssserver -c /etc/shadowsocks.json -d start</div></div>
<p>2.6 关闭ShadowSocks服务</p>
<div class="codecolorer-container text railscasts" style="overflow:auto;white-space:nowrap;"><div class="text codecolorer">ssserver -c /etc/shadowsocks.json -d stop</div></div>
<p>如图（点击看大图）：</p>
<div id="attachment_333" style="width: 660px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/24.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-333 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/24.png" alt="Vultr搭建SS教程" alt="启动成功" width="650" height="150" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/24.png 650w, https://www.vultrblog.com/wp-content/uploads/2018/07/24-300x69.png 300w" sizes="(max-width: 650px) 100vw, 650px" /></a><p class="wp-caption-text">启动成功</p></div>
<p>&nbsp;</p>
<h2>四、连接SS</h2>
<p>SS客户端下载：</p>
<p>1、Windows客户端下载地址：<a href="http://p1hy9syru.bkt.clouddn.com/Shadowsocks-4.0.7.zip" target="_blank" rel="noopener">点我！点我！点我！</a></p>
<p>下载完成后进行解压，然后打开，如图（点击看大图）：</p>
<div id="attachment_334" style="width: 585px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/25.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-334 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/25.png" alt="Vultr搭建SS教程" alt="Windows客户端" width="575" height="566" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/25.png 575w, https://www.vultrblog.com/wp-content/uploads/2018/07/25-300x295.png 300w" sizes="(max-width: 575px) 100vw, 575px" /></a><p class="wp-caption-text">Windows客户端</p></div>
<p>&nbsp;</p>
<p>配置完成后，点击托盘中的小飞机，启用系统代理，飞机亮起，就可以上网啦，如图（点击看大图）：</p>
<div id="attachment_335" style="width: 335px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/26.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-335 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/26.png" alt="Vultr搭建SS教程" alt="SS小飞机" width="325" height="89" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/26.png 325w, https://www.vultrblog.com/wp-content/uploads/2018/07/26-300x82.png 300w" sizes="(max-width: 325px) 100vw, 325px" /></a><p class="wp-caption-text">SS小飞机</p></div>
<p>&nbsp;</p>
<p>2、安卓客户端下载地址：<a href="http://p1hy9syru.bkt.clouddn.com/shadowsocks.apk" target="_blank" rel="noopener">点我！点我！点我！</a></p>
<p>下载、安装，安装下图进行配置（点击看大图）：</p>
<div id="attachment_336" style="width: 483px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/27.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-336 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/27.png" alt="Vultr搭建SS教程" alt="安卓客户端" width="473" height="821" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/27.png 473w, https://www.vultrblog.com/wp-content/uploads/2018/07/27-173x300.png 173w" sizes="(max-width: 473px) 100vw, 473px" /></a><p class="wp-caption-text">安卓客户端</p></div>
<p>&nbsp;</p>
<p>3、测试结果</p>
<p>Youtube视频测试结果（点击看大图）：</p>
<div id="attachment_337" style="width: 1176px" class="wp-caption alignnone"><a href="https://www.vultrblog.com/wp-content/uploads/2018/07/28.png" class="fancybox" data-fancybox-group="button"><img class="wp-image-337 size-full" src="https://www.vultrblog.com/wp-content/uploads/2018/07/28.png" alt="Vultr搭建SS教程" alt="Youtube" width="1166" height="635" srcset="https://www.vultrblog.com/wp-content/uploads/2018/07/28.png 1166w, https://www.vultrblog.com/wp-content/uploads/2018/07/28-300x163.png 300w, https://www.vultrblog.com/wp-content/uploads/2018/07/28-768x418.png 768w, https://www.vultrblog.com/wp-content/uploads/2018/07/28-1024x558.png 1024w" sizes="(max-width: 1166px) 100vw, 1166px" /></a><p class="wp-caption-text">Youtube</p></div>
<p>&nbsp;</p>
<p>教程结束，请低调使用。（全文完）</p>
