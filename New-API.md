# New API

* [getUserData](#getuserdata)
  * [response](#response)
* [getUserIllustsData](#getuserillustsdata)
  * [response](#response-1)
* [getIllustBookmarkData](#getillustbookmarkdata)
  * [response](#response-2)
* [getIllustData](#getillustdata)
  * [response](#response-3)
* [getIllustUgoiraMeta](#getillustugoirameta)
  * [response](#response-4)
* [postIllustLike](#postillustlike)
  * [response](#response-5)
* [postAddBookmark](#postaddbookmark)
  * [response](#response-6)
* [postRPCDeleteBookmark / postRPCAddBookmark](#postrpcdeletebookmark--postrpcaddbookmark)
  * [response](#response-7)

## pre-define struct

### DynamicHTMLScriptURL
Return a script string that will call `document.write`

### IdString
Return a string that is integer number greater than 0

### SmallIllustData
```js
{
  id: IdString,
  title: String,
  illustType: Number, // 0 -> illust; 1 -> manga; 2 -> ugoira
  xRestrict: Number, // ???
  url: URLString,
  tags: String[],
  userId: IdString,
  width: Number,
  height: Number,
  pageCount: Number,
  isBookmarkable: Boolean,
  bookmarkData: null || {
    id: IdString,
    private: Boolean,
  },
}
```

## getUserData
* url: `/ajax/user/{{user_id}}`
* method: `GET`

### response
```js
{
  error: Boolean,
  message: String,
  body: {
    userId: IdString,
    name: String,
    image: URLString,
    imageBig: URLString,
    premium: Boolean,
    isFollowed: Boolean,
    background: null || {
      repeat: String, // repeat-y / repeat / no-repeat
      color: null || ColorHex, // [A-Z0-9]{6}
      url: URLString,
    },
    partial: Number,
  },
}
```
## getUserIllustsData
* url: `/ajax/user/{{user_id}}/illusts`
* method: `GET`
* param: `ids[]={{illust_id[0]}}&ids[]={{illust_id[1]}}&...`
  * limit≧65

### response
```js
{
  error: Boolean,
  message: String,
  body: {
    ...
    [illustId]: { isMuted: Boolean } extends SmallIllustData,
  },
}
```
## getUserProfileData
* url: `/ajax/user/{{user_id}}/profile/all`
* method: `GET`

### response
```js
{
  error: Boolean,
  message: String,
  body: {
    illusts: {
      ...
      [illustId]: SmallIllustData
    }
    manga: {
      ...[illustId]: SmallIllustData
    },
    novels: [], // ???
    mangaSeries: [], // ???
    pickup: [], // ???
    bookmarkCount: {
      public: {
        illust: Number,
        novel: Number
      },
      private: {
        illust: Number,
        novel: Number
      }
    },
    zoneConfig: {
      header: DynamicHTMLScriptURL,
      footer: DynamicHTMLScriptURL,
      logo: DynamicHTMLScriptURL,
    },
  },
}
```

## getUserBookmarkData
* url: `/ajax/user/${user_id}/illusts/bookmarks`
* method: `GET`
* param: `limit=&offset=&rest=&tag=`
  * offset, limit: fetch `offset` data from `offset`
  * rest: `show` as public, `hide` as private
  * tag: tag string

### response
```js
{
  error: Boolean,
  message: String,
  body: {
    works: ({ profileImgUrl: URLString } extends SmallIllustData)[],
    total: Number,
  },
}
```

## getIllustBookmarkData
* url: `/ajax/illust/{{illust_id}}/bookmarkData`
* method: `GET`

### response
```js
{
  error: Boolean,
  message: String,
  body: {
    illustId: IdString,
    isBookmarkable: Boolean,
    bookmarkData: null || {
      id: IdString,
      private: Boolean,
    },
  },
}
```

## getIllustData
* url: `/ajax/illust/{{illust_id}}`
* method: `GET`

### response
```
/* /ajax/illust/60499722 */
{
  error: Boolean,
  message: String,
  body: {
    illustId: IdString,
    illustTitle: String,
    illustComment: String,
    id: IdString, // the same as illustId
    title: String, // the same as illustTitle
    description: String, // the same as illustComment
    illustType: Number, // 0 -> illust; 1 -> manga; 2 -> ugoira
    createDate: DateString, // like Date.prototypr.toISOString but no Z; yyyy-mm-ddTHH:MM:SS+00:00
    uploadDate: DateString,
    restrict: Number, // ???
    xRestrict: Number, // ???
    urls: {
      mini: URLString,
      mini: URLString,
      mini: URLString,
      mini: URLString,
    },
    "illustId": "60499722",
    "illustTitle": "おくち紅魔館まとめ",
    "illustType": 0,                    // 0: illust, 1: manga, 2:ugoira
    "illustComment": "おくちです",
    "createDate": "2016-12-23T00:42:32+00:00",
    "uploadDate": "2016-12-23T00:42:32+00:00",
    "restrict": 0,
    "xRestrict": 0,
    "urls": {
      "mini": "https://i.pximg.net/c/48x48/img-master/img/2016/12/23/09/42/32/60499722_p0_square1200.jpg",
      "thumb": "https://i.pximg.net/c/240x240/img-master/img/2016/12/23/09/42/32/60499722_p0_master1200.jpg",
      "small": "https://i.pximg.net/c/540x540_70/img-master/img/2016/12/23/09/42/32/60499722_p0_master1200.jpg",
      "regular": "https://i.pximg.net/img-master/img/2016/12/23/09/42/32/60499722_p0_master1200.jpg",
      "original": "https://i.pximg.net/img-original/img/2016/12/23/09/42/32/60499722_p0.png"
    },
    "tags": {
      "authorId": "72731",
      "isLocked": false,
      "tags":[{
        "tag": "東方",
        "locked": true,
        "deletable": false,
        "userId": "72731",
        "romaji": "touhou-toubou-higashikata",
        "translation": {
          "en": "Touhou"
        },
        "userName": "あさ"
      }, {
        "tag": "レミリア・スカーレット",
        "locked": false,
        "deletable": true,
        "romaji": "remiriasuka-retto",
        "translation": {
          "en": "remilia scarlet"
        }
      }, {
        "tag": "紅美鈴",
        "locked": false,
        "deletable": true,
        "romaji": "honnmeirinn",
        "translation": {
          "en": "hong meiling"
        }
      }, {
        "tag": "パチュリー・ノーレッジ",
        "locked": false,
        "deletable": true,
        "romaji": "pachuri-no-rejji",
        "translation": {
          "en":"patchouli knowledge"
        }
      }, {
        "tag": "紅魔館メンバー",
        "locked": false,
        "deletable": true,
        "romaji": "koumakannmennba-"
      }, {
        "tag": "口",
        "locked": false,
        "deletable": true,
        "romaji": "kuchi"
      }, {
        "tag": "フランドール・スカーレット",
        "locked": false,
        "deletable": true,
        "romaji": "furanndo-rusuka-retto",
        "translation": {
          "en": "Flandre Scarlet"
        }
      }, {
        "tag": "十六夜咲夜",
        "locked": false,
        "deletable": true,
        "romaji": "izayoisakuya",
        "translation": {
          "en": "sakuya izayoi"
        }
      }, {
        "tag": "R-15",
        "locked": false,
        "deletable": true,
        "romaji": null
      }, {
        "tag": "東方Project7500users入り",
        "locked": false,
        "deletable": true,
        "romaji": "touhoupurojekutonanasenngohyakuyu-za-zuiri"
      }],
      "writable":true
    },
    "storableTags": [
      "zIv0cf5VVk",
      "tTvZK72fmv",
      "2vr9uR1Ge4",
      "sIvsEMlQNn",
      "U0_XNdzJsc",
      "yUF1dDFN-u",
      "-IrOV3901X",
      "1GBicHu4Rs",
      "AzN06wIUMm",
      "Kzwb_D669F"
    ],
    "userId": "72731",
    "userName": "あさ",
    "userAccount": "asariririririr",
    "userIllusts": {
      "68578759":null,
      "65383719":null,
      "65372428":null,
      "63080779":null,
      "62921314":null,
      "62730072":null,
      "61444398": {
        "illustId": "61444398",
        "illustTitle": "ダンガンロンパv3まとめ",
        "illustType": 0,
        "xRestrict": 0,
        "url": "https://i.pximg.net/c/240x240/img-master/img/2017/02/14/06/01/22/61444398_p0_master1200.jpg",
        "tags": [
          "ニューダンガンロンパV3",
          "春川魔姫",
          "赤松楓",
          "白銀つむぎ",
          "東条斬美",
          "夢野秘密子",
          "天海蘭太郎",
          "最原終一",
          "星竜馬",
          "ニューダンガンロンパV3_500users入り"
        ],
        "userId": "72731",
        "width": 686,
        "height": 800,
        "pageCount": 10,
        "isBookmarkable": true,
        "bookmarkData": null
      },
      "60499722": {
        "illustId": "60499722",
        "illustTitle": "おくち紅魔館まとめ",
        "illustType": 0,
        "xRestrict": 0,
        "url": "https://i.pximg.net/c/240x240/img-master/img/2016/12/23/09/42/32/60499722_p0_master1200.jpg",
        "tags": [
          "東方",
          "レミリア・スカーレット",
          "紅美鈴",
          "パチュリー・ノーレッジ",
          "紅魔館メンバー",
          "口",
          "フランドール・スカーレット",
          "十六夜咲夜",
          "R-15",
          "東方Project7500users入り"
        ],
        "userId": "72731",
        "width": 679,
        "height": 800,
        "pageCount": 6,
        "isBookmarkable": true,
        "bookmarkData": {
          "id": "3030585569",
          "private": false
        }
      },
      "58840673": {
        "illustId": "58840673",
        "illustTitle": "紅魔郷たくさん",
        "illustType": 0,
        "xRestrict": 0,
        "url": "https://i.pximg.net/c/240x240/img-master/img/2016/09/06/00/35/03/58840673_p0_master1200.jpg",
        "tags": [
          "東方",
          "東方紅魔郷",
          "ルーミア",
          "チルノ",
          "紅美鈴",
          "レミリア・スカーレット",
          "フランドール・スカーレット",
          "十六夜咲夜",
          "パチュリー・ノーレッジ",
          "東方Project3000users入り"
        ],
        "userId": "72731",
        "width": 1010,
        "height": 618,
        "pageCount": 7,
        "isBookmarkable": true,
        "bookmarkData": {
          "id": "2641854611",
          "private": false
        }
      },
      "57425037":null,
      "56712848":null,
      "55961025":null,
      "53959881":null,
      "44684937":null,
      "42522762":null,
      "39119414":null,
      "38053910":null,
      "37125534":null,
      "37058440":null,
      "33973951":null,
      "31764886":null,
      "30991167":null,
      "28930186":null,
      "26716528":null,
      "26273182":null,
      "25186407":null
    },
    "likeData": true,
    "width": 679,
    "height": 800,
    "pageCount": 6,
    "bookmarkCount": 8753,
    "likeCount": 7940,
    "commentCount": 70,
    "responseCount": 0,
    "viewCount": 76592,
    "isHowto": false,
    "isOriginal": false,
    "imageResponseOutData": [],
    "imageResponseData": [],
    "imageResponseCount": 0,
    "pollData": null,
    "seriesNavData": null,
    "descriptionBoothId": null,
    "comicPromotion": null,
    "contestBanners": [],
    "factoryGoods": {
      "integratable": false,
      "integrated": false
    },
    "isBookmarkable": true,
    "bookmarkData": {
      "id": "3030585569",
      "private": false
    },
    "zoneConfig": {
      "300x250": {
        "url": "https://d.pixiv.org/show?zone_id=illust_rectangle&format=js&s=1&up=0&a=25&ng=g&l=ja&pla_spa=1&K=e4753e7826&ab_test_digits_first=6&ab_test_digits_second=1&Yuid=OTBTKQE93&suid=Pfsa0ci03b190cy2n&num=5b21439f255&t=RTJMXD26Ak&t=tgP8r-gOe_&t=Mezz_Dzov-&t=m3EJRa33xU&t=7eQw69bujS&t=hfCvniImMk&t=Lt-oEicbBr&t=THI8rtfzKo&t=BU9SQkS-zU&t=kGYw4gQ11Z&t=ViR_7tnyEI&t=0xsDLqCEW6&t=zIv0cf5VVk&t=jH0uD88V6F&t=BEa426Zwwo&t=kqu7T68WD3&t=KN7uxuR89w&t=HnJ0MouDn0&t=TMZ8IHA9H4&t=ilrMB93OMp&t=cpt_Nk5mjc&t=0GyqV8JLK3&t=nJibHcWHjR&t=NpsIVvS-GF&t=x_jB0UM4fe&t=-IrOV3901X&t=vnydhfA2BB&t=Qa8ggRsDmW&t=sLQ8trav9X&t=5KBe_T7gSU&t=6zWyH7Xt2n&t=cnYzQ3Hl-z&t=81BOcT1ZAV&t=EUwzYuPRbU&t=tTvZK72fmv&t=q9aqf8f-fZ&t=rXMtvdhPYr&t=cLKuAZBgE6&t=2vr9uR1Ge4&t=1GBicHu4Rs&t=sIvsEMlQNn&t=MSGqmxsUO0&t=yPNaP3JSNF&t=5uwCFQmf8R&t=bsw9MCIN-u&t=HLTvFcV98c&t=5oVdwz9LyP&t=yRW6jUeLh0&t=f4V1aCLsyM&t=28gdfFXlY7&t=gpglyfLkWs&t=hzLsBUtKYm&t=pYlUxeIoeg&t=U0_XNdzJsc&t=yUF1dDFN-u&t=AzN06wIUMm&t=Kzwb_D669F&t=q303ip6Ui5&t=TCnz1buGzH&t=tIqkVZurKP&t=azESOjmQSV&t=18TSf2zYVV&t=NPR9x1NX6Z&t=J-CsfOKhm5&t=y8GNntYHsi&t=EGefOqA6KB&t=at5kYG0Mvu&t=J99Gky7rC1&t=G-1lNBdD_I&t=eQO7Nnq-Qm&t=Itu6dbmwxu&t=mFuvKdN_Mu&t=LJo91uBPz4&t=NuYMgZ4ob5&t=MM6RXH_rlN&t=5RvyKm3yea&t=0Sds1vVNKR&t=w8ffkPoJ_S&t=xZ6jtQjaj9&t=iFcW6hPGPU&t=65aiw_5Y72&t=-NTcDWQH3V&t=NBK37t_oSE&t=_pwIgrV8TB&t=qWVdd16zmj&t=yv-MdmoUJ0&t=5oPIfUbtd6&t=pbqZN4OQf8&t=mWkK54Tv3w&t=ewYrhRYcaq&t=1F9SMtTyiX&t=8MBE-CheVG&t=rqvM6GS14_&t=cqG-yQnJkm&t=Ce-EdaHA-3&t=VAB5BXKOPk&t=yzHYrrR9mN&t=GvZOIBNWnQ&t=TqkJ-zrPT2&t=fAH-uXqd9x"
      },
      "header": {
        "url": "https://d.pixiv.org/show?zone_id=header&format=js&s=1&up=0&a=25&ng=g&l=ja&pla_spa=1&K=e4753e7826&ab_test_digits_first=6&ab_test_digits_second=1&Yuid=OTBTKQE93&suid=Pfsa0ci03mqum4eci&num=5b21439f412&t=RTJMXD26Ak&t=tgP8r-gOe_&t=Mezz_Dzov-&t=m3EJRa33xU&t=7eQw69bujS&t=hfCvniImMk&t=Lt-oEicbBr&t=THI8rtfzKo&t=BU9SQkS-zU&t=kGYw4gQ11Z&t=ViR_7tnyEI&t=0xsDLqCEW6&t=zIv0cf5VVk&t=jH0uD88V6F&t=BEa426Zwwo&t=kqu7T68WD3&t=KN7uxuR89w&t=HnJ0MouDn0&t=TMZ8IHA9H4&t=ilrMB93OMp&t=cpt_Nk5mjc&t=0GyqV8JLK3&t=nJibHcWHjR&t=NpsIVvS-GF&t=x_jB0UM4fe&t=-IrOV3901X&t=vnydhfA2BB&t=Qa8ggRsDmW&t=sLQ8trav9X&t=5KBe_T7gSU&t=6zWyH7Xt2n&t=cnYzQ3Hl-z&t=81BOcT1ZAV&t=EUwzYuPRbU&t=tTvZK72fmv&t=q9aqf8f-fZ&t=rXMtvdhPYr&t=cLKuAZBgE6&t=2vr9uR1Ge4&t=1GBicHu4Rs&t=sIvsEMlQNn&t=MSGqmxsUO0&t=yPNaP3JSNF&t=5uwCFQmf8R&t=bsw9MCIN-u&t=HLTvFcV98c&t=5oVdwz9LyP&t=yRW6jUeLh0&t=f4V1aCLsyM&t=28gdfFXlY7&t=gpglyfLkWs&t=hzLsBUtKYm&t=pYlUxeIoeg&t=U0_XNdzJsc&t=yUF1dDFN-u&t=AzN06wIUMm&t=Kzwb_D669F&t=q303ip6Ui5&t=TCnz1buGzH&t=tIqkVZurKP&t=azESOjmQSV&t=18TSf2zYVV&t=NPR9x1NX6Z&t=J-CsfOKhm5&t=y8GNntYHsi&t=EGefOqA6KB&t=at5kYG0Mvu&t=J99Gky7rC1&t=G-1lNBdD_I&t=eQO7Nnq-Qm&t=Itu6dbmwxu&t=mFuvKdN_Mu&t=LJo91uBPz4&t=NuYMgZ4ob5&t=MM6RXH_rlN&t=5RvyKm3yea&t=0Sds1vVNKR&t=w8ffkPoJ_S&t=xZ6jtQjaj9&t=iFcW6hPGPU&t=65aiw_5Y72&t=-NTcDWQH3V&t=NBK37t_oSE&t=_pwIgrV8TB&t=qWVdd16zmj&t=yv-MdmoUJ0&t=5oPIfUbtd6&t=pbqZN4OQf8&t=mWkK54Tv3w&t=ewYrhRYcaq&t=1F9SMtTyiX&t=8MBE-CheVG&t=rqvM6GS14_&t=cqG-yQnJkm&t=Ce-EdaHA-3&t=VAB5BXKOPk&t=yzHYrrR9mN&t=GvZOIBNWnQ&t=TqkJ-zrPT2&t=fAH-uXqd9x"
      },
      "footer": {
        "url": "https://d.pixiv.org/show?zone_id=footer&format=js&s=1&up=0&a=25&ng=g&l=ja&pla_spa=1&K=e4753e7826&ab_test_digits_first=6&ab_test_digits_second=1&Yuid=OTBTKQE93&suid=Pfsa0ci03vcfp93je&num=5b21439f301&t=RTJMXD26Ak&t=tgP8r-gOe_&t=Mezz_Dzov-&t=m3EJRa33xU&t=7eQw69bujS&t=hfCvniImMk&t=Lt-oEicbBr&t=THI8rtfzKo&t=BU9SQkS-zU&t=kGYw4gQ11Z&t=ViR_7tnyEI&t=0xsDLqCEW6&t=zIv0cf5VVk&t=jH0uD88V6F&t=BEa426Zwwo&t=kqu7T68WD3&t=KN7uxuR89w&t=HnJ0MouDn0&t=TMZ8IHA9H4&t=ilrMB93OMp&t=cpt_Nk5mjc&t=0GyqV8JLK3&t=nJibHcWHjR&t=NpsIVvS-GF&t=x_jB0UM4fe&t=-IrOV3901X&t=vnydhfA2BB&t=Qa8ggRsDmW&t=sLQ8trav9X&t=5KBe_T7gSU&t=6zWyH7Xt2n&t=cnYzQ3Hl-z&t=81BOcT1ZAV&t=EUwzYuPRbU&t=tTvZK72fmv&t=q9aqf8f-fZ&t=rXMtvdhPYr&t=cLKuAZBgE6&t=2vr9uR1Ge4&t=1GBicHu4Rs&t=sIvsEMlQNn&t=MSGqmxsUO0&t=yPNaP3JSNF&t=5uwCFQmf8R&t=bsw9MCIN-u&t=HLTvFcV98c&t=5oVdwz9LyP&t=yRW6jUeLh0&t=f4V1aCLsyM&t=28gdfFXlY7&t=gpglyfLkWs&t=hzLsBUtKYm&t=pYlUxeIoeg&t=U0_XNdzJsc&t=yUF1dDFN-u&t=AzN06wIUMm&t=Kzwb_D669F&t=q303ip6Ui5&t=TCnz1buGzH&t=tIqkVZurKP&t=azESOjmQSV&t=18TSf2zYVV&t=NPR9x1NX6Z&t=J-CsfOKhm5&t=y8GNntYHsi&t=EGefOqA6KB&t=at5kYG0Mvu&t=J99Gky7rC1&t=G-1lNBdD_I&t=eQO7Nnq-Qm&t=Itu6dbmwxu&t=mFuvKdN_Mu&t=LJo91uBPz4&t=NuYMgZ4ob5&t=MM6RXH_rlN&t=5RvyKm3yea&t=0Sds1vVNKR&t=w8ffkPoJ_S&t=xZ6jtQjaj9&t=iFcW6hPGPU&t=65aiw_5Y72&t=-NTcDWQH3V&t=NBK37t_oSE&t=_pwIgrV8TB&t=qWVdd16zmj&t=yv-MdmoUJ0&t=5oPIfUbtd6&t=pbqZN4OQf8&t=mWkK54Tv3w&t=ewYrhRYcaq&t=1F9SMtTyiX&t=8MBE-CheVG&t=rqvM6GS14_&t=cqG-yQnJkm&t=Ce-EdaHA-3&t=VAB5BXKOPk&t=yzHYrrR9mN&t=GvZOIBNWnQ&t=TqkJ-zrPT2&t=fAH-uXqd9x"
      },
      "logo": {
        "url": "https://d.pixiv.org/show?zone_id=logo_side&format=js&s=1&up=0&a=25&ng=g&l=ja&pla_spa=1&K=e4753e7826&ab_test_digits_first=6&ab_test_digits_second=1&Yuid=OTBTKQE93&suid=Pfsa0ci044d2u6q8s&num=5b21439f379&t=RTJMXD26Ak&t=tgP8r-gOe_&t=Mezz_Dzov-&t=m3EJRa33xU&t=7eQw69bujS&t=hfCvniImMk&t=Lt-oEicbBr&t=THI8rtfzKo&t=BU9SQkS-zU&t=kGYw4gQ11Z&t=ViR_7tnyEI&t=0xsDLqCEW6&t=zIv0cf5VVk&t=jH0uD88V6F&t=BEa426Zwwo&t=kqu7T68WD3&t=KN7uxuR89w&t=HnJ0MouDn0&t=TMZ8IHA9H4&t=ilrMB93OMp&t=cpt_Nk5mjc&t=0GyqV8JLK3&t=nJibHcWHjR&t=NpsIVvS-GF&t=x_jB0UM4fe&t=-IrOV3901X&t=vnydhfA2BB&t=Qa8ggRsDmW&t=sLQ8trav9X&t=5KBe_T7gSU&t=6zWyH7Xt2n&t=cnYzQ3Hl-z&t=81BOcT1ZAV&t=EUwzYuPRbU&t=tTvZK72fmv&t=q9aqf8f-fZ&t=rXMtvdhPYr&t=cLKuAZBgE6&t=2vr9uR1Ge4&t=1GBicHu4Rs&t=sIvsEMlQNn&t=MSGqmxsUO0&t=yPNaP3JSNF&t=5uwCFQmf8R&t=bsw9MCIN-u&t=HLTvFcV98c&t=5oVdwz9LyP&t=yRW6jUeLh0&t=f4V1aCLsyM&t=28gdfFXlY7&t=gpglyfLkWs&t=hzLsBUtKYm&t=pYlUxeIoeg&t=U0_XNdzJsc&t=yUF1dDFN-u&t=AzN06wIUMm&t=Kzwb_D669F&t=q303ip6Ui5&t=TCnz1buGzH&t=tIqkVZurKP&t=azESOjmQSV&t=18TSf2zYVV&t=NPR9x1NX6Z&t=J-CsfOKhm5&t=y8GNntYHsi&t=EGefOqA6KB&t=at5kYG0Mvu&t=J99Gky7rC1&t=G-1lNBdD_I&t=eQO7Nnq-Qm&t=Itu6dbmwxu&t=mFuvKdN_Mu&t=LJo91uBPz4&t=NuYMgZ4ob5&t=MM6RXH_rlN&t=5RvyKm3yea&t=0Sds1vVNKR&t=w8ffkPoJ_S&t=xZ6jtQjaj9&t=iFcW6hPGPU&t=65aiw_5Y72&t=-NTcDWQH3V&t=NBK37t_oSE&t=_pwIgrV8TB&t=qWVdd16zmj&t=yv-MdmoUJ0&t=5oPIfUbtd6&t=pbqZN4OQf8&t=mWkK54Tv3w&t=ewYrhRYcaq&t=1F9SMtTyiX&t=8MBE-CheVG&t=rqvM6GS14_&t=cqG-yQnJkm&t=Ce-EdaHA-3&t=VAB5BXKOPk&t=yzHYrrR9mN&t=GvZOIBNWnQ&t=TqkJ-zrPT2&t=fAH-uXqd9x"
      }
    }
  }
}
```
```
/* /ajax/illust/67849122 */
{
  "body": {
    /* ignore */
    "seriesNavData": {
      "seriesId": "12305",
      "title": "クソみたいな艦これ4コマシリーズ",
      "order": 116
    },
    "prev": {                       // if no prev, it's null
      "illustId": "66205100",
      "title": "クソみたいな艦これ4コマ",
      "order": 115
    },
    "next": {                       // if no next, it's null
      "illustId": "69218154",
      "title": "クソみたいな艦これ4コマ「潜水演習」",
      "order": 117
    },
    "illustSeries": {               // if not series, no this key
      "title": "クソみたいな艦これ4コマシリーズ",
      "url": "/user/8537327/series/12305"
    }
  }
}
```

## getIllustUgoiraMeta
* url: `/ajax/illust/{{illust_id}}/ugoira_meta`
* method: `GET`

### response
```
/* /ajax/illust/69178311/ugoira_meta */
{
  "error": false,
  "message": "",
  "body": {
    "src": "https://i.pximg.net/img-zip-ugoira/img/2018/06/11/04/11/32/69178311_ugoira600x600.zip",
    "originalSrc": "https://i.pximg.net/img-zip-ugoira/img/2018/06/11/04/11/32/69178311_ugoira1920x1080.zip",
    "mime_type":"image/jpeg",
    "frames": [{"file":"000000.jpg","delay":167},{"file":"000001.jpg","delay":167},{"file":"000002.jpg","delay":167},{"file":"000003.jpg","delay":167},{"file":"000004.jpg","delay":167},{"file":"000005.jpg","delay":167},{"file":"000006.jpg","delay":167},{"file":"000007.jpg","delay":167},{"file":"000008.jpg","delay":167},{"file":"000009.jpg","delay":167},{"file":"000010.jpg","delay":167},{"file":"000011.jpg","delay":167},{"file":"000012.jpg","delay":167},{"file":"000013.jpg","delay":167},{"file":"000014.jpg","delay":167},{"file":"000015.jpg","delay":167},{"file":"000016.jpg","delay":167},{"file":"000017.jpg","delay":167},{"file":"000018.jpg","delay":167},{"file":"000019.jpg","delay":167},{"file":"000020.jpg","delay":167},{"file":"000021.jpg","delay":167},{"file":"000022.jpg","delay":167},{"file":"000023.jpg","delay":167},{"file":"000024.jpg","delay":167},{"file":"000025.jpg","delay":167},{"file":"000026.jpg","delay":167},{"file":"000027.jpg","delay":167},{"file":"000028.jpg","delay":167},{"file":"000029.jpg","delay":167},{"file":"000030.jpg","delay":167},{"file":"000031.jpg","delay":167},{"file":"000032.jpg","delay":167},{"file":"000033.jpg","delay":167},{"file":"000034.jpg","delay":167},{"file":"000035.jpg","delay":167},{"file":"000036.jpg","delay":167},{"file":"000037.jpg","delay":167},{"file":"000038.jpg","delay":167},{"file":"000039.jpg","delay":167},{"file":"000040.jpg","delay":167},{"file":"000041.jpg","delay":167},{"file":"000042.jpg","delay":167},{"file":"000043.jpg","delay":167},{"file":"000044.jpg","delay":167},{"file":"000045.jpg","delay":167},{"file":"000046.jpg","delay":167},{"file":"000047.jpg","delay":167},{"file":"000048.jpg","delay":167},{"file":"000049.jpg","delay":167},{"file":"000050.jpg","delay":167},{"file":"000051.jpg","delay":167},{"file":"000052.jpg","delay":167},{"file":"000053.jpg","delay":167},{"file":"000054.jpg","delay":167},{"file":"000055.jpg","delay":167},{"file":"000056.jpg","delay":167},{"file":"000057.jpg","delay":167},{"file":"000058.jpg","delay":167},{"file":"000059.jpg","delay":167},{"file":"000060.jpg","delay":167},{"file":"000061.jpg","delay":167},{"file":"000062.jpg","delay":167},{"file":"000063.jpg","delay":167},{"file":"000064.jpg","delay":167},{"file":"000065.jpg","delay":167},{"file":"000066.jpg","delay":167},{"file":"000067.jpg","delay":167},{"file":"000068.jpg","delay":167},{"file":"000069.jpg","delay":167},{"file":"000070.jpg","delay":167},{"file":"000071.jpg","delay":167},{"file":"000072.jpg","delay":167},{"file":"000073.jpg","delay":167},{"file":"000074.jpg","delay":167},{"file":"000075.jpg","delay":167},{"file":"000076.jpg","delay":167},{"file":"000077.jpg","delay":167},{"file":"000078.jpg","delay":167},{"file":"000079.jpg","delay":167}]}}
```

## postIllustLike

ref: [Pixiv Auto Like](https://github.com/FlandreDaisuki/My-Browser-Extensions/blob/master/userscripts/pixiv-auto-like.user.js)

* url: `/ajax/illusts/like`
* method: `POST`
* headers: 
  * Content-Type: application/json
  * x-csrf-token: globalInitData.token
* credentials: same-origin             // with cookie
* body: `JSON.stringify({illust_id})`

### response
```
{
  "error": false,
  "message": "",
  "body": {
    "is_liked": false  // or true if liked
  }
}
```

## postAddBookmark

* url: `/ajax/illusts/bookmarks/add`
* method: `POST`
* headers: 
  * Content-Type: application/json
  * x-csrf-token: globalInitData.token
* credentials: same-origin             // with cookie
* body: `JSON.stringify({comment, illust_id, restrict: 0, tags: []})`

### response
```
{
  "error": false,
  "message": "",
  "body": {
    "last_bookmark_id": "4666741222",
    "stacc_status_id": "3628232958"
  }
}
```

## postRPCDeleteBookmark / postRPCAddBookmark

ref: [Pixiv 一鍵收藏 EX](https://github.com/maple3142/browser-extensions/blob/master/scripts/pixiv-one-click-bookmark-ex.user.js)

* url: `/rpc/index.php`
* method: `POST`
* headers: 
  * Content-Type: application/x-www-form-urlencoded
* credentials: same-origin             // with cookie
* body:
  * delete: `bookmark_id={{bookmark_id}}&mode=delete_illust_bookmark`
  * add: `mode=save_illust_bookmark&illust_id={{illust_id}}&restrict=0&comment=&tags=&tt={{globalInitData.token}}`

### response
```
{
  "error": false,
  "message": "",
  "body": []
}
```