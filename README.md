# 洛雪音源 · Dialen音源（LX Music 自定义音源）

一份 LX Music 自定义音源：**Dialen音源 v1.0.15**（2026-12-26）。

每个平台由多条实测优选的线路组成回退链：某条线路失败自动切换下一条；每条播放链接在交付前先**验真**（检查状态码、内容类型、文件大小与歌曲时长是否匹配），拒绝占位文件和试听片段；请求的高音质在全线失败时自动逐级降档，绝不拿假文件充数。失败线路有 45 秒冷却，已验真链接缓存 15 分钟。本音源不写死任何第三方密钥、无统计上报、无远程配置依赖。新增**汽水音乐兜底线**：某平台本线全灭时，按歌名+歌手在汽水音乐里匹配同首歌取真链（只在兜底时触发，平时不走汽水）。

## 导入方法

**方法一：在线链接（推荐）**
打开 LX Music → 设置 → 自定义音源（音源设置）→ 添加/导入，填入 raw 链接：

```
https://raw.githubusercontent.com/dialen2/lx-music-source/main/lx-source.js
```

**方法二：本地文件**
下载本仓库的 `lx-source.js`（仓库里的中文名文件 `Dialen音源-v1.0.15.js` 是同一内容的副本），在 LX Music 的自定义音源里选择本地文件导入即可。

## 平台与线路构成

| 平台 | 线路（按优先级） |
| --- | --- |
| 网易 wy | GD Studio → 栖杰 Meting（128k/320k）→ 海棠 wy_song_kw（128k standard / flac·hires lossless，hq 为 30 秒试听不接入）→ oiapi → 青椒 Song_V1；歌词/封面走 GD |
| QQ 音乐 tx | （填自己的 Cookie 时）官方 vkey 出票 → tang 接口（无密钥，flac 真无损）→ vkeys.cn v1（仅 flac/hires 档，4922kbps 真 Hi-Res）→ 讯飞思专用接口（偶发抖动时源内最多重试 3 次） |
| 酷我 kw | 酷我官方 mobi 直连 → 星海后端（yy.kxwa.top → zrcdy 兜底，128k/320k/flac 三档，flac 真无损）→ 念心 nxinxz 跳转线（128k/320k，验真后交付；flac 档为短片段不接入）→ 海棠 kw.php（128k std / 320k hq，flac 上限 320k 不接入） |
| 酷狗 kg | 星海后端（yy.kxwa.top → zrcdy 兜底，令牌为客户端自生成的设备信息，无密钥） |
| 咪咕 mg | oiapi 溯音咪咕（按歌名+歌手核对，只出 128k）→ 星海后端（yy.kxwa.top → zrcdy 兜底）→ xcvts 关键词线 |
| 五平台兜底 | 本线全灭时走汽水音乐（星海后端 qs.php 搜歌、歌名+歌手双重核对；320k/flac/hires 优先 Luna 直连无损档，128k 优先星海取链且交付前验流，互为回退） |

## 已知边界

