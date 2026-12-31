# CONFIG 配置结构示例

全部个性化内容集中一处，换客户只改这里。模块开关对应定价档位：49 基础全关、99 标准开部分、199 豪华全开；样品默认全开，`?tier=basic/standard/deluxe` 预览三档。

```js
const CONFIG = {
  groom: "王小帅",
  bride: "陈 美",
  groomIntro: { nickname: "大家都叫他「帅帅」", line: "一句话介绍", photo: "assets/groom.jpg" },
  brideIntro: { nickname: "朋友都叫她「美美」", line: "一句话介绍", photo: "assets/bride.jpg" },
  weddingISO: "2027-05-20T12:00:00+08:00",
  dateCN: "05月20日 中午12:00",
  lunar: "农历四月十五",
  weekday: "星 期 四",
  venue: "深圳香格里拉大酒店 · 3F 大宴会厅",
  venueAddr: "深圳市罗湖区建设路1002号",
  phone: "13800000000",
  heroPhoto: "assets/hero.jpg",
  story: [
    { when: "二零二三 · 初 见", title: "一杯咖啡的时间", img: "assets/story.jpg", text: "……" }
  ],
  gallery: ["assets/hero.jpg", "assets/story.jpg", "assets/hands.jpg"],
  schedule: [
    { time: "11:30", item: "迎宾签到" },
    { time: "12:28", item: "婚礼仪式" },
    { time: "13:00", item: "婚宴开席" }
  ],
  secondBanquet: { dateCN: "05月22日 18:00", venue: "回门答谢宴地点", venueAddr: "地址" },
  livestream: { time: "12:00 开始", url: "" },
  preweddingVideo: { embedUrl: "" }, // 腾讯视频/B站嵌入，禁用 YouTube
  music: { src: "assets/music.mp3", credit: "曲名 / 演奏者 / 公版来源" },
  seedBlessings: [
    { name: "李小明", text: "百年好合，永结同心！" }
  ],
  modules: {
    livestream:      { enabled: true },  // 199 豪华
    preweddingVideo: { enabled: true },  // 199 豪华
    secondBanquet:   { enabled: true },  // 99 标准起
    groomBrideIntro: { enabled: true },  // 99 标准起
    saveCard:        { enabled: true }   // 99 标准起
  }
};
```

回执数据结构（正式版接 CloudBase 云函数+数据库收集）：

```js
{ name: "宾客姓名", attendance: "欣然赴约", guests: 2, message: "祝福留言", createdAt: "2027-05-01T10:00:00+08:00" }
```
