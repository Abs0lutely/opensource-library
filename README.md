# OpenSource Library

一个可搜索的开源项目档案馆，收录项目介绍、使用场景和周报内容。

**[在线浏览](https://abs0lutely.github.io/opensource-library/)** · GitHub Pages 正式站。本分支的改版请按下文在本地预览。

搜索项目名称、仓库名或功能关键词，按分类筛选，再按最近收录或名称排序。点击任意项目卡片即可查看详情和已收录的周报正文。复制详情页地址可直接分享，也可以从详情进入 GitHub 原仓库。

![本地改版预览，显示档案员插画、项目搜索和目录卡片](docs/preview.jpg)

## 本地运行

在仓库根目录用 Python 3 启动静态服务：

```sh
python -m http.server 8765 --bind 127.0.0.1
```

打开 [http://127.0.0.1:8765/](http://127.0.0.1:8765/)。仓库版会读取同目录的 `projects.json`。如果手头有随改版交付的离线单文件 HTML，直接用浏览器打开即可，数据和插画都已内嵌。

## 文件与维护

- [index.html](index.html) 包含页面、插画、搜索筛选和详情路由。
- [projects.json](projects.json) 保存项目目录和周报。新增项目时按现有记录填写 `repo`、`name`、`description`、`category`、`first_seen` 等字段。周报正文放在对应项目的 `report_text`，来源写入 `report_source`。详情地址使用 `repo`，维护旧条目时保留已有仓库标识。
