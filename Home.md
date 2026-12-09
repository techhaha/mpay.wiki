# MPAY V1 文档

<img src="https://raw.githubusercontent.com/wiki/techhaha/mpay/assets/mpay-logo.svg" alt="MPAY" width="220">

**让个人收款更加轻松便捷。**

这里是 MPAY V1 **ThinkPHP 重构版**的使用与开发文档，对应代码分支 `v1`。在线内容随该分支维护；使用发行包时，请先核对包内 README 和对应版本说明。旧版程序及 MPAY V2 请使用各自文档。

## 你现在要做什么？

**第一次使用，先打开[新手上手路线](https://github.com/techhaha/mpay/wiki/V1-01-%E5%BC%80%E5%A7%8B%E9%98%85%E8%AF%BB)。** 每一步都有操作入口和完成检查；先配置一个网站、一种收款方式，后面的接口和开发章节按需要阅读。

| 你的情况 | 从这里开始 |
| --- | --- |
| 第一次使用，不知道先做什么 | [新手上手路线](https://github.com/techhaha/mpay/wiki/V1-01-%E5%BC%80%E5%A7%8B%E9%98%85%E8%AF%BB) |
| 网站和空数据库已准备好 | [网页安装四步](https://github.com/techhaha/mpay/wiki/V1-03-%E5%AE%89%E8%A3%85%E4%B8%8E%E7%8E%AF%E5%A2%83%E8%A6%81%E6%B1%82) |
| 已安装，想接入自己的商城 | [应用与凭证](https://github.com/techhaha/mpay/wiki/V1-05-%E5%BA%94%E7%94%A8%E4%B8%8E%E6%8E%A5%E5%85%A5%E5%87%AD%E8%AF%81) → [业务网站接入](https://github.com/techhaha/mpay/wiki/V1-15-%E4%B8%9A%E5%8A%A1%E7%BD%91%E7%AB%99%E6%8E%A5%E5%85%A5) |
| 已配置通道，想先试一笔付款 | [收款配置 → 更多 → 测试](https://github.com/techhaha/mpay/wiki/V1-06-%E6%94%B6%E6%AC%BE%E9%80%9A%E9%81%93%E4%B8%8E%E6%94%AF%E4%BB%98%E6%96%B9%E5%BC%8F#快速测试当前通道) |
| 已经收款，商城没有更新 | [查看商户通知](https://github.com/techhaha/mpay/wiki/V1-10-%E5%95%86%E6%88%B7%E9%80%9A%E7%9F%A5%E4%B8%8E%E4%BA%BA%E5%B7%A5%E5%A4%84%E7%90%86) → [按现象排查](https://github.com/techhaha/mpay/wiki/V1-20-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E8%BF%90%E8%A1%8C%E6%8E%92%E6%9F%A5) |
| 配置后台任务，不知道路径怎么填 | [路径与命令填写](https://github.com/techhaha/mpay/wiki/V1-18-%E9%83%A8%E7%BD%B2%E4%B8%8E%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1#准备命令中的路径) |
| 修改系统设置、账户密码或查看统计 | [后台设置与日常检查](https://github.com/techhaha/mpay/wiki/V1-29-%E5%90%8E%E5%8F%B0%E8%AE%BE%E7%BD%AE%E4%B8%8E%E6%97%A5%E5%B8%B8%E6%A3%80%E6%9F%A5) |
| 验证码失效，或提示请求过于频繁 | [登录验证码与请求限流](https://github.com/techhaha/mpay/wiki/V1-31-%E7%99%BB%E5%BD%95%E9%AA%8C%E8%AF%81%E7%A0%81%E4%B8%8E%E8%AF%B7%E6%B1%82%E9%99%90%E6%B5%81) |
| 想开发接口或插件 | [开发入口](https://github.com/techhaha/mpay/wiki/V1-21-%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E4%B8%8E%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84) |

安装会创建默认应用和默认轮询组。新增并启用通道后，即可使用默认收款路由，不需要先配置复杂的通道分组。

![管理工作台（演示数据）](https://raw.githubusercontent.com/wiki/techhaha/mpay/assets/dashboard.jpg)

## 开始使用

- [01 · 新手上手路线](https://github.com/techhaha/mpay/wiki/V1-01-%E5%BC%80%E5%A7%8B%E9%98%85%E8%AF%BB)
- [准备资料与名词](https://github.com/techhaha/mpay/wiki/%E6%96%B0%E6%89%8B-%E5%87%86%E5%A4%87%E8%B5%84%E6%96%99%E4%B8%8E%E5%90%8D%E8%AF%8D)
- [宝塔建站准备](https://github.com/techhaha/mpay/wiki/%E6%96%B0%E6%89%8B-%E5%AE%9D%E5%A1%94%E5%BB%BA%E7%AB%99%E5%87%86%E5%A4%87)
- [02 · 项目介绍与能力清单](https://github.com/techhaha/mpay/wiki/V1-02-%E9%A1%B9%E7%9B%AE%E4%BB%8B%E7%BB%8D%E4%B8%8E%E8%83%BD%E5%8A%9B%E6%B8%85%E5%8D%95)
- [03 · 网页安装与环境要求](https://github.com/techhaha/mpay/wiki/V1-03-%E5%AE%89%E8%A3%85%E4%B8%8E%E7%8E%AF%E5%A2%83%E8%A6%81%E6%B1%82)
- [04 · 完成第一笔收款](https://github.com/techhaha/mpay/wiki/V1-04-%E5%AE%8C%E6%88%90%E7%AC%AC%E4%B8%80%E7%AC%94%E6%94%B6%E6%AC%BE)

## 日常管理

- [05 · 应用与接入凭证](https://github.com/techhaha/mpay/wiki/V1-05-%E5%BA%94%E7%94%A8%E4%B8%8E%E6%8E%A5%E5%85%A5%E5%87%AD%E8%AF%81)
- [06 · 收款通道与支付方式](https://github.com/techhaha/mpay/wiki/V1-06-%E6%94%B6%E6%AC%BE%E9%80%9A%E9%81%93%E4%B8%8E%E6%94%AF%E4%BB%98%E6%96%B9%E5%BC%8F)
- [07 · 插件管理与配置约定](https://github.com/techhaha/mpay/wiki/V1-07-%E6%8F%92%E4%BB%B6%E7%AE%A1%E7%90%86%E4%B8%8E%E9%85%8D%E7%BD%AE%E7%BA%A6%E5%AE%9A)
- [08 · 默认路由与轮询策略](https://github.com/techhaha/mpay/wiki/V1-08-%E9%BB%98%E8%AE%A4%E8%B7%AF%E7%94%B1%E4%B8%8E%E8%BD%AE%E8%AF%A2%E7%AD%96%E7%95%A5)
- [09 · 订单与收款回调](https://github.com/techhaha/mpay/wiki/V1-09-%E8%AE%A2%E5%8D%95%E4%B8%8E%E5%88%B0%E8%B4%A6%E6%B5%81%E6%B0%B4)
- [10 · 商户通知与人工处理](https://github.com/techhaha/mpay/wiki/V1-10-%E5%95%86%E6%88%B7%E9%80%9A%E7%9F%A5%E4%B8%8E%E4%BA%BA%E5%B7%A5%E5%A4%84%E7%90%86)
- [29 · 后台设置与日常检查](https://github.com/techhaha/mpay/wiki/V1-29-%E5%90%8E%E5%8F%B0%E8%AE%BE%E7%BD%AE%E4%B8%8E%E6%97%A5%E5%B8%B8%E6%A3%80%E6%9F%A5)

## 配置收款插件

- [11 · 微信手机与PC监听](https://github.com/techhaha/mpay/wiki/V1-11-%E5%BE%AE%E4%BF%A1%E6%89%8B%E6%9C%BA%E4%B8%8EPC%E7%9B%91%E5%90%AC)
- [12 · 支付宝手机监听](https://github.com/techhaha/mpay/wiki/V1-12-%E6%94%AF%E4%BB%98%E5%AE%9D%E6%89%8B%E6%9C%BA%E7%9B%91%E5%90%AC)
- [13 · 支付宝账单收款](https://github.com/techhaha/mpay/wiki/V1-13-%E6%94%AF%E4%BB%98%E5%AE%9D%E8%B4%A6%E5%8D%95%E6%94%B6%E6%AC%BE)
- [14 · 收钱吧码牌收款](https://github.com/techhaha/mpay/wiki/V1-14-%E6%94%B6%E9%92%B1%E5%90%A7%E7%A0%81%E7%89%8C%E6%94%B6%E6%AC%BE)
- [33 · 银行卡公众号收款](https://github.com/techhaha/mpay/wiki/V1-33-%E9%93%B6%E8%A1%8C%E5%8D%A1%E5%85%AC%E4%BC%97%E5%8F%B7%E6%94%B6%E6%AC%BE)
- [34 · 动态码免输入插件](https://github.com/techhaha/mpay/wiki/V1-34-%E5%8A%A8%E6%80%81%E7%A0%81%E6%94%B6%E6%AC%BE%E6%8F%92%E4%BB%B6)
- [35 · 易支付平台接入](https://github.com/techhaha/mpay/wiki/V1-35-%E6%98%93%E6%94%AF%E4%BB%98%E5%B9%B3%E5%8F%B0%E6%8E%A5%E5%85%A5)
- [36 · Android 监听助手](https://github.com/techhaha/mpay/wiki/V1-36-Android%E7%9B%91%E5%90%AC%E5%8A%A9%E6%89%8B)
- [38 · PC 微信公众号监听助手](https://github.com/techhaha/mpay/wiki/V1-38-PC%E7%9B%91%E5%90%AC%E5%8A%A9%E6%89%8B)

## 业务网站接入

- [15 · 业务网站接入](https://github.com/techhaha/mpay/wiki/V1-15-%E4%B8%9A%E5%8A%A1%E7%BD%91%E7%AB%99%E6%8E%A5%E5%85%A5)
- [16 · 易支付V1接口参考](https://github.com/techhaha/mpay/wiki/V1-16-%E6%98%93%E6%94%AF%E4%BB%98V1%E6%8E%A5%E5%8F%A3%E5%8F%82%E8%80%83)
- [17 · 通知验签与联调排障](https://github.com/techhaha/mpay/wiki/V1-17-%E9%80%9A%E7%9F%A5%E9%AA%8C%E7%AD%BE%E4%B8%8E%E8%81%94%E8%B0%83%E6%8E%92%E9%9A%9C)

## 部署与维护

- [18 · 部署与后台任务](https://github.com/techhaha/mpay/wiki/V1-18-%E9%83%A8%E7%BD%B2%E4%B8%8E%E5%90%8E%E5%8F%B0%E4%BB%BB%E5%8A%A1)
- [19 · 备份恢复与域名迁移](https://github.com/techhaha/mpay/wiki/V1-19-%E5%A4%87%E4%BB%BD%E6%81%A2%E5%A4%8D%E4%B8%8E%E5%9F%9F%E5%90%8D%E8%BF%81%E7%A7%BB)
- [28 · 版本更新与文档维护](https://github.com/techhaha/mpay/wiki/V1-28-%E7%89%88%E6%9C%AC%E6%9B%B4%E6%96%B0%E4%B8%8E%E6%96%87%E6%A1%A3%E7%BB%B4%E6%8A%A4)
- [20 · 常见问题与运行排查](https://github.com/techhaha/mpay/wiki/V1-20-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E4%B8%8E%E8%BF%90%E8%A1%8C%E6%8E%92%E6%9F%A5)
- [31 · 登录验证码与请求限流](https://github.com/techhaha/mpay/wiki/V1-31-%E7%99%BB%E5%BD%95%E9%AA%8C%E8%AF%81%E7%A0%81%E4%B8%8E%E8%AF%B7%E6%B1%82%E9%99%90%E6%B5%81)

## 开发与扩展

以下面向接入或插件开发者，日常使用无需先阅读。

- [21 · 开发环境与目录结构](https://github.com/techhaha/mpay/wiki/V1-21-%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E4%B8%8E%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)
- [22 · 支付链路与数据约定](https://github.com/techhaha/mpay/wiki/V1-22-%E6%94%AF%E4%BB%98%E9%93%BE%E8%B7%AF%E4%B8%8E%E6%95%B0%E6%8D%AE%E7%BA%A6%E5%AE%9A)
- [23 · 支付插件开发](https://github.com/techhaha/mpay/wiki/V1-23-%E6%94%AF%E4%BB%98%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91)
- [24 · config-schema字段规则](https://github.com/techhaha/mpay/wiki/V1-24-config-schema%E5%AD%97%E6%AE%B5%E8%A7%84%E5%88%99)
- [25 · 主动采集与会话协作](https://github.com/techhaha/mpay/wiki/V1-25-%E4%B8%BB%E5%8A%A8%E9%87%87%E9%9B%86%E4%B8%8E%E4%BC%9A%E8%AF%9D%E5%8D%8F%E4%BD%9C)
- [26 · 前端组件与主题](https://github.com/techhaha/mpay/wiki/V1-26-%E5%89%8D%E7%AB%AF%E7%BB%84%E4%BB%B6%E4%B8%8E%E4%B8%BB%E9%A2%98)
- [27 · 数据库表与字段字典](https://github.com/techhaha/mpay/wiki/V1-27-%E6%95%B0%E6%8D%AE%E5%BA%93%E8%A1%A8%E4%B8%8E%E5%AD%97%E6%AE%B5%E5%AD%97%E5%85%B8)
- [30 · 收银台页面与扩展](https://github.com/techhaha/mpay/wiki/V1-30-%E6%94%B6%E9%93%B6%E5%8F%B0%E9%A1%B5%E9%9D%A2%E4%B8%8E%E6%89%A9%E5%B1%95)
- [32 · 业务边界与回归验收](https://github.com/techhaha/mpay/wiki/V1-32-%E4%B8%9A%E5%8A%A1%E8%BE%B9%E7%95%8C%E4%B8%8E%E5%9B%9E%E5%BD%92%E9%AA%8C%E6%94%B6)
- [37 · Android 客户端开发与构建](https://github.com/techhaha/mpay/wiki/V1-37-Android%E5%AE%A2%E6%88%B7%E7%AB%AF%E5%BC%80%E5%8F%91%E4%B8%8E%E6%9E%84%E5%BB%BA)

## 版本与反馈

- [Gitee V1 源码](https://gitee.com/technical-laohu/mpay/tree/v1/) · [GitHub V1 源码](https://github.com/techhaha/mpay/tree/v1)
- [Gitee 问题反馈](https://gitee.com/technical-laohu/mpay/issues) · [GitHub 问题反馈](https://github.com/techhaha/mpay/issues)
- [旧版使用百问百答](https://github.com/techhaha/mpay/wiki/%E6%97%A7%E7%89%88-%E4%BD%BF%E7%94%A8%E7%99%BE%E9%97%AE%E7%99%BE%E7%AD%94)：原文归档，仅供旧版安装查阅。

反馈问题时请提供程序版本、操作步骤、请求编号和脱敏错误信息；不要上传 KEY、平台密码、完整数据库或未脱敏日志。截图均为演示数据，不代表真实平台验收结果。
