---
title: "{{ replace .Name "-" " " | title }}"
date: {{ .Date }}
description: "" # 首页预览的一句话简介
image: "" # 方案A：填入图片URL | 方案B：留空或删掉此行

categories:
    - Diary # [方案B] 周记、碎碎念、日常记录
    # - media # [方案A] 书影音、长篇评论、带大图的文章
    # - Tool # 技术分享、折腾博客的心得
    # - Capriccio # 随想

tags:
    - 
hidden: false
comments: false # 默认关闭评论 (防广告)
toc: true     # 默认关闭目录 (长文手动改true)
class: "show-toc-number" # 添加这个类名，可以激活目录序号
---