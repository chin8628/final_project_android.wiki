## ความสามารถต่าง ๆ

1. แสดงโพสต์ต่าง ๆ ของเหล่าสมาชิก BNK48 โดยดึงข้อมูลจากเพจเฟสบุ้คสาธารณะของสมาชิกทั้งหมด 28 คนมาแสดงผลบน Feed ที่เดียว เรียงตามเวลาจากใหม่ไปเก่า
2. Bookmark โพสต์ที่ชื่นชอบได้ และสามารถกลับมาดูโพสต์ที่ตนเอง bookmark ไว้ได้
3. กรองการแสดงผลข้อมูลโพสต์ของสมาชิก BNK48 ได้ว่าต้องการเลือกดูใครโดยเฉพาะ

## การออกแบบหน้าจอ

1. หน้าหลัก หรือ New Feed

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535828.png" width="300px">

2. หน้า Filter สำหรับเลือกดูโพสต์เฉพาะสมาชิกที่ต้องการ

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535833.png" width="300px">

3. หน้า Bookmark เพื่อดูโพสต์ที่ Bookmark ไว้

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535846.png" width="300px">

   <img src="https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/Screenshot_1511535863.png" width="300px">

## APIs ที่ใช้งาน

แอพได้ใช้งาน Graph API ของเฟสบุ้ค แต่เพื่อความสะดวกต่าง ๆ จึงได้พัฒนาเซิร์ฟเวอร์แยกขึ้นมาอีกตัวสำหรับทำหน้าที่เป็น **ผู้ส่งต่อ** ข้อมูลจาก Graph API โดยเซิร์ฟเวอร์ถูกติดตั้งไว้บนเซิร์ฟเวอร์ส่วนตัวซึ่งอยู่บน Digital ocean โดยใช้ Flask พัฒนาขึ้น

**URL:** http://www.cloudian.in.th/bnk48

#### ร้องขอข้อมูลโพสต์เฉพาะสมาชิก

**Parameter:** GET /<member_name>

**Response:**

