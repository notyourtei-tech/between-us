# Between Us · 我们的倒数日

[English](README.md)  ·  [日本語](README.ja.md)  ·  **简体中文**

一个人存日元，另一个人存美元，两个人想知道离下次见面的路费目标还差多少。Between Us 把见面倒计时、共同回忆和每笔存款放在一起，保留各自的原币金额，再计算共同进度。

**[在线体验](https://between-us-vercel.vercel.app)**　·　React 19 · TypeScript · Vite · Supabase

## 试记两笔存款

1. 在本地演示模式里设定见面日期和目标金额。
2. 分别记入一笔日元和一笔美元，对照两人的小计和总进度。
3. 刷新汇率。折算结果可能变化，每笔存款的原始金额保持不变。

## 两个人怎样共用一本账

- [汇率模块](src/lib/exchange-rates.ts)以人民币为基准，支持人民币、日元、美元和白俄罗斯卢布。界面先用缓存或内置汇率显示估算值，再从 ExchangeRate-API 获取更新。
- [数据访问层](src/lib/data-gateway.ts)为浏览器演示和 Supabase 共享空间提供统一接口。演示数据保存在本机，无法使用邀请码。
- [PostgreSQL 表结构与策略](supabase/schema.sql)定义成员关系、邀请码和行级权限。两人可以追加存款和回忆，任一方修改后，[实时订阅](src/App.tsx)会刷新共享视图。

## 本地预览

使用 Node.js 22.12 或更高版本及 npm。保持 Supabase 环境变量为空即可体验示例数据。

```sh
git clone https://github.com/notyourtei-tech/between-us.git
cd between-us
npm ci
npm run dev
```

打开 Vite 输出的本地地址。使用 `npm run lint` 和 `npm run build` 检查前端。

## 启用双人共享

在新建的 Supabase 项目里执行 [schema.sql](supabase/schema.sql)，启用邮箱认证并登记回调地址。将 [.env.example](.env.example) 复制为 `.env.local`，为 `VITE_SUPABASE_URL` 和 `VITE_SUPABASE_ANON_KEY` 填写项目地址和浏览器可用的公开密钥。重启 Vite，用第二个账号输入邀请码加入。

[部署说明](DEPLOYMENT.md) · [可选的 Render 服务](render.yaml)
