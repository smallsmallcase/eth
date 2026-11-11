---
title: "集成开发环境 (IDE)"
description: "了解用于以太坊开发的 Web 端和桌面端 IDE，包括 Remix、VS Code 及常用插件。"
lang: zh
---

> **本文要点**
> - 以太坊开发对 IDE 没有特殊要求，用你顺手的编辑器即可
> - 想快速上手不配环境，用 Remix 等 Web IDE，浏览器里就能写、编译、部署合约
> - 桌面端首选 VS Code 或 JetBrains，装上 Solidity 插件就有语法高亮等支持

在以太坊上写应用，[集成开发环境（IDE）](https://wikipedia.org/wiki/Integrated_development_environment)的选择和写其他软件没什么两样。可选项很多，归根结底选你最顺手的就好——对你来说最好的以太坊 IDE，很可能就是你已经在用的那个。

## 基于 Web 的 IDE {#web-based-ides}

如果想在[搭建本地开发环境](https://ethereum.org/zh/developers/local-environment/)之前先动手试试代码，这些 Web 应用专为以太坊智能合约开发定制，打开浏览器就能用。

**[Remix](https://remix.ethereum.org/)** — _Web IDE，内置静态分析和测试用区块链虚拟机。_

- [文档](https://remix-ide.readthedocs.io/en/latest/#)
- [Gitter](https://gitter.im/ethereum/remix)

**[ChainIDE](https://chainide.com/)** — _基于云的多链 IDE。_

- [文档](https://chainide.gitbook.io/chainide-english-1/)
- [帮助论坛](https://forum.chainide.com/)

**[Replit (Solidity Starter - Beta)](https://replit.com/@replit/Solidity-starter-beta)** — _可定制的以太坊开发环境，支持热重载、错误检查和测试网。_

- [文档](https://docs.replit.com/)

**[Tenderly Sandbox](https://sandbox.tenderly.co/)** — _快速原型环境，在浏览器里用 Solidity 和 JavaScript 编写、执行和调试智能合约。_

**[EthFiddle](https://ethfiddle.com/)** — _Web IDE，可编写、编译和调试智能合约。_

- [Gitter](https://gitter.im/loomnetwork/ethfiddle)

## 桌面 IDE {#desktop-ides}

大多数主流 IDE 都有增强以太坊开发体验的插件，至少能为[智能合约语言](../以太坊技术栈/智能合约/智能合约语言.md)提供语法高亮。

**Visual Studio Code** — _专业跨平台 IDE，有官方以太坊支持。_

- [Visual Studio Code](https://code.visualstudio.com/)
- [代码示例](https://github.com/Azure-Samples/blockchain/blob/master/blockchain-workbench/application-and-smart-contract-samples/readme.md)
- [GitHub](https://github.com/microsoft/vscode)

**JetBrains IDE（IntelliJ IDEA 等）** — _面向软件开发者和团队的工具套件。_

- [JetBrains](https://www.jetbrains.com/)
- [GitHub](https://github.com/JetBrains)
- [IntelliJ Solidity](https://github.com/intellij-solidity/intellij-solidity/)

**Remix Desktop** — _在本地计算机上运行的 Remix IDE。_

- [下载](https://github.com/ethereum/remix-desktop/releases)
- [GitHub](https://github.com/ethereum/remix-desktop)

## 插件和扩展 {#plugins-extensions}

- [solidity](https://marketplace.visualstudio.com/items?itemName=JuanBlanco.solidity) - VS Code 的 Solidity 语言插件
- [Solidity + Hardhat for VS Code](https://marketplace.visualstudio.com/items?itemName=NomicFoundation.hardhat-solidity) - Hardhat 团队提供的 Solidity 和 Hardhat 支持
- [Prettier Solidity](https://github.com/prettier-solidity/prettier-plugin-solidity) - 基于 Prettier 的 Solidity 代码格式化工具

## 延伸阅读 {#further-reading}

- [以太坊 IDE](https://www.alchemy.com/dapps/list-of/solidity-developer-tools-on-ethereum) _- Alchemy 整理的以太坊 IDE 列表_

_知道对你有帮助的社区资源？欢迎编辑本页补充！_