```
{
    "feed":{
        "paging":{
            "cursors":{
                "after":"Q2c4U1pXNTBYM0YxWlhKNVgzTjBiM0o1WDJsa0R5TXhNalEwTkRVeE1qQTFOalF5T1RNNE9qUXlOVFkyTXpZAME5qYzJNek16TVRjNU1ROE1ZAWEJwWDNOMGIzSjVYMmxrRHlFeE1qUTBORFV4TWpBMU5qUXlPVE00WHpFMU1UazNOVEF5T0RFME5EWXpOakVQQkhScGJXVUdXZAzYyOGdFPQZDZD",
                "before":"Q2c4U1pXNTBYM0YxWlhKNVgzTjBiM0o1WDJsa0R5TXhNalEwTkRVeE1qQTFOalF5T1RNNE9qY3hNekUxTXprNU9UWTFOamszTlRVeE9ROE1ZAWEJwWDNOMGIzSjVYMmxrRHlFeE1qUTBORFV4TWpBMU5qUXlPVE00WHpFMU16SXdOVGt4T0RZANE9ESXhNemNQQkhScGJXVUdXaDY4OUFFPQZDZD"
            },
            "next":"https://graph.facebook.com/v2.11/1244451205642938/feed?access_token=728206594051154%7Cb0fffe53e4455b6741d086419b435ecc&fields=created_time%2Cmessage%2Cpermalink_url%2Cattachments%7Btype%2Ctarget%2Cmedia%2Csubattachments%7D&limit=25&after=Q2c4U1pXNTBYM0YxWlhKNVgzTjBiM0o1WDJsa0R5TXhNalEwTkRVeE1qQTFOalF5T1RNNE9qUXlOVFkyTXpZAME5qYzJNek16TVRjNU1ROE1ZAWEJwWDNOMGIzSjVYMmxrRHlFeE1qUTBORFV4TWpBMU5qUXlPVE00WHpFMU1UazNOVEF5T0RFME5EWXpOakVQQkhScGJXVUdXZAzYyOGdFPQZDZD"
        },
        "data":[
            {
                "created_time":"2017-11-29T13:58:12+0000",
                "message":"\u0e02\u0e38\u0e14\u0e46\u0e23\u0e39\u0e1b555 MV \u0e2d\u0e22\u0e32\u0e01\u0e08\u0e30\u0e44\u0e14\u0e49\u0e1e\u0e1a\u0e40\u0e18\u0e2d \u0e44\u0e14\u0e49\u0e1b\u0e25\u0e48\u0e2d\u0e22\u0e2d\u0e2d\u0e01\u0e21\u0e32\u0e41\u0e25\u0e49\u0e27\u0e04\u0e48\u0e30~ \u0e20\u0e39\u0e15\u0e08\u0e34\u0e4b\u0e27555\n===================\nOld pic hahaha MV Aittakatta is out! we are little fairy~\n===================\n\u6614\u306e\u5199\u771f(\u7b11) \u4f1a\u3044\u305f\u304b\u3063\u305f\u306eMV\u304c\u30a2\u30c3\u30d7\u3055\u308c\u307e\u3057\u305f\uff01\n\u79c1\u305f\u3061\u306f\u5c0f\u3055\u306a\u3088\u3046\u305b\u3044\u306b\u306a\u3063\u305f\u3088\uff5e\n===================\n\u0e1b\u0e25.\u0e1d\u0e32\u0e01\u0e15\u0e34\u0e14\u0e15\u0e32\u0e21 Shoot I love You \u0e01\u0e31\u0e19\u0e19\u0e30\u0e04\u0e30~ \u0e27\u0e31\u0e19\u0e40\u0e2a\u0e32\u0e23\u0e4c\u0e19\u0e35\u0e49\u0e41\u0e25\u0e49\u0e27!\n#BNK48 #shootiloveyou #MusicBNK48 #CherprangBNK48",
                "permalink_url":"https://www.facebook.com/bnk48official.cherprang/posts/1532059186882137:0",
                "attachments":{
                    "data":[
                        {
                            "media":{
                                "image":{
                                    "src":"https://scontent.xx.fbcdn.net/v/t1.0-9/p720x720/24176889_1532059186882137_5851791949867863666_n.jpg?oh=36884a07eeddd6a79714106fbd3967fb&oe=5AA10B8E",
                                    "width":720,
                                    "height":720
                                }
                            },
                            "type":"photo",
                            "target":{
                                "url":"https://www.facebook.com/bnk48official.cherprang/photos/a.1245316512223074.1073741827.1244451205642938/1532059186882137/?type=3",
                                "id":"1532059186882137"
                            }
                        }
                    ]
                },
                "id":"1244451205642938_1532059186882137"
            },
            ... more data block ...
        ]
    },
    "photos":{
        "paging":{
            "cursors":{
                "after":"MTUwMjI1OTk3NjUyODcyNQZDZD",
                "before":"MTUwMjI1OTk3NjUyODcyNQZDZD"
            },
            "next":"https://graph.facebook.com/v2.11/1244451205642938/photos?access_token=728206594051154%7Cb0fffe53e4455b6741d086419b435ecc&fields=picture&limit=1&after=MTUwMjI1OTk3NjUyODcyNQZDZD"
        },
        "data":[
            {
                "picture":"https://scontent.xx.fbcdn.net/v/t1.0-0/s130x130/23130690_1502259976528725_3797931974782492798_n.jpg?oh=c1fb4c1d1f386fa2d7451549145e0343&oe=5AD38F61",
                "id":"1502259976528725"
            }
        ]
    },
    "about":"\u0e40\u0e0c\u0e2d\u0e1b\u0e23\u0e32\u0e07 BNK48 : \u30c1\u30e3\u30fc\u30d7\u30e9\u30f3\u3002",
    "name":"Cherprang BNK48",
    "id":"1244451205642938"
}
```

**Example:** http://cloudian.in.th/bnk48/cherprang

#### ร้องขอข้อมูลโพสต์ชุดถัดไป (เรียกได้ทีละ 25 โพสต์)

**Parameter:** Get /next/<base64_next_paging_url>

**Response:**

