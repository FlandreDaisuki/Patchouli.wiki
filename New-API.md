# New API

## getUserIllustData
* url: `/ajax/user/{{user_id}}/illusts`
* method: `GET`
* param: `ids[0]={{illust_id[0]}}&ids[1]={{illust_id[1]}}&...`
  * limit≧65
### response
* type: json
```
// https://www.pixiv.net/ajax/user/72731/illusts?ids[0]=60499722
{
  error: false,      // Boolean
  message: "",       // String
  body: {
    60499722: {
      illustId: "60499722",
      illustTitle: "おくち紅魔館まとめ",
      illustType: 0,
      xRestrict: 0,
      isMuted: false,
      url: "https://i.pximg.net/c/240x240/img-master/img/2016/12/23/09/42/32/60499722_p0_master1200.jpg",
      tags: [
        "東方",
        "東方",
        "東方",
      ]
    }
  }
}


isMuted	false
url	"https://i.pximg.net/c/240x240/img-master/img/2016/12/23/09/42/32/60499722_p0_master1200.jpg"
tags	
0	"東方"
1	"レミリア・スカーレット"
2	"紅美鈴"
3	"パチュリー・ノーレッジ"
4	"紅魔館メンバー"
5	"口"
6	"フランドール・スカーレット"
7	"十六夜咲夜"
8	"R-15"
9	"東方Project7500users入り"
userId	"72731"
isBookmarkable	true
bookmarkData	
id	"3030585569"
private	false
width	679
height	800
pageCount	6
```