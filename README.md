# WMS

![Warehouse inventory and fulfillment workspace](assets/readme/wms-hero.svg)

> A warehouse workspace for tracking inventory and day-to-day operations.

This repository contains the `wms-clean` web application and related warehouse project materials. The app is built with Next.js and includes a Prisma data layer.

## Run the application

Follow the setup instructions in `wms-clean/README.md`. The app uses Bun:

```bash
cd wms-clean
bun install
bun run index.ts
```

Use the application’s own configuration and database instructions before connecting it to real warehouse data.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