```
{
    "feed":{
        "paging":{
            "next":"https://graph.facebook.com/v2.11/1639661256329148/feed?access_token=728206594051154%7Cb0fffe53e4455b6741d086419b435ecc&fields=created_time%2Cmessage%2Cpermalink_url%2Cattachments%7Btype%2Ctarget%2Cmedia%2Csubattachments%7D&limit=25&after=Q2c4U1pXNTBYM0YxWlhKNVgzTjBiM0o1WDJsa0R5UXhOak01TmpZAeE1qVTJNekk1TVRRNE9qRTJPRFk0TVRneE1EWTRNekEzTVRZANE5USVBER0ZA3YVY5emRHOXllVjlwWkE4aE1UWXpPVFkyTVRJMU5qTXlPVEUwT0Y4eE5qa3pNRFUyTXprd09UZAzVOak0wRHdSMGFXMWxCbGxVYXBFQgZDZD",
            "cursors":{
                "after":"Q2c4U1pXNTBYM0YxWlhKNVgzTjBiM0o1WDJsa0R5UXhOak01TmpZAeE1qVTJNekk1TVRRNE9qRTJPRFk0TVRneE1EWTRNekEzTVRZANE5USVBER0ZA3YVY5emRHOXllVjlwWkE4aE1UWXpPVFkyTVRJMU5qTXlPVEUwT0Y4eE5qa3pNRFUyTXprd09UZAzVOak0wRHdSMGFXMWxCbGxVYXBFQgZDZD",
                "before":"Q2c4U1pXNTBYM0YxWlhKNVgzTjBiM0o1WDJsa0R5UXhOak01TmpZAeE1qVTJNekk1TVRRNE9qUXdOemswTWpJME5USTVNVGswTWpFNE9UZA1BER0ZA3YVY5emRHOXllVjlwWkE4aE1UWXpPVFkyTVRJMU5qTXlPVEUwT0Y4eE56RTVORGc0T1RFMU1ERXpNRFE0RHdSMGFXMWxCbG0zWFdzQgZDZD"
            },
            "previous":"https://graph.facebook.com/v2.11/1639661256329148/feed?access_token=728206594051154%7Cb0fffe53e4455b6741d086419b435ecc&fields=created_time%2Cmessage%2Cpermalink_url%2Cattachments%7Btype%2Ctarget%2Cmedia%2Csubattachments%7D&limit=25&before=Q2c4U1pXNTBYM0YxWlhKNVgzTjBiM0o1WDJsa0R5UXhOak01TmpZAeE1qVTJNekk1TVRRNE9qUXdOemswTWpJME5USTVNVGswTWpFNE9UZA1BER0ZA3YVY5emRHOXllVjlwWkE4aE1UWXpPVFkyTVRJMU5qTXlPVEUwT0Y4eE56RTVORGc0T1RFMU1ERXpNRFE0RHdSMGFXMWxCbG0zWFdzQgZDZD"
        },
        "data":[
            {
                "created_time":"2017-09-12T04:07:07+0000",
                "message":"\u0e43\u0e19\u0e2d\u0e19\u0e32\u0e04\u0e15\u0e19\u0e35\u0e49 \u0e40\u0e23\u0e32\u0e08\u0e30\u0e44\u0e14\u0e49\u0e04\u0e38\u0e13\u0e2b\u0e21\u0e2d\u0e17\u0e35\u0e48\u0e19\u0e48\u0e32\u0e23\u0e31\u0e01\u0e40\u0e1e\u0e34\u0e48\u0e21\u0e21\u0e32\u0e2d\u0e35\u0e01\u0e04\u0e19\u0e40\u0e40\u0e25\u0e49\u0e27\ud83e\udd17 \u0e1e\u0e27\u0e01\u0e40\u0e23\u0e32\u0e23\u0e2d\u0e14\u0e39\u0e1e\u0e35\u0e48\u0e2d\u0e22\u0e39\u0e48\u0e19\u0e30 \u0e40\u0e40\u0e25\u0e30\u0e2d\u0e22\u0e48\u0e32\u0e25\u0e37\u0e21\u0e21\u0e32\u0e14\u0e39\u0e1e\u0e27\u0e01\u0e40\u0e23\u0e32\u0e14\u0e49\u0e27\u0e22\u0e19\u0e30\u0e04\u0e30 \u0e40\u0e14\u0e35\u0e4b\u0e22\u0e27\u0e08\u0e30\u0e44\u0e1b\u0e02\u0e2d\u0e04\u0e33\u0e1b\u0e23\u0e36\u0e01\u0e29\u0e32\n//\u0e02\u0e2d\u0e2a\u0e48\u0e27\u0e19\u0e25\u0e14\u0e14\u0e49\u0e27\u0e22--\n#jibbnk48 #BNK48 #kidcatbnk48",
                "permalink_url":"https://www.facebook.com/bnk48official.jib/posts/1719488915013048",
                "attachments":{
                    "data":[
                        {
                            "media":{
                                "image":{
                                    "src":"https://scontent.xx.fbcdn.net/v/t1.0-0/p180x540/21687895_1719488875013052_5671028371422774484_n.jpg?oh=1bbd5264326aa92fc33ffd4e8a351ac1&oe=5A989A04",
                                    "height":540,
                                    "width":720
                                }
                            },
                            "type":"photo",
                            "target":{
                                "url":"https://www.facebook.com/bnk48official.jib/photos/a.1672172523078021.1073741829.1639661256329148/1719488875013052/?type=3",
                                "id":"1719488875013052"
                            }
                        }
                    ]
                },
                "id":"1639661256329148_1719488915013048"
            },
            ... more data block ...
        ]
    },
    "photos":{
        "paging":{
            "cursors":{
                "after":"MTczNDUxNjA1MzUxMDMzNAZDZD",
                "before":"MTczNDUxNjA1MzUxMDMzNAZDZD"
            },
            "next":"https://graph.facebook.com/v2.11/1639661256329148/photos?access_token=728206594051154%7Cb0fffe53e4455b6741d086419b435ecc&fields=picture&limit=1&after=MTczNDUxNjA1MzUxMDMzNAZDZD"
        },
        "data":[
            {
                "picture":"https://scontent.xx.fbcdn.net/v/t1.0-0/p130x130/22885858_1734516053510334_624605339410008013_n.jpg?oh=348e7c6abb53526525d1cb1c4c32f862&oe=5A8D41C8",
                "id":"1734516053510334"
            }
        ]
    },
    "about":"\u0e08\u0e34\u0e4a\u0e1a BNK48 : \u30b8\u30c3\u30d6\u3002",
    "id":"1639661256329148",
    "name":"Jib BNK48"
}
```

