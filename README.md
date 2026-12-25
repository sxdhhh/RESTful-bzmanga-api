# RESTful-bzmanga-api（包子漫画源）

把 [cn.bzmanga.com](https://cn.bzmanga.com)（包子漫画）包装成 **bandcomic 标准 RESTful 漫画源**，
供 MangaHost App / 腕上漫画快应用直接使用。

## 协议（与快看 / MangaDex / 生日快乐等源完全一致）

| 方法 | 路径 | 用途 | 返回 |
|---|---|---|---|
| GET | `/config` | 源清单，客户端据此发现源 | `{"BZManga":{...}}` |
| GET | `/health` | 健康检查 | `{"status":"ok","source":"BZManga"}` |
| GET | `/search/<text>/<page>` | 搜索（page 从 1 开始） | `{"page","has_more","results":[{"comic_id","title","cover_url","pages"}]}` |
| GET | `/comic/<id>` | 详情 | `{"item_id","name","cover","tags","total_chapters","author","description","status","update_time","chapters"}` |
| GET | `/photo/<id>/chapter/<n>` | 章节图片列表（n 从 1 开始） | `{"title","images":[{"url"}],"page_count"}` |
| GET | `/photo/<id>/chapter/<n>/<page>` | 单页图片二进制 | `image/webp｜image/jpeg｜image/png` |
| GET | `/image/cover/<id>/<filename>` | 封面图片二进制（支持 `width`/`quality`/`ifPNG`） | 图片二进制 |

错误统一返回 `{"code": <HTTP 状态>, "message": "..."}`，且 HTTP 状态码与 `code` 一致，
客户端可据此区分「上游 502 / 无此章节 404 / 参数错误 400」。

## 上游对接（2026-12 实测）

| 用途 | 上游 |
|---|---|
| 搜索 | `https://cn.bzmanga.com/squery/search_comic?q=<kw>` |
| 章节清单 | `https://cn.bzmanga.com/squery/comic_chapters?comic_id=<id>` |
| 详情 | `https://cn.bzmanga.com/comic/<id>`（SSR 页，取 `og:novel:*` meta） |
| 章节页 | `https://cn.bzmanga.com/comic/chapter/<id>/<section>_<index>.html`（图在 `amp-img[data-src]`） |
| 图片 CDN | `https://s2.bzcdn.net/scomic/...` |
| 封面 CDN | `https://static-tw.baozimh.com/cover/<id>.jpg` |

### 两个必须知道的坑（本仓库已处理）

1. **`section` 字段是字符串 `"_"`**，不是空串。官方章节 URL 对应 `0_<index>`：
   `/0_1.html` 才有图，`/__1.html` 是空页。本仓库把 `"" / "_" / "-" / "0"` 统一归一化为 `0`。
2. **图片扩展名是 `.jpg`，实际字节是 WebP**（RIFF/WEBP）。不按魔数判断 MIME，
   App 侧 Coil、手表端解码都会因 Content-Type 不符而失败。本仓库用 `sniff_image_type()` 按魔数返回。
3. **不要给 Flask 路由加尾斜杠别名**：`/comic/<id>` 与 `/comic/<id>/` 同时注册会产生 308 跳转，
   部分客户端不跟随重定向 → 详情/章节直接失败。本仓库只注册规范路径。

## 运行

```bash
pip install -r requirements.txt
PUBLIC_URL=http://127.0.0.1:9108 python3 index.py
# 或直接
PORT=9108 python3 -m flask --app cloud-functions/backend.py run
```

MangaHost App 内置 Python 会这样拉起（与其它源一致）：

```
sys.path.insert(0, REPO_DIR)
sys.path.insert(0, REPO_DIR/cloud-functions)
os.chdir(REPO_DIR)
from backend import app
app.run(host="127.0.0.1", port=PORT, threaded=True, use_reloader=False)
```

## 环境变量

| 变量 | 默认 | 说明 |
|---|---|---|
| `PUBLIC_URL` | 由请求 Host 推导 | 对外基址；反代后必须显式设置，否则图片/详情 URL 会指错 |
| `PATH_PREFIX` | 空 | 部署在子路径时使用 |
| `BZM_HOST` | `https://cn.bzmanga.com` | 上游站点（可换镜像域名） |
| `BZ_CACHE_TTL` | `3600` | 搜索结果 / 详情 / 章节页缓存秒数 |
| `BZ_PAGE_SIZE` | `20` | 搜索分页大小 |
| `PORT` | `8080` | 监听端口 |

## 目录

```
.
├── index.py                     # 单入口（App 内置 Python 用这个）
├── requirements.txt
└── cloud-functions/
    ├── backend.py               # 全部路由与解析
    └── index.py                 # WSGI 另一个入口（EdgeOne 类平台）
```