- **tx（QQ 音乐）**：2026-12-06 新增 tang 无密钥线（tang.api.s01s.cn），VPS 出口验真：成都（328.10s）standard 约 98k、hq 约 193k、sq 为真 FLAC（781kbps、32010292 字节、fLaC 魔数），晴天（269.82s）sq FLAC 1643kbps；标注付费的歌同样全长出链。tx flac 自此无 Cookie 亦可出真无损；320k 档实出约 192k（源内验真按时长把关，短片段自动落下一线）。tx 仍支持填入自己的 QQ 音乐 Cookie 走官方 vkey 出票（可选，优先级最高）：把源文件配置区的 `TX_COOKIE` 填为网页版 y.qq.com 登录后的整串 Cookie 即可；Cookie 只应保存在本地，切勿提交到公开仓库或外传。2026-12-07：QQ Cookie VipLogin 仍回 code=500003（自 12-02 失效），需重新粘贴整串 Cookie 后私用版才恢复 vkey 出票；公开版不受影响。2026-12-08：VPS 出口复查 VipLogin 仍为 code=500003，未恢复，继续等重贴。2026-12-12：新增 vkeys.cn v1 线（api.vkeys.cn/music/tencent/song/link，code 0、4922kbps，音频 206、202219368 字节 fLaC，对 328s 真 Hi-Res；只接 flac/hires 档，v2 geturl 当日仍 503）；VipLogin 仍为 code=0 但 identity 全 0（vip/svip/level/expire 均为 0），Cookie 仍失效，继续等重贴。2026-12-15：tang 线自 12-14 起双出口超时连断第二日，tx 链重排——vkeys song/link 带 quality 分档置于讯飞思之前（320k quality=8 出 13124106 字节真 320k、flac quality=10 出 32010292 字节 fLaC、hires quality=14 出 202219368 字节 fLaC，VPS 出口验真；128k quality=6 被账号风控 code=110001 不接入），tang 降为末位备线；tx 320k 自此有真 320k 线。QQ Cookie VipLogin 仍 code=0、identity 全 0，仍失效等重贴。
- **kw（酷我）**：官方直连线有地区限制，海外出口会失败，靠后面的回退线兜底。2026-12-07 新增星海后端 kw 线（source=kw，源自新仓 chen006412-Sy/lx-music-sources 内 kw-gequbao-hybrid 脚本的评估）：VPS 出口验真成都（328s）128k 4726871 字节、320k 11816922 字节、flac 58614263 字节 audio/flac fLaC 魔数，三档均真链且无 ekey，yy1/yy 双域出票（zrcdy 仍 429 限额）；kw flac 自此有真无损线，源内对星海后端返回的加密音频（ekey/mflac/mgg）直接拒收落下一线。该脚本的另一通道歌曲宝 gequbao.com 双出口均被 Cloudflare 拦（VPS 403、沙盒超时/403），未验通、不吸收；其酷我搜索 search.kuwo.cn 双出口均通（12 条结果），暂未接入（已有星海 kw 直解与汽水兜底覆盖同类需求）。2026-12-08：星海发布 v3.2.23，旧域名 yy1.zddyr.top / yy.zddyr.top 被注册局封禁（今日起 NXDOMAIN），新域 yy.kxwa.top 已接替并经 VPS 验真（kw 三档与旧域数值一致：128k 4726871、320k 11816922、flac 58614263 字节 fLaC）；zrcdy 保留作第二兜底（其 /lx/api/ 未授权日限额今日已用完、回 429）。2026-12-12：新增海棠 kw.php 线（musicapi.haitangw.net，std 4726871 字节、hq 11816922 字节，均为 206 ID3；flac 档上限 320k 不接入），置于念心线之后。
- **mg（咪咕）**：2026-12-02 新增 oiapi 溯音咪咕线（只出 128k，按歌名+歌手双重核对防串歌；320k 请求自动降级到 128k），咪咕恢复 128k 可播；星海 mg 上游仍 404/403、xcvts 仍不可用；本线全灭时汽水兜底可出约 260k。2026-12-07：星海 mg 上游仍 404（yy1/yy 502、zrcdy 429），oiapi 咪咕 VPS 验真正常（206 audio/mpeg 5249778 字节）。2026-12-08：星海 mg 在新域 yy.kxwa.top 仍 502 上游 404；oiapi 咪咕经引号化探针复核两次一致（206 audio/mpeg 5249778 字节、ID3 魔数），128k 可播。
- **kg（酷狗）**：2026-12-03 星海后端三域全灭（yy1/yy 上游 403、zrcdy 未授权日配额 10000 次已用完），当日暂无可用线；2026-12-04 yy1/yy 已恢复出票（zrcdy 仍 429 限额），kg 恢复可用；2026-12-05 yy1/yy 上游又回 403（zrcdy 仍 429），kg 暂由汽水兜底承接，星海后端时好时坏、持续观察。2026-12-07：yy1/yy 上游又回 403（zrcdy 仍 429），kg 继续由汽水兜底承接。2026-12-08：旧域名 yy1.zddyr.top / yy.zddyr.top 被注册局封禁、今日起 NXDOMAIN；新域 yy.kxwa.top 已接替，VPS 验真 kg 320k 13124106 字节（对 5:28 时长、ID3 魔数），kg 恢复直出。
- **wy（网易）**：2026-12-05 GD 全线 503（取链与歌词/封面同挂）；2026-12-06 新增栖杰 Meting 线（api.qijieya.cn，302 跳转网易官方 CDN），VPS 验真：成都 br=128 出 5249611 字节、br=320 出 13123962 字节，与 328s 时长精确相符；oiapi 当日只出 30 秒试听（源内验真会拦截并落下一线）。歌词/封面走 GD。2026-12-07：GD 已恢复（128k/320k/flac/hires 四档均 200，flac 32260622 字节 fLaC，歌词/封面均 200）；oiapi 当日音频 403、青椒 Song_V1 无 URL，两条备线暂挂，链内已有兜底。2026-12-08：GD 四档与歌词/封面均正常（数值与昨日一致）；oiapi 音频仍 403、青椒仍无 URL；新仓 vafyl/lx06-music-source 的网易官方直连接口双出口回 200 但 url 为空（境外不出链），未验通、不吸收。2026-12-12：GD 全线 521（取链与歌词/封面同挂）；新增海棠 wy_song_kw 线（standard 5249611 字节、lossless 32260622 字节 fLaC，与 GD 同源文件；hq 档仅 481115 字节约 30 秒试听，明确不接入），置于栖杰之后，flac/hires 由其承接，歌词/封面仍等 GD 恢复。
- **汽水兜底**：2026-12-04 新增。走星海后端 qs 通道（qs.php 搜歌 + source=qs 取链），VPS 出口验真：成都 赵雷三档均出真链（highest 约 260k/10680201 字节、higher 约 132k/5425436 字节、medium 约 68k/2798683 字节，均为 200 audio/mp4，对 5:28 时长）；按歌名+歌手双重核对、时长相差 30 秒以上跳过该候选，错歌名直接拒绝。汽水无 LX 原生平台位，只作跨平台兜底，不单独成源。2026-12-08：汽水通道随星海后端迁到新域 yy.kxwa.top 并验真通过（搜歌 n=7、取链 highest 260167bps、音频 200 audio/mp4 10680201 字节）；zrcdy 的 qs.php 搜歌仍通，但其 /lx/api/ 取链因日限额回 429。2026-12-12：汽水搜歌 10:02 曾双域 502/504（kxwa 502、zrcdy 504），随后恢复——复查双域均 200 n=8，zrcdy 的 qs.php 亦恢复（自 12-08 起连续四日 504 后首次恢复），通道健康。
- **康旗线已移除**：ncm.kangqiovo.com 连续两日失效（12-03 超时、12-04 回 500「请完成验证操作」），v1.0.6 已从 wy 链删除。
- **wwwweb 线已移除**：c.wwwweb.top 自 2026-12-03 起全平台回 410「外部接口已停用，请使用官方客户端」，v1.0.5 已从 wy/kw 链删除。

