<div align="center">
  <img src="public/kivuno.svg" width="72" alt="Kivuno" />
  <h1>NSC Multi-Harness · Kivuno</h1>
  <p>A desktop workspace where Codex, Claude and Antigravity work together on one software project.</p>
</div>

> **Team1 Vietnam UniHack 2026** · team NoSleepClub · built on **Avalanche Fuji**
>
> **Vietnamese below** · [Tiếng Việt](#phần-tiếng-việt)

This repository is my own copy of NoSleepClub's Kivuno project, originally developed at [dakiemdarktharr/WWW](https://github.com/dakiemdarktharr/WWW). It keeps the complete commit history of every contributor. I was a core contributor, and this README describes the product and my part in it.

When a team builds software with several AI assistants, requests get passed between separate sessions, progress has to be collected by hand, and changes collide. Kivuno puts everything in one workspace attached to a Git project: discussion, planning, task assignment and review. Independent tasks run in parallel in their own Git worktrees, and a person approves each result before it is merged.

[![Electron](https://img.shields.io/badge/Desktop-Electron-47848F?logo=electron&logoColor=white)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/UI-React-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Solidity](https://img.shields.io/badge/Contracts-Solidity-363636?logo=solidity&logoColor=white)](contracts/)
[![Avalanche Fuji](https://img.shields.io/badge/Chain-Avalanche%20Fuji-E84142?logo=avalanche&logoColor=white)](https://testnet.snowtrace.io/address/0xC3b323443C6964404880b04F949636f742671474)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20%7C%20macOS-555)](docs/DESKTOP.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Contents:** [My contributions](#my-contributions) · [What Kivuno does](#what-kivuno-does) · [Payments on Avalanche](#plan-payments-on-avalanche-fuji) · [Architecture](#architecture) · [Run locally](#run-locally) · [Vietnamese](#phần-tiếng-việt)

## My contributions

### Blockchain payment system on Avalanche

I built the whole plan-payment system on Avalanche Fuji C-Chain, from the smart contracts to the checkout UI.

- **Smart contracts.** I wrote [`KivunoPlans`](contracts/KivunoPlans.sol) for subscription payments and plan quotas, then [`KivunoPlansSponsored`](contracts/KivunoPlansSponsored.sol), the contract used today. It verifies the buyer's signature, blocks reused orders, forwards the payment to the owner wallet, stores the plan and its expiry on chain, and emits a `PlanPaid` event. I also wrote a local tool for deploying the contracts to Fuji.
- **A wallet for every account.** The browser creates a wallet when a user signs up or signs in, before checkout. The private key is encrypted with AES-GCM and stays in the browser; the server never holds it.
- **Gas-free checkout.** The buyer's wallet signs a USDC `ReceiveWithAuthorization` (EIP-3009) bound to the order, plan and contract. A project relayer submits the transaction and pays gas, so buyers need no AVAX or USDC.
- **Entitlements.** The server checks the receipt and the events of each order, then syncs the plan and its expiry from the chain. Renewing extends the current plan by 30 days and switching plans starts a new term.
- **Bank QR checkout.** I also built a VND bank-transfer checkout that publishes a hashed receipt on Fuji, plus a script that recomputes the commitment and checks the finalized transaction. I wrote a [review of Vietnamese payment regulations](docs/KIVUNO-VN-PAYMENTS.md) to guide this design.

Code: [`server/sponsored-billing.ts`](server/sponsored-billing.ts), [`server/bank-checkout.ts`](server/bank-checkout.ts), [`src/embedded-wallet.ts`](src/embedded-wallet.ts), [`src/SponsoredCheckout.tsx`](src/SponsoredCheckout.tsx), [`scripts/fuji-qr-receipt.mjs`](scripts/fuji-qr-receipt.mjs).

### Desktop update and release system

I built the in-app update flow and much of the release pipeline for Windows, Linux and macOS.

- **Updater.** The app checks the release feed at startup and every 30 minutes and shows an **Update** button in the title bar. One click downloads the package, checks its size and SHA-256 against the release manifest, installs it and reopens Kivuno. I wrote the update helpers for macOS (in-place ZIP update) and Linux, and made Windows stage the update before restarting.
- **Releases.** I shipped Kivuno 0.9.2, 0.9.11, 0.9.16 and 0.9.19 across all three platforms. I added checks that every platform ships the same version, published only packages verified by CI, staged macOS files straight from hosted CI, and set up versioned macOS download routes.

Code: [`desktop/mac-update-helper.sh`](desktop/mac-update-helper.sh), [`desktop/linux-update-helper.sh`](desktop/linux-update-helper.sh), [`src/UpdatePatches.tsx`](src/UpdatePatches.tsx), [`scripts/publish-desktop-release.mjs`](scripts/publish-desktop-release.mjs).

### Bringing Claude into the workspace

I integrated Claude so it can join a Kivuno project as a team member.

- **Claude connector.** Claude web, Claude Desktop and Claude Code connect to Kivuno's MCP server through OAuth. A user approves access in a consent screen and shares a specific project with Claude. Kivuno marks Claude as connected only after a real MCP handshake, not just after OAuth.
- **Reliable status.** Connection status stays in sync through retries and rechecks. Users can renew or revoke a connection, and only minimal message data is shared.
- **Setup and directory.** I simplified sign-in for Claude Desktop and Claude Code, wrote the in-app connector guide, and prepared the submission to Claude's connector directory.

Code: [`server/claude-oauth.ts`](server/claude-oauth.ts), [`server/claude-web.ts`](server/claude-web.ts), [`src/ClaudeConsent.tsx`](src/ClaudeConsent.tsx), [`src/ClaudeConnectorGuide.tsx`](src/ClaudeConnectorGuide.tsx), [design notes](docs/CLAUDE-CONNECTION-UX.md).

### Other work

- **Background work routing.** I routed PowerPoint requests in the Sade planner to available background Codex harnesses, isolated slide export from gateway startup, and recovered rejected worker output.
- **Provider connections.** I fixed Antigravity sign-in and its device-account check, recovered Gemini sign-in, and let one Antigravity connection be shared across Kivuno accounts.
- **Web portal.** I added signed-in accounts to the portal navigation and kept web sign-in separate from desktop pairing.
- **Contest documentation.** I wrote the Team1 Vietnam UniHack 2026 submission and the project overview.

## What Kivuno does

| Area                 | What it does                                                                     |
| -------------------- | -------------------------------------------------------------------------------- |
| **Chat**             | Project discussion, requests, and replies from each team member.                 |
| **Team**             | Provider profiles, connections, models and available usage.                      |
| **Sade / Workroom**  | Dependency-aware planning, assignment and coordinated execution.                 |
| **Sessions / Tasks** | Sessions, progress, tools and assigned tasks.                                    |
| **Reviews**          | Diffs and test evidence; request changes or approve integration.                 |
| **Plans & payment**  | Choose, activate and renew a plan on Avalanche Fuji.                             |
| **Project access**   | AEGIS policies, machine permissions and approvals, under **Advanced**.           |

Task locks, edit scopes and leases keep agents from taking the same task or editing over each other. After an interruption Kivuno keeps its state so the user can check it and recover.

### AI providers

| Provider        | Integration                                                                                     |
| --------------- | ----------------------------------------------------------------------------------------------- |
| **Codex**       | Official Codex App Server with ChatGPT sign-in and a separate configuration for each profile.   |
| **Antigravity** | CLI over ACP with the Google account on the machine, after the user confirms it.                |
| **Claude**      | Claude Web, Claude Desktop or Claude Code over MCP.                                             |

Kivuno uses each account's own access and quota. It never creates provider accounts or switches to a paid API by itself.

## Plan payments on Avalanche Fuji

The contest demo charges nothing. Plus and Max show prices of **2 USDC** and **6 USDC** for 30 days, and each purchase actually transfers **0 USDC**. Users never fund a wallet or pay gas.

1. **Account wallet.** The browser creates and links a wallet when the user signs up or signs in.
2. **Buyer signs.** After confirming a plan, the wallet signs an EIP-3009 `ReceiveWithAuthorization` for zero tokens, bound to the order, plan and contract.
3. **Relayer submits.** The project relayer sends the transaction and pays gas with test AVAX.
4. **Contract settles.** `KivunoPlansSponsored` verifies the signature, blocks replays, forwards 0 USDC to the owner wallet, stores the plan and expiry, and emits `PlanPaid`.
5. **Kivuno grants access.** The server checks the receipt and the order's events, then syncs the user's plan from the chain.

| Component                     | Fuji address                                                                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **KivunoPlansSponsored**      | [`0xC3b323443C6964404880b04F949636f742671474`](https://testnet.snowtrace.io/address/0xC3b323443C6964404880b04F949636f742671474) |
| **Circle test USDC**          | [`0x5425890298aed601595a70AB815c96711a31Bc65`](https://testnet.snowtrace.io/address/0x5425890298aed601595a70AB815c96711a31Bc65) |
| **Project gas wallet**        | [`0xDcAdCD82de8dadB9d086c579553112bB8B293d78`](https://testnet.snowtrace.io/address/0xDcAdCD82de8dadB9d086c579553112bB8B293d78) |
| **Owner wallet**              | [`0x2b5A65B5C404b48Ba775d3A9ea7ee9EAF2BC2805`](https://testnet.snowtrace.io/address/0x2b5A65B5C404b48Ba775d3A9ea7ee9EAF2BC2805) |

[Contract source](contracts/KivunoPlansSponsored.sol) · [ABI and bytecode](shared/kivuno-plans-sponsored-artifact.json) · [Sourcify verification](https://repo.sourcify.dev/43113/0xC3b323443C6964404880b04F949636f742671474) · [Architecture and configuration](docs/KIVUNO-SPONSORED-BILLING.md)

## Architecture

- **Desktop:** Electron runs the UI, the coordinator and the runtimes on the user's machine. Git repositories and task execution stay local.
- **Web and cloud:** accounts, desktop pairing, remote coordination and plan entitlements.
- **Blockchain:** the Fuji contract confirms plan purchases and stores their expiry. AEGIS project access is a separate policy feature.

Git worktrees isolate checkouts; they are not an operating-system sandbox. See [security](docs/SECURITY.md) and [hybrid architecture and recovery](docs/HYBRID.md).

```text
src/          React UI and API client
server/       Coordinator, provider sessions, access control and billing
cloud/        Cloud runtime coordination and machine connections
desktop/      Electron, packaging and app updates
contracts/    Solidity contracts and test fixtures
shared/       Types, protocols, ABI and shared artifacts
scripts/      Build, packaging, deployment and verification
tests/        Unit, integration and UI tests
docs/         Usage, architecture and operations guides
```

## Run locally

Requires **Node.js 24.22.1 or later in the 24.x line**, npm and Git.

```sh
npm ci
npm run build
npm start
```

Open `http://127.0.0.1:4317`. For UI development, run `npm run dev` and open `http://127.0.0.1:5173`.

| Command                   | Purpose                                     |
| ------------------------- | ------------------------------------------- |
| `npm test`                | Unit and integration tests.                 |
| `npm run test:portal`     | Website, sign-in and desktop pairing.       |
| `npm run test:desktop`    | Desktop UI.                                 |
| `npm run check`           | Formatting, tests and build.                |
| `npm run payment:compile` | Compile the Fuji contracts.                 |

Test the plan purchase flow:

```sh
node --import tsx --test tests/billing.test.ts tests/sponsored-billing.test.ts tests/sponsored-checkout.e2e.ts tests/cloud-runner.test.ts
```

More guides: [desktop install and releases](docs/DESKTOP.md) · [AI providers](docs/PROVIDERS.md) · [MCP connections](docs/EXTERNAL-MESH.md) · [AEGIS project access](docs/AEGIS.md).

## Credits and license

Kivuno is a NoSleepClub project, originally developed at [dakiemdarktharr/WWW](https://github.com/dakiemdarktharr/WWW). All contributors' commits are preserved in this repository's history. It is an independent project, not an official product of the AI providers it integrates. The code is released under the [MIT License](LICENSE).

---

## Phần tiếng Việt

> **Team1 Vietnam UniHack 2026** · đội NoSleepClub · xây dựng trên **Avalanche Fuji**

Repository này là bản riêng của mình cho dự án Kivuno của NoSleepClub, phát triển ban đầu tại [dakiemdarktharr/WWW](https://github.com/dakiemdarktharr/WWW), giữ nguyên toàn bộ lịch sử commit của mọi thành viên. Mình là một trong những người đóng góp chính, và README này mô tả sản phẩm cùng phần việc của mình.

Khi một nhóm dùng nhiều trợ lý AI để phát triển phần mềm, yêu cầu bị chuyển qua lại giữa các phiên riêng, tiến độ phải tổng hợp thủ công và các thay đổi dễ chồng chéo. Kivuno đưa mọi thứ vào một không gian làm việc chung gắn với dự án Git: trao đổi, lập kế hoạch, phân công và duyệt thay đổi. Các nhiệm vụ độc lập chạy song song trong Git worktree riêng, và người phụ trách duyệt kết quả trước khi tích hợp.

## Đóng góp của mình

### Hệ thống thanh toán blockchain trên Avalanche

Mình xây dựng toàn bộ hệ thống thanh toán gói trên Avalanche Fuji C-Chain, từ hợp đồng thông minh đến giao diện checkout.

- **Hợp đồng thông minh.** Mình viết [`KivunoPlans`](contracts/KivunoPlans.sol) cho thanh toán gói và hạn mức sử dụng, sau đó là [`KivunoPlansSponsored`](contracts/KivunoPlansSponsored.sol), hợp đồng đang dùng hiện nay. Hợp đồng kiểm tra chữ ký người mua, chống dùng lại đơn, chuyển khoản thanh toán tới ví chủ, lưu gói và hạn dùng trên chain, rồi phát sự kiện `PlanPaid`. Mình cũng viết công cụ triển khai hợp đồng lên Fuji.
- **Ví riêng cho mỗi tài khoản.** Trình duyệt tạo ví khi người dùng đăng ký hoặc đăng nhập, trước bước checkout. Khóa riêng được mã hóa AES-GCM và chỉ nằm trong trình duyệt; máy chủ không giữ khóa.
- **Checkout không tốn gas.** Ví người mua ký `ReceiveWithAuthorization` (EIP-3009) của USDC, ràng buộc với đơn, gói và hợp đồng. Ví relayer của dự án gửi giao dịch và trả gas, nên người mua không cần AVAX hay USDC.
- **Cấp quyền sử dụng.** Máy chủ kiểm tra biên nhận và các sự kiện của từng đơn, rồi đồng bộ gói và hạn dùng từ chain. Gia hạn cùng gói cộng thêm 30 ngày, đổi gói bắt đầu kỳ mới.
- **Checkout bằng QR ngân hàng.** Mình xây thêm luồng chuyển khoản VND, công bố biên nhận dạng mã băm lên Fuji, kèm script tính lại mã cam kết và kiểm tra giao dịch đã final. Mình cũng viết [bản rà soát quy định thanh toán tại Việt Nam](docs/KIVUNO-VN-PAYMENTS.md) để định hướng thiết kế này.

### Hệ thống cập nhật và phát hành ứng dụng

Mình xây dựng luồng cập nhật trong ứng dụng và phần lớn quy trình phát hành cho Windows, Linux và macOS.

- **Cập nhật.** Ứng dụng kiểm tra bản mới khi khởi động và mỗi 30 phút, rồi hiện nút **Cập nhật** trên thanh tiêu đề. Chỉ một lần bấm, Kivuno tải gói, đối chiếu kích thước và SHA-256 với manifest, cài đặt và mở lại. Mình viết trình cập nhật cho macOS (cập nhật tại chỗ bằng ZIP) và Linux, và cho Windows chuẩn bị bản cập nhật trước khi khởi động lại.
- **Phát hành.** Mình phát hành các bản 0.9.2, 0.9.11, 0.9.16 và 0.9.19 đồng bộ trên ba nền tảng, thêm bước kiểm tra phiên bản giữa các nền tảng, chỉ công bố gói đã được CI xác minh, lấy file macOS trực tiếp từ CI và thiết lập đường dẫn tải macOS theo phiên bản.

### Đưa Claude vào môi trường làm việc

Mình tích hợp Claude để Claude có thể tham gia dự án Kivuno như một thành viên.

- **Claude connector.** Claude web, Claude Desktop và Claude Code kết nối với MCP server của Kivuno qua OAuth. Người dùng cấp quyền trên màn hình đồng ý và chia sẻ từng dự án cụ thể cho Claude. Kivuno chỉ báo đã kết nối sau khi MCP handshake thành công, không chỉ dựa vào OAuth.
- **Trạng thái ổn định.** Trạng thái kết nối luôn được đồng bộ nhờ cơ chế thử lại và kiểm tra định kỳ. Người dùng có thể gia hạn hoặc thu hồi kết nối, và chỉ dữ liệu tin nhắn tối thiểu được chia sẻ.
- **Cài đặt.** Mình đơn giản hóa đăng nhập Claude Desktop và Claude Code, viết hướng dẫn kết nối trong ứng dụng và chuẩn bị hồ sơ đưa connector lên thư mục của Claude.

### Các phần khác

- **Điều phối việc chạy nền.** Chuyển yêu cầu PowerPoint trong Sade sang các Codex harness chạy nền, tách bước xuất slide khỏi lúc khởi động gateway và khôi phục kết quả worker bị từ chối.
- **Kết nối nhà cung cấp.** Sửa đăng nhập Antigravity và bước xác nhận tài khoản thiết bị, khôi phục đăng nhập Gemini, và cho phép dùng chung một kết nối Antigravity giữa các tài khoản Kivuno.
- **Cổng web.** Hiện tài khoản đã đăng nhập trên thanh điều hướng và tách đăng nhập web khỏi ghép nối desktop.
- **Hồ sơ dự thi.** Viết hồ sơ Team1 Vietnam UniHack 2026 và phần giới thiệu dự án.

## Chạy trên máy

Cần **Node.js 24.22.1 trở lên trong dòng 24.x**, npm và Git.

```sh
npm ci
npm run build
npm start
```

Mở `http://127.0.0.1:4317`. Để phát triển giao diện, chạy `npm run dev` và mở `http://127.0.0.1:5173`.

Kivuno là dự án của NoSleepClub, phát triển ban đầu tại [dakiemdarktharr/WWW](https://github.com/dakiemdarktharr/WWW). Mã nguồn phát hành theo [giấy phép MIT](LICENSE).
