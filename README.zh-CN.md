# 房源网站生成器

自托管房源管理，录完房源一键生成可以分享的房源页。

<p>
  <a href="https://zhirai.cloud/#work/property-listing-website-builder"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> 项目主页：https://zhirai.cloud/#work/property-listing-website-builder · [更新记录](https://github.com/zhirai-tech/property-listing-website-builder/releases) · [English](README.md)

后台录房源：照片、视频、价格、面积、周边，录完直接生成一个能发出去的房源页。

支持静态 HTML 导出、地图、多语言和提醒流程。数据库用 Node 自带的 node:sqlite，不用另外装数据库服务。

![房源网站生成器](docs/evidence/25-admin-desktop.png)

## 功能特性

- 房源录入：照片与视频
- 响应式公开房源页
- 静态 HTML 导出
- 地图与多语言
- 提醒流程

## 环境要求

| 项 | 要求 |
| --- | --- |
| 支持平台 | Web / Node.js 24+ |
| 技术栈 | Node.js / SQLite / TypeScript |
| Node.js | >= 24（原生类型擦除跑 TS，不需要构建步骤） |
| pnpm | >= 9 |
| 数据库 | Node 内置 node:sqlite，不需要数据库服务 |

## 安装

1. **装依赖并初始化**

   ```bash
   pnpm install
   cp .env.example .env
   pnpm seed          # 可选：3 条演示房源
   pnpm start
   ```

2. **打开后台** — http://127.0.0.1:3210/admin/ ，健康检查在 /healthz。

3. **改掉默认密码** — 演示密码来自 .env 里的 ADMIN_PASSWORD（示例值是 admin12345），上线前必须改。

## 使用

- 运行环境：Web / Node.js 24+
- 演示密码来自 .env 里的 ADMIN_PASSWORD（示例值是 admin12345），上线前必须改。

## 常见问题

**Q：邮件真能发出去吗？**

SMTP 还没对真实邮件服务器验证过，默认的 console 适配器只是把邮件内容写到服务端日志里。

**Q：示例房源照片能直接用吗？**

不能，那是 CC0 占位图，发布前换成自己的实拍。

**Q：有哪些已知限制？**

周边地点数据没用真实数据验证过（公共 Overpass 接口在测试环境返回 406）；自定义域名验证只用可注入的 DNS 适配器测过，没对真实公网 DNS 跑；备份是本地且未加密；12 种可选界面语言里只有 4 种有词条。

## 更新记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| — | 2026-12-22 | 房源页支持静态 HTML 导出 |
| — | 2026-12-10 | 视频上传与压缩 |

完整记录见 [Releases](https://github.com/zhirai-tech/property-listing-website-builder/releases)。

## 已知问题

- SMTP 未对真实邮件服务器验证
- 示例照片是 CC0 占位图，发布前要换
- 12 种界面语言里只有 4 种有词条

## 许可

MIT — see [LICENSE](LICENSE).

## 作者与联系

智睿工作室（ZHIRAI Studio）· <https://zhirai.cloud> · [全部作品](https://zhirai.cloud/#works)

## 更多文档

- [STANDARD.md](STANDARD.md)
- [docs/HOW_TO_VERIFY.md](docs/HOW_TO_VERIFY.md)