**Example:** http://cloudian.in.th/bnk48/next/aHR0cHM6JTJGJTJGZ3JhcGguZmFjZWJvb2suY29tJTJGdjIuMTElMkYxNjM5NjYxMjU2MzI5MTQ4JTJGZmVlZCUzRmFjY2Vzc190b2tlbj03MjgyMDY1OTQwNTExNTQlMjU3Q2IwZmZmZTUzZTQ0NTViNjc0MWQwODY0MTliNDM1ZWNjJmZpZWxkcz1jcmVhdGVkX3RpbWUlMjUyQ21lc3NhZ2UlMjUyQ3Blcm1hbGlua191cmwlMjUyQ2F0dGFjaG1lbnRzJTI1N0J0eXBlJTI1MkN0YXJnZXQlMjUyQ21lZGlhJTI1MkNzdWJhdHRhY2htZW50cyUyNTdEJmxpbWl0PTI1JmFmdGVyPVEyYzRVMXBYTlRCWU0wWXhXbGhLTlZnelRqQmlNMG8xV0RKc2EwUjVVWGhPYWswMVRtcFpBZUUxcVZUSk5la2sxVFZSUk5FOXFTVFZOZW10NVQwUlZORTlVVlRGTmVtTTBUVVJKZVUxNmExQkVSMFpBM1lWWTVlbVJIT1hsbFZqbHdXa0U0YUUxVVdYcFBWRmt5VFZSSk1VNXFUWGxQVkVVd1QwWTRlRTU2U1hwTlZGVjRUMFJqTTA5VVpBM2ROUkdjeFJIZFNNR0ZYTVd4Q2JHNUlaQVZkSlFnWkRaRA==

## Unit Testing

![](https://raw.githubusercontent.com/chin8628/final_project_android/master/screenshot/testing.png)

## Download App

**APK Link:** https://drive.google.com/open?id=11zEly-3GSRt4Gg2tnYTw5KTOJ7T6k581

**Play store link:** https://play.google.com/store/apps/details?id=kmitl.fina.boonyarith58070077.bnk48feed

แอพพลิเคชันใน Play store เป็นไฟล์ที่ยังไม่อัพเดต เนื่องจากมีปัญหาเรื่องลิขสิทธิ์ที่ทาง Play store เข้าใจผิดว่าภาพของ BNK48 เป็นภาพที่ผิดกฏ ได้ส่งเมล์ติดต่อทาง Google เรียบร้อยแล้ว กำลังรอคำตอบครับ

## Video
[https://youtu.be/Mn7TaiKSXoQ](https://youtu.be/Mn7TaiKSXoQ)