# 餐厅与咖啡馆

## /yuding

```text
{input:客人姓名}，您好！
您的预订已确认：
日期：{input:日期}
时间：{input:时间}
人数：{input:人数}
期待您的光临！
```

## /tixing

```text
{input:客人姓名}，您好！
温馨提醒：您预订了明天{date+1:M月d日（E）}{input:时间}的座位。
如行程有变，请提前告知，以便我们安排给其他客人。
```

## /yingye

```text
营业时间：
周一至周五：{input:工作日营业时间}
周六、周日：{input:周末营业时间}
休息日：{input:休息日}
```

## /keman

```text
{input:客人姓名}，您好！
很抱歉，该时段已经订满。
我们可以为您安排{input:其他时间}的座位，或者为您登记候位。您看哪种方便？
```

## /guomin

```text
当然可以！如有食物过敏或忌口，请告诉我们。
服务员会为您推荐合适的菜品。
```

## /tuancan

```text
我们为团体客人（{input:人数}人起）提供套餐。
菜单和价格请见附件。请至少提前{menu:提前时间=48 小时;一周}预订。
```

## /ziqu

```text
{input:客人姓名}，您好！
感谢您的点单！大约{menu:分钟=20;30;45}分钟后可到店自取。
```

## /haoping

```text
{input:客人姓名}，感谢您的好评！很高兴您用餐愉快，期待您再次光临！
```

## /xiuxi

```text
日期：{input:日期}
本店当天因{menu:原因=休假;装修;包场活动}暂停营业。
敬请谅解。
```

---
https://pineshortcut.com/zh-hans/templates?utm_source=github&utm_medium=repo&utm_campaign=tpl-repo
