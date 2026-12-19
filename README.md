# Favorder：Etsy 收藏与销售分析

![Favorder](images/banner.jpg)

**商店安装：** [Edge 加载项商店](https://microsoftedge.microsoft.com/addons/detail/aejngpahpecdlbdpphdofmlmfdkagdmd)（国内不用翻墙） · [Chrome 应用商店](https://chromewebstore.google.com/detail/bfekokjadkfgfkoklcaonmgnpgdidpdp) · [离线安装包](https://github.com/PepperSun/Favorder/releases/latest)

Etsy 收藏很多，订单却很少？Favorder 是一个免费的浏览器插件，帮你找到只收藏不下单的原因。

- 找出收藏多、订单少的商品
- 看懂买家在找什么
- 给出修改建议

完全免费，无需注册。数据只存在你自己的浏览器里，不会上传云端。

支持 Chrome、Edge，以及紫鸟、AdsPower、比特浏览器等 Chromium 内核的指纹浏览器。

## 安装

### 方式一：从商店安装（推荐）

商店安装的版本会自动更新。

- **Edge 加载项商店**（国内不用翻墙）：[安装 Favorder](https://microsoftedge.microsoft.com/addons/detail/aejngpahpecdlbdpphdofmlmfdkagdmd)
- **Chrome 应用商店**：[安装 Favorder](https://chromewebstore.google.com/detail/bfekokjadkfgfkoklcaonmgnpgdidpdp)

Edge 商店的插件也能装在 Chrome 上。在 Chrome 里打开 Edge 商店的链接，按页面提示操作即可。

### 方式二：下载离线安装包

商店打不开时，可以使用离线安装包。

1. 打开 [Releases 页面](https://github.com/PepperSun/Favorder/releases/latest)，下载 `favorder-版本号-offline.zip`。
2. 解压，得到 `favorder-版本号` 文件夹。请把它放在一个固定的位置，安装后不要删除或移动。
3. 按你使用的浏览器，完成下面的步骤。

**Chrome**

1. 在地址栏输入 `chrome://extensions` 并回车。
2. 打开右上角的「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择解压出来的文件夹。

**Edge**

1. 在地址栏输入 `edge://extensions` 并回车。
2. 打开左侧的「开发人员模式」。
3. 点击「加载解压缩的扩展」，选择解压出来的文件夹。

**指纹浏览器（紫鸟、AdsPower、比特浏览器等）**

各家的入口名称不同。一般在「扩展」或「插件」管理里，选择「本地上传」或「添加本地扩展」，上传 zip 文件或解压后的文件夹，再把插件分配给要使用的店铺环境。如果你的指纹浏览器支持从商店链接导入，也可以直接使用方式一里的链接。

### 离线安装包须知

- 离线安装的版本不会自动更新。有新版本时，请重新下载，替换原来的文件夹，再到扩展页面点击「重新加载」。
- 浏览器启动时如果提示「请停用开发者模式下的扩展程序」，这是浏览器对离线安装插件的常规提醒，请选择保留。

## 使用

1. 登录 Etsy，打开 Shop Manager。
2. 点击浏览器工具栏上的 Favorder 图标，按引导操作。
3. 打开 Listings 页面时，请把 **Stats** 开关打开，否则 Etsy 不会显示每个商品的数据。

![找出卡住的商品](images/stuck-listings.jpg)

![看懂买家](images/shoppers.jpg)

![修改建议](images/suggestions.jpg)

## 常见场景

### 收藏很多，订单很少？

这是我做卖家时最头疼的问题，也是我做 Favorder 的原因。

收藏多，说明用户感兴趣，只是兴趣还不足以让他们下单。Favorder 会继续分析收藏用户的行为，帮你找到可能的原因，比如：

- **价格偏高**：Favorder 会告诉你，你的商品比用户收藏的商品贵多少。这时候你可以考虑打个折，或者给收藏用户发一张力度更大的优惠券。
- **在选节日礼物**：Favorder 也能看出这个用户是不是一直在收藏节日礼品。如果是这样，可以考虑增加节日场景的商品图，或者写清楚节日前能送达。

用户收藏的原因有很多。Favorder 会尽量多读取数据，帮你找到错失用户的那个点。

### 浏览不多，订单也少？

新卖家常遇到这个问题。数据虽然不多，也能看出一些线索。

有浏览，说明你的标题和首图能吸引到一部分用户，别灰心。接下来可以看两个数：

- **平均每次访问的浏览数**：如果每次访问会看好几个商品，说明你其他商品的标题和首图也有吸引力。用户看完还是走了，没有收藏，也没有关注店铺，问题有可能在描述和其他商品图。这些 Favorder 都会帮你算出来。
- **广告点击率**（开通 Etsy Ads 后才有）：广告展示了多少次，有多少次变成了浏览。如果展示满 500 次，点击率还低于 1%，可以考虑先优化标题和首图。这个数 Favorder 也会帮你算出来。

## 隐私

Favorder 只读取你自己店铺的数据，数据只存在你的浏览器里，不会上传云端。详见[隐私政策](https://niin.cc/favorder/privacy)。

## 反馈

有问题或建议，可以在插件里点击「反馈问题」，也可以在本页面提交 [Issue](https://github.com/PepperSun/Favorder/issues)。

---

**English:** Favorder is a free browser extension for Etsy sellers. It finds listings that shoppers favorite but don't buy, and suggests what to change. Install it from the [Chrome Web Store](https://chromewebstore.google.com/detail/bfekokjadkfgfkoklcaonmgnpgdidpdp) or [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/aejngpahpecdlbdpphdofmlmfdkagdmd).

### Many favorites, few orders?

This was my biggest problem as a seller, and it is why I made Favorder.

Many favorites tell you that shoppers are interested. But the interest is not yet sufficient for an order. Favorder examines what these shoppers do, and finds possible causes. For example:

- **The price is high.** Favorder tells you how much more your listing costs than the items that the shopper favorited. You can think about a discount, or a larger coupon for shoppers who favorited the listing.
- **The shopper looks for a holiday gift.** Favorder also finds if a shopper favorites holiday gifts again and again. If so, you can add holiday photos, or tell shoppers clearly that the order arrives before the holiday.

Shoppers favorite items for many reasons. Favorder collects as much data as possible to find the point where you lost the shopper.

### Few views, few orders?

New sellers often have this problem. You do not have much data yet, but the data still gives you some clues.

If you have views, your title and first photo attract some shoppers. Do not give up. Next, look at two numbers:

- **Views for each visit.** If shoppers look at many listings in one visit, the titles and first photos of your other listings also attract them. If shoppers still leave without a favorite or a shop follow, the cause can be in the description and the other photos. Favorder calculates these numbers for you.
- **Click rate on Etsy Ads** (only if you use Etsy Ads). This is the percentage of ad views that become clicks. If an ad has 500 views or more and the click rate is less than 1%, think about changes to the title and first photo first. Favorder also calculates this number for you.