## 更新

本仓库每天自动复测全部线路并更新优化；用在线链接导入的 LX Music 会获取到最新版。

仅供学习交流，请支持正版。

2026-12-17：vkeys 分档可用性轮换（VPS+沙盒双出口验真）——quality=6 转为可用（127kbps、5249755 字节真 128k），接入 tx 128k 档置于讯飞思之前；quality=10 转为 code=110001 风控，flac 档改为先试 quality=10、被风控自动改试 quality=14（202219368 字节 fLaC 真 Hi-Res）。同日星海 kg 上游 403、oiapi 咪咕连续第三日系统繁忙，均由汽水兜底承接。QQ Cookie 仍失效（VipLogin code=0、identity 全 0），等重贴。

2026-12-26：v1.0.15。GD 全线 521（取链四档与歌词/封面同挂，VPS+沙盒双出口复查一致）；wy 128k/320k 由栖杰承接、flac/hires 由汽水 Luna 无损兜底承接，整链可播，唯歌词/封面此前只走 GD 而全挂——本版歌词加栖杰 Meting type=lrc 兜底、封面加歌曲自带 img 与网易官方详情 album.picUrl 兜底，桩回归 14/14 + 歌词/封面恢复。同日 vkeys 分档再轮换（q6 风控、q10 恢复）、星海 qs 流代理音频再超时（Luna 承接）、海棠 wy 连续第六日 404、oiapi 咪咕连续第十二日不可用、tang 连断第十三日，均有链内承接。QQ Cookie 仍失效（VipLogin code=0、identity 全 0），等重贴。
