<p align="right">
  <a href="./README.md"><img src="https://img.shields.io/badge/Portugu%C3%AAs-PT-BR?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Português"></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/English-EN-US?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English"></a>
</p>

<div align="center">

# Agile and Secure .NET Development

[![Research](https://img.shields.io/badge/Research-12%2F28%2F2026-0A66C2?style=flat-square)](.)
[![Focus](https://img.shields.io/badge/Focus-.NET%20%7C%20C%23%20%7C%20MCP-512BD4?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Curated-2EA44F?style=flat-square)](.)

**A curated guide to selecting MCP servers, building agents, and accelerating .NET development safely.**

</div>

This guide was researched on **December 28, 2026** and covers Model Context Protocol (MCP) servers for .NET, C#, ASP.NET Core, Azure, Microsoft 365, SQL Server, Roslyn, NuGet, and Microsoft tools.

> MCP is the correct acronym. “MPC” is a common typo.

<details>
<summary><strong>Table of contents</strong></summary>

- [Quick recommendations](#quick-recommendations)
- [Official Microsoft servers](#1-official-microsoft-servers)
- [C# SDKs and libraries](#2-c-sdks-and-libraries-for-building-mcps)
- [Roslyn and .NET code intelligence](#3-mcps-for-understanding-and-editing-netc-code)
- [NuGet and APIs](#4-nuget-net-documentation-and-apis)
- [Azure DevOps and CI/CD](#5-azure-devops-cicd-and-build)
- [Databases and messaging](#6-databases-data-and-messaging)
- [Web, desktop, and Office](#7-web-desktop-office-and-testing)
- [Daily productivity](#for-daily-productivity)
- [Security and operations](#10-security-and-operations)
- [Design-pattern skills](#12-design-pattern-skills)

</details>

---

## Quick recommendations

| Need | Start with |
|---|---|
| Current Microsoft documentation | **Microsoft Learn MCP** |
| Azure operations | **Azure MCP Server** |
| Azure DevOps repositories, pipelines, and work items | **Azure DevOps MCP** |
| Build MCP servers in C# | **Official C# SDK** |
| Understand a .NET solution with Roslyn semantics | **Roslyn Codelens MCP** or **Roslyn-Backed MCP** |
| Inspect NuGet package metadata | **NuGetMcpServer** or **NugetMcpCli** |
| Browser testing | **Playwright MCP** |
| SQL Server | **MSSQL MCP** or a specialized read-only server |
| RabbitMQ and MassTransit | **RabbitMQ MCP** or **RabbitMQ MassTransit MCP** |
| GitHub, issues, and pull requests | **GitHub MCP Server** |
| Faster .NET build/test loops for agents | **Fuse** |
| Manage multiple MCP servers in containers | **Docker MCP Toolkit** |
| Learn MCP with .NET examples | **mcp-dotnet-samples** |

## Legend

- **Official Microsoft** — repository or service maintained by Microsoft.
- **Official MCP/SDK** — project maintained by the Model Context Protocol organization in collaboration with Microsoft.
- **Community** — third-party project; validate its license, maintenance, security, and data handling.
- **Local** — normally runs through stdio on your machine.
- **Remote** — HTTP endpoint consumed by MCP clients.
- **Read-only** — predominantly inspection operations.
- **Write** — can modify resources; require permission review and human approval.

---

# 1. Official Microsoft servers

## 1.1 Documentation and knowledge

### Microsoft Learn MCP Server

- **Type:** Official Microsoft, remote HTTP
- **Link:** [MicrosoftDocs/mcp](https://github.com/MicrosoftDocs/mcp)
- **Endpoint:** `https://learn.microsoft.com/api/mcp`
- **Use:** search current Microsoft documentation, examples, and APIs; reduces answers based on stale knowledge.
- **Why it matters for .NET:** validate .NET, ASP.NET Core, Azure SDK, Entity Framework, MAUI, WPF, WinForms, Semantic Kernel, and Microsoft Agent Framework APIs.

```json
{
  "servers": {
    "microsoft-learn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    }
  }
}
```

> The endpoint is intended for MCP clients using Streamable HTTP. The public endpoint does not require an API key.

## 1.2 Azure and infrastructure

### Azure MCP Server

- **Type:** Official Microsoft, local or remote, write with approval
- **Link:** [microsoft/mcp — Azure.Mcp.Server](https://github.com/microsoft/mcp/tree/main/servers/Azure.Mcp.Server)
- **Docs:** [Azure MCP Server on Microsoft Learn](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/)
- **Use:** query and manage Azure resources, invoke Azure CLI/Developer CLI operations, and work with Cosmos DB, AI Search, Key Vault, Monitor, Redis, App Configuration, and RBAC.
- **For .NET:** a dedicated guide shows how to build a client with `ModelContextProtocol`, `Microsoft.Extensions.AI`, Azure Identity, and Azure OpenAI.
- **Packages:** NuGet `Azure.Mcp`, npm `@azure/mcp`, and PyPI `msmcp-azure`.
- **Authentication:** Microsoft Entra ID, Azure Identity, and RBAC permissions.

### Azure Skills

- **Type:** Official Microsoft, plugin with skills and MCP configuration
- **Link:** [microsoft/azure-skills](https://github.com/microsoft/azure-skills)
- **Use:** provides instructions, guardrails, and workflows for agents using Azure MCP Server.
- **Note:** installing Azure MCP Server does not automatically install the skills.

### Azure DevOps MCP

- **Type:** Official Microsoft, local, write with approval
- **Link:** [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp)
- **Use:** work items, boards, repositories, pull requests, pipelines, tests, and wiki.
- **For .NET:** useful for planning, code review, CI/CD, and build troubleshooting agents.

### Microsoft Fabric MCP

- **Type:** Official Microsoft, local
- **Link:** [microsoft/mcp — Fabric.Mcp.Server](https://github.com/microsoft/mcp/tree/main/servers/Fabric.Mcp.Server)
- **Use:** integrate agents with Microsoft Fabric and analytics data.

### Fabric Real-Time Intelligence MCP

- **Type:** Official Microsoft
- **Link:** [microsoft/fabric-rti-mcp](https://github.com/microsoft/fabric-rti-mcp)
- **Use:** Eventhouse, Azure Data Explorer, and Real-Time Intelligence services.

### Power BI Modeling MCP

- **Type:** Official Microsoft
- **Link:** [microsoft/powerbi-modeling-mcp](https://github.com/microsoft/powerbi-modeling-mcp)
- **Use:** semantic modeling operations for Power BI.

### Azure DocumentDB MCP

- **Type:** Official Microsoft
- **Link:** [microsoft/documentdb-mcp](https://github.com/microsoft/documentdb-mcp)
- **Use:** access Azure DocumentDB and DocumentDB/MongoDB-compatible databases.

### Azure Speech MCP

- **Type:** Official Microsoft
- **Link:** [microsoft/azure-speech-mcp-server](https://github.com/microsoft/azure-speech-mcp-server)
- **Use:** speech-to-text, text-to-speech, and Azure Speech capabilities.

### Microsoft Dev Box MCP

- **Type:** Official Microsoft
- **Link:** [microsoft/devbox-mcp-server](https://github.com/microsoft/devbox-mcp-server)
- **Use:** integrate agents with Microsoft Dev Box.

## 1.3 Microsoft 365, productivity, and data

| Server | Use |
|---|---|
| [Work IQ MCP](https://github.com/microsoft/work-iq) | Work IQ and work-related information |
| [SharePoint Embedded MCP](https://github.com/microsoft/SharePoint-Embedded-MCP-Server) | SharePoint Embedded operations |
| [Dataverse MCP](https://github.com/microsoft/Dataverse-MCP) | Dataverse environment access |
| [Microsoft Teams MCP](https://github.com/microsoft/IF-MCP-Server-for-Microsoft-Teams) | Teams bot integration example |
| [Visio Desktop MCP](https://github.com/microsoft/Visio-Desktop-MCP-Server) | Visio Desktop automation and inspection |
| [Microsoft Clarity MCP](https://github.com/microsoft/clarity-mcp-server) | Microsoft Clarity analytics |

## 1.4 Development, browser, and MCP infrastructure

### Playwright MCP

- **Type:** Official Microsoft, local
- **Link:** [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- **Use:** browse, inspect, test, and automate web applications.
- **For .NET:** useful for agents creating or debugging E2E tests for ASP.NET Core, Blazor, and web apps.

### GitHub MCP Server

- **Type:** Official GitHub/Microsoft, remote or local
- **Link:** [github/github-mcp-server](https://github.com/github/github-mcp-server)
- **Use:** query repositories, issues, pull requests, code search, Actions, and files through agents.
- **For .NET:** accelerate code review, CI failure investigation, issue triage, and code lookup without leaving the development environment.
- **Security:** use minimum OAuth/PAT scopes and human approval for mutating actions.

### Docker MCP Toolkit

- **Type:** Official Docker, infrastructure
- **Link:** [Docker MCP Catalog and Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/)
- **Use:** organize MCP servers into profiles, run containerized servers, and connect multiple clients to a gateway.
- **For .NET:** standardize GitHub, Playwright, database, and API tools per project while reducing local installations and dependency conflicts.
- **Note:** the catalog offers verified, versioned servers; advanced governance/gateway features may require a plan or invitation.

### Microsoft MCP Catalog

- **Link:** [microsoft/mcp](https://github.com/microsoft/mcp)
- **Use:** catalog and implementation of Microsoft MCP servers, including Azure and Fabric.

### MCP Gateway

- **Type:** Official Microsoft, infrastructure
- **Link:** [microsoft/mcp-gateway](https://github.com/microsoft/mcp-gateway)
- **Use:** reverse proxy and lifecycle management for MCP servers with stateful routing in Kubernetes.

### MCP Server Registry

- **Type:** Official Microsoft, registry
- **Link:** [microsoft/mcp-server-registry](https://github.com/microsoft/mcp-server-registry)
- **Use:** manifests for onboarding hosted MCP servers to Azure Connector Namespace.

### Microsoft MCP Samples for .NET

- **Link:** [microsoft/mcp-dotnet-samples](https://github.com/microsoft/mcp-dotnet-samples)
- **Use:** complete examples for creating and consuming MCP servers and clients in .NET.

### MCP on Windows Samples

- **Link:** [microsoft/mcp-on-windows-samples](https://github.com/microsoft/mcp-on-windows-samples)
- **Use:** MCP server examples for Windows.

### MCP for Beginners

- **Link:** [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners)
- **Use:** practical MCP course with examples in .NET/C#, Java, TypeScript, JavaScript, Rust, and Python.

---

# 2. C# SDKs and libraries for building MCPs

## Official MCP C# SDK

- **Type:** Official MCP, maintained in collaboration with Microsoft
- **Link:** [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk)
- **Docs:** [C# SDK API](https://csharp.sdk.modelcontextprotocol.io/)
- **Use:** implement MCP clients and servers in .NET.
- **Main packages:** `ModelContextProtocol`, `ModelContextProtocol.Core`, and `ModelContextProtocol.AspNetCore`.
- **Recommendation:** use this SDK as the baseline for new C# servers.

## MCPSharp

- **Type:** Community
- **Link:** [afrise/MCPSharp](https://github.com/afrise/MCPSharp)
- **Use:** .NET library for creating MCP servers and clients.

## Microsoft.Extensions.AI + Semantic Kernel

- **Links:** [Microsoft.Extensions.AI](https://learn.microsoft.com/en-us/dotnet/ai/microsoft-extensions-ai) and [LiteObject/mcp-with-semantic-kernel](https://github.com/LiteObject/mcp-with-semantic-kernel)
- **Use:** expose MCP tools to `IChatClient`, Semantic Kernel, and .NET agents.

## Microsoft Agent Framework

- **Link:** [ppiova/AgentFX-MCP-MicrosoftLearn](https://github.com/ppiova/AgentFX-MCP-MicrosoftLearn)
- **Use:** integrate Microsoft Learn MCP Server with Microsoft Agent Framework in C#.

---

# 3. MCPs for understanding and editing .NET/C# code

| Server | Best for |
|---|---|
| [Roslyn Codelens MCP](https://github.com/MarcelRoozekrans/roslyn-codelens-mcp) | Semantic navigation, call graphs, diagnostics, fixes, refactoring, quality audits, tests, DI, and assemblies |
| [Roslyn-Backed MCP](https://github.com/sight-picture/Roslyn-Backed-MCP) | Local-first Roslyn/MSBuildWorkspace analysis, navigation, diagnostics, refactoring, and test selection |
| [SharpTools MCP](https://github.com/kooshi/SharpToolsMCP) | C# solution analysis and modification with Roslyn context |
| [RoslynMcpServer](https://github.com/JoshuaRamirez/RoslynMcpServer) | Roslyn-powered C# refactoring operations |
| [C# Language MCP](https://github.com/jgauffin/csharp-language-server) | Roslyn symbols, references, implementations, diagnostics, quality hotspots, ISO 5055 metrics, and NuGet exploration |
| [DotNetLens MCP](https://github.com/mdziadowiec/DotNetLensMCP) | C# and VB.NET semantic analysis, navigation, refactoring, and generation |
| [CSharp Analyser MCP](https://github.com/undy-mosq/CSharpAnalyserMcp) | Read-only solution browsing, types, XML docs, signatures, and method bodies |
| [dotnet-context-mcp](https://github.com/sayinbrahim/dotnet-context-mcp) | Roslyn solution analysis and agent context |

> Prefer servers using Roslyn/MSBuildWorkspace instead of text-only solutions. They understand references, types, generics, interfaces, partial classes, and compiler diagnostics.

---

# 4. NuGet, .NET documentation, and APIs

| Server | Use |
|---|---|
| [NuGetMcpServer](https://github.com/DimonSmart/NugetMcpServer) | Real NuGet API metadata to reduce package/version hallucinations |
| [NugetMcpCli](https://github.com/kristoffer-tungland/NugetMcpCli) | Types, methods, properties, parameters, and XML docs from local NuGet packages |
| [Nuget Assembly MCP](https://github.com/khalidabuhakmeh/NugetAssemblyMcp) | NuGet package and assembly inspection |
| [NuGet Docs MCP](https://github.com/AdamTovatt/nuget-docs-mcp) | Documentation for locally installed packages |
| [NuGet Package Server](https://github.com/roboz0r/nuget-package-server) | Package type information |
| [dotnet-docs-mcp](https://github.com/danespinosa/dotnet-docs-mcp) | Read-only Microsoft Learn, NuGet metadata, and local SDK information |
| [MCPify](https://github.com/abdebek/MCPify) | Load OpenAPI/Swagger specifications and expose operations as MCP tools |

---

# 5. Azure DevOps, CI/CD, and build

| Server | Use |
|---|---|
| [Azure DevOps MCP — official](https://github.com/microsoft/azure-devops-mcp) | Official Azure DevOps integration |
| [mcpserver.azuredevops](https://github.com/StefH/mcpserver.azuredevops) | Azure DevOps access as a .NET Tool |
| [Azure DevOps MCP with Entra ID](https://github.com/heluxenhofer/mcp-server-azure-devops) | Entra ID authentication |
| [Azure DevOps Skills](https://github.com/microsoft/azure-devops-skills) | Reusable workflows for backlog, work items, iterations, builds, pipelines, and security alerts |
| [Azure DevOps Server MCP](https://github.com/eXoz00rd/AzureMCP) | On-premises Azure DevOps Server, .NET 10, official MCP SDK, and PAT |
| [Fuse](https://github.com/Litenova-Solutions/Fuse) | Faster .NET build and test loops for coding agents |
| [Helix MCP](https://github.com/lewing/helix.mcp) | Investigate Helix and Azure DevOps CI failures |
| [BenchmarkRunner MCP](https://github.com/alexbel83/Mcp.BenchmarkRunner) | Run BenchmarkDotNet on demand and return results |

---

# 6. Databases, data, and messaging

| Server | Use |
|---|---|
| [MSSQL MCP](https://github.com/Aaronontheweb/mssql-mcp) | C# implementation for LLM integration with SQL Server |
| [MSSQL MCP .NET 11](https://github.com/codegiveness/mssql-mcp) | Schema discovery, read-only SQL with AST validation, query plans, and health checks |
| [MSSQL Read-only MCP](https://github.com/oguzhanpisgin/mssql-readonly-mcp) | SELECT-only gate, permission checks, and chained audit log |
| [Azure DocumentDB MCP](https://github.com/microsoft/documentdb-mcp) | Azure DocumentDB and compatible databases |
| [RabbitMQ MCP](https://github.com/amazon-mq/mcp-server-rabbitmq) | Broker management, queues, exchanges, health checks, observability, and blue-green migration |
| [RabbitMQ MassTransit MCP](https://github.com/StevePic95/rabbitmq-masstransit-mcp) | MassTransit error queues, fault parsing, and message republishing |

---

# 7. Web, desktop, Office, and testing

| Server | Use |
|---|---|
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Browser automation and testing |
| [Motus](https://github.com/DataficationSDK/Motus) | .NET browser automation and testing with Chromium/Firefox |
| [MCP Server for IIS](https://github.com/dotnet-demos/mcp-server-iis) | IIS management |
| [Excel MCP](https://github.com/sbroenne/mcp-server-excel) | Excel, Power Query, DAX, VBA, PivotTables, and charts |
| [PowerPoint MCP](https://github.com/sbroenne/mcp-server-powerpoint) | PowerPoint creation and editing |
| [OfficeAgent.NET](https://github.com/ilia-sokolov/OfficeAgent.NET) | .NET library and MCP server for Word, PowerPoint, and Excel |

---

# 8. Specialized .NET ecosystem MCPs

| Server | Use |
|---|---|
| [MemoryLens MCP](https://github.com/MarcelRoozekrans/memorylens-mcp) | .NET memory profiling with EventPipe and actionable fix suggestions |
| [dnSpy MCP](https://github.com/freelyflyyy/dnSpy.MCP) | .NET decompilation and analysis with dnSpyEx |
| [Perigon CLI](https://github.com/AterDev/Perigon.CLI) | ASP.NET Core/EF Core backend generation with CLI, Web UI, and MCP |
| [ABP MCP](https://github.com/tekthar/abp-mcp) | Generate MCP servers from ABP Framework applications |

---

# 9. How to choose

1. Start with **Microsoft Learn MCP**.
2. Add the **official C# SDK** for your own server.
3. Use **mcp-dotnet-samples** as a reference.
4. For an existing solution, evaluate a Roslyn server.
5. For Azure, use **Azure MCP Server** and **Azure Skills**.
6. For Azure DevOps, use the **official Azure DevOps MCP**.

## For code quality

- **Roslyn Codelens MCP** — broadest analysis and refactoring coverage.
- **Roslyn-Backed MCP** — local-first MSBuildWorkspace approach.
- **DotNetLens MCP** — C#/VB.NET analysis.
- **CSharp Analyser MCP** — safe read-only browsing.

## For daily productivity

- Use **GitHub MCP Server** for issues, pull requests, code search, and Actions.
- Use **Docker MCP Toolkit** for project profiles and containerized servers.
- Use **C# Language MCP** for semantic symbol queries and diagnostics.
- Use **Fuse** for incremental build/test loops during frequent agent edits.
- Install **Microsoft Skills** only for domains needed by the project; loading all skills causes context dilution.

## For NuGet

- Use **NuGetMcpServer** for public API metadata.
- Use **NugetMcpCli** for local assemblies and XML docs.
- Use **NuGet Docs MCP** for documentation of installed packages.

## For databases

- Prefer read-only servers for investigation.
- Require schema/table allowlists and SQL validation.
- Never expose credentials or connection strings to a model.
- Use corporate authentication and RBAC where available.

---

# 10. Security and operations

## Practical rules

- **Start read-only.** Enable writes only after measuring risk.
- **Require human approval** for deploys, deletes, message sending, package publishing, and production changes.
- **Never place secrets in `mcp.json`.** Use environment variables, Secret Manager, Key Vault, or managed identities.
- **Limit tools per project.** Do not enable every server and every tool.
- **Review community licenses and maintenance.**
- **Pin versions** in corporate environments.
- **Audit commands and parameters** before execution.
- **Separate development, staging, and production environments.**
- **Protect remote endpoints** with authentication, authorization, TLS, and rate limiting.

## Minimum evaluation checklist

1. Is the project maintained and releasing updates?
2. Does the license allow your intended use?
3. Does it use the official MCP SDK?
4. Does it offer safe local and/or remote transports?
5. Is there read-only mode or allowlisting?
6. Which permissions, credentials, and data does it access?
7. Are logs, auditing, and explicit error handling available?
8. Can the configuration be reproduced in CI/CD?

---

# 11. VS Code configuration example

Example `.vscode/mcp.json` with Microsoft Learn and Azure MCP:

```json
{
  "servers": {
    "microsoft-learn": {
      "type": "http",
      "url": "https://learn.microsoft.com/api/mcp"
    },
    "azure": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@azure/mcp@latest", "server", "start"]
    }
  }
}
```

> Azure MCP Server may require Microsoft Entra ID authentication and RBAC permissions.

---

# 12. Design-pattern skills

The four skills below were copied from `C:\Users\joao.reis\.cursor\skills` into the repository [`skills/`](skills/) folder. They cover Gang of Four pattern selection, creational, structural, and behavioral patterns, with C#/.NET-specific guidance.

- [Design-pattern overview](skills/design-patterns-overview/SKILL.md)
  - [Quick catalog](skills/design-patterns-overview/catalog.md)
  - [C#/.NET notes](skills/design-patterns-overview/dotnet-notes.md)
- [Creational patterns](skills/design-patterns-creational/SKILL.md)
- [Structural patterns](skills/design-patterns-structural/SKILL.md)
- [Behavioral patterns](skills/design-patterns-behavioral/SKILL.md)

## Microsoft Skills

- **Type:** Official Microsoft, agent skills
- **Link:** [microsoft/skills](https://github.com/microsoft/skills)
- **Use:** focused skills for Azure SDK, Microsoft Foundry, MCP, and coding agents.
- **Recommendation:** install only the skills needed by the project; the repository warns against loading all skills because of context rot.

---

# 13. Primary sources

- [Microsoft Learn MCP Server](https://github.com/MicrosoftDocs/mcp)
- [Microsoft MCP Catalog](https://github.com/microsoft/mcp)
- [Azure MCP Server documentation](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/)
- [Azure MCP .NET quickstart](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/get-started/languages/dotnet)
- [Official C# SDK for MCP](https://github.com/modelcontextprotocol/csharp-sdk)
- [Microsoft MCP for .NET samples](https://github.com/microsoft/mcp-dotnet-samples)
- [Microsoft MCP for Beginners](https://github.com/microsoft/mcp-for-beginners)
- [Microsoft Azure DevOps MCP](https://github.com/microsoft/azure-devops-mcp)
- [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp)
- [GitHub MCP Server](https://github.com/github/github-mcp-server)
- [Docker MCP Catalog and Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/)
- [C# Language MCP](https://github.com/jgauffin/csharp-language-server)
- [Fuse — faster .NET build/test loop](https://github.com/Litenova-Solutions/Fuse)
- [Microsoft Agent Skills](https://github.com/microsoft/skills)
- [Azure DevOps Skills](https://github.com/microsoft/azure-devops-skills)
- [RabbitMQ MCP — Amazon MQ](https://github.com/amazon-mq/mcp-server-rabbitmq)
- [RabbitMQ MassTransit MCP](https://github.com/StevePic95/rabbitmq-masstransit-mcp)
- [Refactoring Guru — Design Patterns](https://refactoring.guru/design-patterns)

## Research note

This list prioritizes servers directly relevant to .NET/C# and the Microsoft ecosystem. Community projects change quickly; before production use, validate the current version, license, repository activity, security, transport, authentication, and runtime requirements.
