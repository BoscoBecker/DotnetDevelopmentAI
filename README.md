<p align="right">
  <a href="./README.md"><img src="https://img.shields.io/badge/Portugu%C3%AAs-PT-BR?style=for-the-badge&logo=googletranslate&logoColor=white" alt="Português"></a>
  <a href="./README.en.md"><img src="https://img.shields.io/badge/English-EN-US?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English"></a>
</p>

<div align="center">

# Desenvolvimento ágil e seguro no desenvolvimento .NET

[![Pesquisa](https://img.shields.io/badge/Pesquisa-28%2F12%2F2026-0A66C2?style=flat-square)](.)
[![Foco](https://img.shields.io/badge/Foco-.NET%20%7C%20C%23%20%7C%20MCP-512BD4?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Curated-2EA44F?style=flat-square)](.)

**Um guia curado para escolher MCPs, construir agentes e acelerar o desenvolvimento .NET com segurança.**

</div>

Lista pesquisada em **28/12/2026** de servidores MCP (Model Context Protocol) úteis para desenvolvimento com .NET, C#, ASP.NET Core, Azure, Microsoft 365, SQL Server, Roslyn, NuGet e ferramentas Microsoft.

> MCP é a sigla correta. “MPC” aparece com frequência como erro de digitação.

<details>
<summary><strong>Sumário</strong></summary>

- [Resumo rápido](#resumo-rápido)
- [Servidores oficiais da Microsoft](#1-servidores-oficiais-da-microsoft)
- [SDK e bibliotecas C#](#2-sdk-e-bibliotecas-para-construir-mcps-em-c)
- [Código .NET/C# com Roslyn](#3-mcps-para-entender-e-editar-código-netc)
- [NuGet e APIs](#4-nuget-documentação-net-e-apis)
- [Azure DevOps e CI/CD](#5-azure-devops-cicd-e-build)
- [Bancos de dados e mensageria](#6-bancos-de-dados-dados-e-mensageria)
- [Web, desktop e Office](#7-web-desktop-office-e-testes)
- [Produtividade diária](#para-produtividade-diária)
- [Segurança e operação](#10-segurança-e-operação)
- [Skills de design patterns](#12-skills-de-design-patterns)

</details>

## Resumo rápido

| Necessidade | Recomendação inicial |
|---|---|
| Documentação Microsoft atualizada | **Microsoft Learn MCP** |
| Operações em Azure | **Azure MCP Server** |
| Repositórios, pipelines e work items do Azure DevOps | **Azure DevOps MCP** |
| Desenvolvimento de servidores MCP em C# | **C# SDK oficial** |
| Entender uma solução .NET com semântica Roslyn | **Roslyn Codelens MCP** ou **Roslyn-Backed MCP** |
| Consultar metadados de pacotes NuGet | **NuGetMcpServer** ou **NugetMcpCli** |
| Testes de navegador | **Playwright MCP** |
| SQL Server | **MCP SQL Server** ou um servidor read-only especializado |
| RabbitMQ e MassTransit | **RabbitMQ MCP** ou **RabbitMQ MassTransit MCP** |
| GitHub, issues e pull requests | **GitHub MCP Server** |
| Build/test .NET mais rápidos para agentes | **Fuse** |
| Gerenciar vários MCPs em containers | **Docker MCP Toolkit** |
| Aprender MCP com exemplos em .NET | **mcp-dotnet-samples** |

## Legenda

- **Oficial Microsoft**: repositório ou serviço mantido pela Microsoft.
- **Oficial MCP/SDK**: projeto mantido pela organização Model Context Protocol, em colaboração com Microsoft.
- **Comunidade**: projeto de terceiros; validar licença, manutenção, segurança e uso de dados antes de instalar.
- **Local**: normalmente executado por stdio no seu computador.
- **Remoto**: endpoint HTTP acessível por clientes MCP.
- **Leitura**: operações predominantemente read-only.
- **Escrita**: pode alterar recursos; exige revisão de permissões e aprovação humana.

---

# 1. Servidores oficiais da Microsoft

## 1.1 Documentação e conhecimento

### Microsoft Learn MCP Server

- **Tipo:** oficial Microsoft, remoto HTTP
- **Link:** [MicrosoftDocs/mcp](https://github.com/MicrosoftDocs/mcp)
- **Endpoint:** `https://learn.microsoft.com/api/mcp`
- **Uso:** pesquisa de documentação Microsoft, exemplos e APIs atualizados; reduz respostas baseadas em conhecimento desatualizado.
- **Por que usar no ecossistema .NET:** é o ponto de partida para validar APIs .NET, ASP.NET Core, Azure SDK, Entity Framework, MAUI, WPF, WinForms, Semantic Kernel e Microsoft Agent Framework.
- **Configuração padrão:**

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

> O endpoint é destinado a clientes MCP compatíveis com Streamable HTTP. Não é necessário usar uma chave de API para o endpoint público.

## 1.2 Azure e infraestrutura

### Azure MCP Server

- **Tipo:** oficial Microsoft, local ou remoto, escrita com aprovação
- **Link:** [microsoft/mcp — Azure.Mcp.Server](https://github.com/microsoft/mcp/tree/main/servers/Azure.Mcp.Server)
- **Documentação:** [Azure MCP Server no Microsoft Learn](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/)
- **Uso:** consultar e administrar recursos Azure, executar operações do Azure CLI/Developer CLI e trabalhar com serviços como Cosmos DB, AI Search, Key Vault, Monitor, Redis, App Configuration e RBAC.
- **Uso em .NET:** há guia específico para criar um cliente .NET com `ModelContextProtocol`, `Microsoft.Extensions.AI`, Azure Identity e Azure OpenAI.
- **Pacotes:** NuGet `Azure.Mcp`, npm `@azure/mcp` e PyPI `msmcp-azure`.
- **Autenticação:** Microsoft Entra ID, Azure Identity e permissões RBAC.

### Azure Skills

- **Tipo:** oficial Microsoft, plugin de skills e configurações MCP
- **Link:** [microsoft/azure-skills](https://github.com/microsoft/azure-skills)
- **Uso:** fornece instruções, guardrails e workflows para agentes usarem o Azure MCP Server com mais segurança e consistência.
- **Observação:** instalar o Azure MCP Server não instala automaticamente as skills.

### Azure DevOps MCP

- **Tipo:** oficial Microsoft, local, escrita com aprovação
- **Link:** [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp)
- **Uso:** work items, boards, repositórios, pull requests, pipelines, testes e wiki do Azure DevOps.
- **Uso em .NET:** útil para agentes que ajudam em planejamento, code review, CI/CD e troubleshooting de builds.

### Microsoft Fabric MCP

- **Tipo:** oficial Microsoft, local
- **Link:** [microsoft/mcp — Fabric.Mcp.Server](https://github.com/microsoft/mcp/tree/main/servers/Fabric.Mcp.Server)
- **Uso:** integração com Microsoft Fabric e dados de analytics.

### Fabric Real-Time Intelligence MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/fabric-rti-mcp](https://github.com/microsoft/fabric-rti-mcp)
- **Uso:** Eventhouse, Azure Data Explorer e serviços de Real-Time Intelligence.

### Power BI Modeling MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/powerbi-modeling-mcp](https://github.com/microsoft/powerbi-modeling-mcp)
- **Uso:** modelagem semântica do Power BI por agentes.

### Azure DocumentDB MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/documentdb-mcp](https://github.com/microsoft/documentdb-mcp)
- **Uso:** acesso a Azure DocumentDB e bancos compatíveis com DocumentDB/MongoDB.

### Azure Speech MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/azure-speech-mcp-server](https://github.com/microsoft/azure-speech-mcp-server)
- **Uso:** fala para texto, texto para fala e capacidades Speech.

### Microsoft Dev Box MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/devbox-mcp-server](https://github.com/microsoft/devbox-mcp-server)
- **Uso:** integração de agentes com Microsoft Dev Box.

## 1.3 Microsoft 365, produtividade e dados

### Work IQ MCP

- **Tipo:** oficial Microsoft, MCP + CLI
- **Link:** [microsoft/work-iq](https://github.com/microsoft/work-iq)
- **Uso:** acessar Work IQ e informações de trabalho com ferramentas MCP.

### SharePoint Embedded MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/SharePoint-Embedded-MCP-Server](https://github.com/microsoft/SharePoint-Embedded-MCP-Server)
- **Uso:** operações sobre o serviço SharePoint Embedded.

### Dataverse MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/Dataverse-MCP](https://github.com/microsoft/Dataverse-MCP)
- **Uso:** acesso a ambientes Dataverse por agentes.

### Microsoft Teams MCP

- **Tipo:** oficial Microsoft, exemplo de servidor
- **Link:** [microsoft/IF-MCP-Server-for-Microsoft-Teams](https://github.com/microsoft/IF-MCP-Server-for-Microsoft-Teams)
- **Uso:** demonstra servidor MCP integrado a um bot do Microsoft Teams.

### Visio Desktop MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/Visio-Desktop-MCP-Server](https://github.com/microsoft/Visio-Desktop-MCP-Server)
- **Uso:** automação e consulta do Visio Desktop por agentes.

### Microsoft Clarity MCP

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/clarity-mcp-server](https://github.com/microsoft/clarity-mcp-server)
- **Uso:** consultar dados de analytics do Microsoft Clarity.

## 1.4 Desenvolvimento, navegador e infraestrutura MCP

### Playwright MCP

- **Tipo:** oficial Microsoft, local
- **Link:** [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- **Uso:** navegar, inspecionar, testar e automatizar aplicações web com Playwright.
- **Uso em .NET:** útil para agentes que criam ou depuram testes E2E de aplicações ASP.NET Core, Blazor e aplicações web.

### GitHub MCP Server

- **Tipo:** oficial GitHub/Microsoft, remoto ou local
- **Link:** [github/github-mcp-server](https://github.com/github/github-mcp-server)
- **Uso:** consultar repositórios, issues, pull requests, code search, Actions e arquivos diretamente por agentes.
- **Uso em .NET:** acelerar code review, investigação de falhas de CI, triagem de issues e consulta de código sem sair do ambiente de desenvolvimento.
- **Segurança:** use o mínimo de scopes OAuth/PAT e aprovações humanas para ações mutativas.

### Docker MCP Toolkit

- **Tipo:** oficial Docker, infraestrutura
- **Link:** [Docker MCP Catalog and Toolkit](https://docs.docker.com/ai/mcp-catalog-and-toolkit/)
- **Uso:** organizar servidores MCP em profiles, executar servidores containerizados e conectar vários clientes a um gateway.
- **Uso em .NET:** padronizar ferramentas MCP de GitHub, Playwright, bancos e APIs por projeto, reduzindo instalações locais e conflitos de dependências.
- **Observação:** o catálogo oferece servidores verificados e versionados; recursos avançados de governance/gateway podem depender do plano ou de convite.

### Microsoft MCP Catalog

- **Tipo:** catálogo oficial Microsoft
- **Link:** [microsoft/mcp](https://github.com/microsoft/mcp)
- **Uso:** catálogo e implementação de servidores Microsoft, incluindo Azure e Fabric.

### MCP Gateway

- **Tipo:** oficial Microsoft, infraestrutura
- **Link:** [microsoft/mcp-gateway](https://github.com/microsoft/mcp-gateway)
- **Uso:** proxy reverso e gerenciamento de servidores MCP com roteamento stateful em Kubernetes.
- **Quando usar:** implantação compartilhada de servidores MCP em ambientes corporativos; não é um servidor de domínio.

### MCP Server Registry

- **Tipo:** oficial Microsoft, registry
- **Link:** [microsoft/mcp-server-registry](https://github.com/microsoft/mcp-server-registry)
- **Uso:** manifestos para onboarding de servidores MCP hospedados no Azure Connector Namespace.

### Microsoft MCP Samples for .NET

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/mcp-dotnet-samples](https://github.com/microsoft/mcp-dotnet-samples)
- **Uso:** exemplos completos de criação e consumo de servidores/clients MCP com .NET.

### MCP on Windows Samples

- **Tipo:** oficial Microsoft
- **Link:** [microsoft/mcp-on-windows-samples](https://github.com/microsoft/mcp-on-windows-samples)
- **Uso:** exemplos de servidores MCP no Windows.

### MCP for Beginners

- **Tipo:** oficial Microsoft, curso
- **Link:** [microsoft/mcp-for-beginners](https://github.com/microsoft/mcp-for-beginners)
- **Uso:** curso prático sobre MCP com exemplos em .NET/C#, Java, TypeScript, JavaScript, Rust e Python.

---

# 2. SDK e bibliotecas para construir MCPs em C#

## C# SDK oficial do MCP

- **Tipo:** oficial MCP, mantido em colaboração com Microsoft
- **Link:** [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk)
- **Documentação:** [API C# do SDK](https://csharp.sdk.modelcontextprotocol.io/)
- **Uso:** implementar clientes e servidores MCP em .NET; inclui pacotes para servidor, cliente e funcionalidades de baixo nível.
- **Pacotes principais:** `ModelContextProtocol`, `ModelContextProtocol.Core` e `ModelContextProtocol.AspNetCore`.
- **Recomendação:** usar este SDK como base para novos servidores em C#.

## MCPSharp

- **Tipo:** comunidade
- **Link:** [afrise/MCPSharp](https://github.com/afrise/MCPSharp)
- **Uso:** biblioteca .NET para criar servidores e clientes MCP.

## Microsoft.Extensions.AI + Semantic Kernel

- **Tipo:** integração oficial Microsoft e exemplos comunitários
- **Links:** [Microsoft.Extensions.AI](https://learn.microsoft.com/en-us/dotnet/ai/microsoft-extensions-ai) e [LiteObject/mcp-with-semantic-kernel](https://github.com/LiteObject/mcp-with-semantic-kernel)
- **Uso:** transformar ferramentas MCP em funções disponíveis para `IChatClient`, Semantic Kernel e agentes .NET.

## Microsoft Agent Framework

- **Tipo:** integração Microsoft + exemplo comunitário
- **Link:** [ppiova/AgentFX-MCP-MicrosoftLearn](https://github.com/ppiova/AgentFX-MCP-MicrosoftLearn)
- **Uso:** integrar o Microsoft Learn MCP Server ao Microsoft Agent Framework em C#.

---

# 3. MCPs para entender e editar código .NET/C#

## Roslyn Codelens MCP

- **Tipo:** comunidade
- **Link:** [MarcelRoozekrans/roslyn-codelens-mcp](https://github.com/MarcelRoozekrans/roslyn-codelens-mcp)
- **Uso:** navegação semântica, call graphs, diagnósticos, code fixes, refatoração, auditoria de qualidade, testes, DI e inspeção de assemblies.
- **Melhor para:** soluções grandes em que grep e leitura de arquivos inteiros consumem muito contexto.

## Roslyn-Backed MCP

- **Tipo:** comunidade
- **Link:** [sight-picture/Roslyn-Backed-MCP](https://github.com/sight-picture/Roslyn-Backed-MCP)
- **Uso:** análise semântica, navegação, diagnósticos, refatoração e seleção de testes com Roslyn/MSBuildWorkspace.
- **Distribuição:** repositório e pacote .NET Tool.

## SharpTools MCP

- **Tipo:** comunidade
- **Link:** [kooshi/SharpToolsMCP](https://github.com/kooshi/SharpToolsMCP)
- **Uso:** conjunto de ferramentas para analisar e modificar soluções C# com contexto Roslyn.

## RoslynMcpServer

- **Tipo:** comunidade
- **Link:** [JoshuaRamirez/RoslynMcpServer](https://github.com/JoshuaRamirez/RoslynMcpServer)
- **Uso:** operações de refatoração C# baseadas em Roslyn.

## C# Language MCP

- **Tipo:** comunidade
- **Link:** [jgauffin/csharp-language-server](https://github.com/jgauffin/csharp-language-server)
- **Uso:** code intelligence Roslyn com navegação por símbolos, referências, implementações, diagnósticos, quality hotspots, métricas ISO 5055 e exploração de NuGet.
- **Uso em .NET:** reduz grep/leitura de arquivos inteiros e fornece respostas semânticas para soluções C#.
- **Requisitos:** .NET 10 SDK e configuração do servidor para apontar para a raiz da solução.

## DotNetLens MCP

- **Tipo:** comunidade
- **Link:** [mdziadowiec/DotNetLensMCP](https://github.com/mdziadowiec/DotNetLensMCP)
- **Uso:** navegação, análise semântica, refatoração e geração de código para C# e VB.NET.

## CSharp Analyser MCP

- **Tipo:** comunidade
- **Link:** [undy-mosq/CSharpAnalyserMcp](https://github.com/undy-mosq/CSharpAnalyserMcp)
- **Uso:** leitura read-only de solução C#, tipos, XML docs, assinaturas e corpos de métodos.

## dotnet-context-mcp

- **Tipo:** comunidade
- **Link:** [sayinbrahim/dotnet-context-mcp](https://github.com/sayinbrahim/dotnet-context-mcp)
- **Uso:** análise de solução .NET por Roslyn e contexto para agentes.

> Para código .NET, prefira servidores que usem Roslyn/MSBuildWorkspace em vez de soluções baseadas apenas em texto. Isso melhora referências, tipos, generics, interfaces, partial classes e diagnósticos.

---

# 4. NuGet, documentação .NET e APIs

## NuGetMcpServer

- **Tipo:** comunidade
- **Link:** [DimonSmart/NugetMcpServer](https://github.com/DimonSmart/NugetMcpServer)
- **Uso:** consultar metadados reais da API NuGet para reduzir alucinações de nomes e versões.

## NugetMcpCli

- **Tipo:** comunidade
- **Link:** [kristoffer-tungland/NugetMcpCli](https://github.com/kristoffer-tungland/NugetMcpCli)
- **Uso:** CLI e servidor MCP para tipos, métodos, propriedades, parâmetros e XML docs de pacotes NuGet locais.

## Nuget Assembly MCP

- **Tipo:** comunidade
- **Link:** [khalidabuhakmeh/NugetAssemblyMcp](https://github.com/khalidabuhakmeh/NugetAssemblyMcp)
- **Uso:** inspeção de assemblies e pacotes NuGet.

## NuGet Docs MCP

- **Tipo:** comunidade
- **Link:** [AdamTovatt/nuget-docs-mcp](https://github.com/AdamTovatt/nuget-docs-mcp)
- **Uso:** localizar documentação de pacotes instalados localmente.

## NuGet Package Server

- **Tipo:** comunidade
- **Link:** [roboz0r/nuget-package-server](https://github.com/roboz0r/nuget-package-server)
- **Uso:** consultar informações de tipos em pacotes NuGet.

## dotnet-docs-mcp

- **Tipo:** comunidade
- **Link:** [danespinosa/dotnet-docs-mcp](https://github.com/danespinosa/dotnet-docs-mcp)
- **Uso:** servidor read-only para Microsoft Learn, metadados NuGet e informações do SDK local.

## MCPify

- **Tipo:** comunidade
- **Link:** [abdebek/MCPify](https://github.com/abdebek/MCPify)
- **Uso:** carregar especificações OpenAPI/Swagger em runtime e expor operações como ferramentas MCP.
- **Uso em .NET:** útil para APIs ASP.NET Core que publicam Swagger/OpenAPI.

---

# 5. Azure DevOps, CI/CD e build

## Azure DevOps MCP (oficial)

- [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp)

## Azure DevOps MCP em C#

- **Tipo:** comunidade
- **Link:** [StefH/mcpserver.azuredevops](https://github.com/StefH/mcpserver.azuredevops)
- **Uso:** servidor MCP como .NET Tool para acessar Azure DevOps.

## Azure DevOps MCP com Entra ID

- **Tipo:** comunidade
- **Link:** [heluxenhofer/mcp-server-azure-devops](https://github.com/heluxenhofer/mcp-server-azure-devops)
- **Uso:** integração com Azure DevOps usando Microsoft Entra ID.

## Azure DevOps Skills

- **Tipo:** oficial Microsoft, skills para agentes
- **Link:** [microsoft/azure-devops-skills](https://github.com/microsoft/azure-devops-skills)
- **Uso:** workflows repetíveis para backlog, work items, iterations, builds, pipelines e alertas de segurança.
- **Uso em .NET:** combina com o Azure DevOps MCP para transformar solicitações naturais em operações consistentes e auditáveis.

## Azure DevOps Server MCP on-premises

- **Tipo:** comunidade
- **Link:** [eXoz00rd/AzureMCP](https://github.com/eXoz00rd/AzureMCP)
- **Uso:** Azure DevOps Server on-premises, .NET 10, SDK oficial MCP e PAT.

## Fuse

- **Tipo:** comunidade
- **Link:** [Litenova-Solutions/Fuse](https://github.com/Litenova-Solutions/Fuse)
- **Uso:** manter solução, grafo de símbolos e assets aquecidos; executar builds, type checks, linters e testes afetados com menos cold start.
- **Uso em .NET:** especialmente útil quando agentes fazem várias alterações e verificações seguidas; evita rebuilds completos e reduz contexto com erros novos desde `HEAD`.

## Helix MCP

- **Tipo:** comunidade
- **Link:** [lewing/helix.mcp](https://github.com/lewing/helix.mcp)
- **Uso:** investigar falhas de CI no Helix e Azure DevOps.

## BenchmarkRunner MCP

- **Tipo:** comunidade
- **Link:** [alexbel83/Mcp.BenchmarkRunner](https://github.com/alexbel83/Mcp.BenchmarkRunner)
- **Uso:** executar BenchmarkDotNet sob demanda e devolver resultados e artefatos.

---

# 6. Bancos de dados, dados e mensageria

## MSSQL MCP

- **Tipo:** comunidade
- **Link:** [Aaronontheweb/mssql-mcp](https://github.com/Aaronontheweb/mssql-mcp)
- **Uso:** implementação C# para integração LLM com SQL Server.

## MSSQL MCP .NET 11

- **Tipo:** comunidade
- **Link:** [codegiveness/mssql-mcp](https://github.com/codegiveness/mssql-mcp)
- **Uso:** listar bancos, inspecionar schemas, executar SQL read-only com validação AST, planos de execução e health checks.

## MSSQL Read-only MCP

- **Tipo:** comunidade
- **Link:** [oguzhanpisgin/mssql-readonly-mcp](https://github.com/oguzhanpisgin/mssql-readonly-mcp)
- **Uso:** acesso read-only a SQL Server on-premises com gate SELECT, validação de permissões e audit log encadeado.

## Azure DocumentDB MCP (oficial)

- [microsoft/documentdb-mcp](https://github.com/microsoft/documentdb-mcp)

## RabbitMQ MCP

- **Tipo:** comunidade, local, HTTP Management API
- **Link:** [amazon-mq/mcp-server-rabbitmq](https://github.com/amazon-mq/mcp-server-rabbitmq)
- **Uso:** gerenciar brokers RabbitMQ por linguagem natural: conexões, filas, exchanges, health checks, observabilidade e migração blue-green.
- **Segurança:** ferramentas mutativas ficam desativadas por padrão; habilite `--allow-mutative-tools` somente quando necessário.
- **Uso em .NET:** útil para diagnosticar ambientes RabbitMQ usados por aplicações .NET, inclusive serviços hospedados em Amazon MQ.

## RabbitMQ MassTransit MCP

- **Tipo:** comunidade, local, especializado em .NET
- **Link:** [StevePic95/rabbitmq-masstransit-mcp](https://github.com/StevePic95/rabbitmq-masstransit-mcp)
- **Uso:** analisar filas `_error` e `_skipped`, interpretar falhas MassTransit, consultar envelopes, stack traces e republicar mensagens.
- **Segurança:** operações read-only estão disponíveis por padrão; purge, delete, publish e republish exigem `ALLOW_MUTATIVE_TOOLS=true`.
- **Quando usar:** troubleshooting de microsserviços .NET que usam MassTransit, especialmente para investigar dead-letter/error queues.

---

# 7. Web, desktop, Office e testes

## Playwright MCP (oficial)

- [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

## Motus

- **Tipo:** comunidade
- **Link:** [DataficationSDK/Motus](https://github.com/DataficationSDK/Motus)
- **Uso:** automação de navegador e testes em .NET, com Chromium/Firefox e servidor MCP.

## MCP Server for IIS

- **Tipo:** comunidade
- **Link:** [dotnet-demos/mcp-server-iis](https://github.com/dotnet-demos/mcp-server-iis)
- **Uso:** gerenciar IIS por MCP.

## Excel MCP

- **Tipo:** comunidade
- **Link:** [sbroenne/mcp-server-excel](https://github.com/sbroenne/mcp-server-excel)
- **Uso:** criar e manipular planilhas, Power Query, DAX, VBA, tabelas dinâmicas e gráficos.

## PowerPoint MCP

- **Tipo:** comunidade
- **Link:** [sbroenne/mcp-server-powerpoint](https://github.com/sbroenne/mcp-server-powerpoint)
- **Uso:** criar e editar apresentações, formas, tabelas, gráficos e animações.

## OfficeAgent.NET

- **Tipo:** comunidade
- **Link:** [ilia-sokolov/OfficeAgent.NET](https://github.com/ilia-sokolov/OfficeAgent.NET)
- **Uso:** biblioteca .NET e servidor MCP para Word, PowerPoint e Excel.

---

# 8. MCPs especializados para o ecossistema .NET

## MemoryLens MCP

- **Tipo:** comunidade
- **Link:** [MarcelRoozekrans/memorylens-mcp](https://github.com/MarcelRoozekrans/memorylens-mcp)
- **Uso:** profiling de memória .NET com EventPipe e sugestões acionáveis por agentes.

## dnSpy MCP

- **Tipo:** comunidade
- **Link:** [freelyflyyy/dnSpy.MCP](https://github.com/freelyflyyy/dnSpy.MCP)
- **Uso:** descompilação e análise .NET com dnSpyEx.

## Perigon CLI

- **Tipo:** comunidade
- **Link:** [AterDev/Perigon.CLI](https://github.com/AterDev/Perigon.CLI)
- **Uso:** geração de backend ASP.NET Core/EF Core com suporte a CLI, Web UI e MCP.

## ABP MCP

- **Tipo:** comunidade
- **Link:** [tekthar/abp-mcp](https://github.com/tekthar/abp-mcp)
- **Uso:** gerar servidores MCP automaticamente a partir de aplicações ABP Framework.

# 9. Como escolher

## Para começar

1. Instale o **Microsoft Learn MCP**.
2. Adicione o **C# SDK oficial** ao seu projeto.
3. Use os **mcp-dotnet-samples** como referência.
4. Para uma solução existente, avalie um servidor Roslyn.

## Para Azure

1. Use o **Azure MCP Server**.
2. Adicione **Azure Skills** para guardrails e workflows.
3. Use **Azure DevOps MCP** para boards, repositórios e pipelines.

## Para qualidade de código

- **Roslyn Codelens MCP**: maior cobertura de análise e refatoração.
- **Roslyn-Backed MCP**: abordagem local-first com MSBuildWorkspace.
- **DotNetLens MCP**: análise C#/VB.NET.
- **CSharp Analyser MCP**: leitura segura e read-only.

## Para produtividade diária

- Use o **GitHub MCP Server** para issues, pull requests, code search e Actions.
- Use o **Docker MCP Toolkit** para profiles por projeto e servidores containerizados.
- Use o **C# Language MCP** para consultas semânticas de símbolos e diagnósticos.
- Use o **Fuse** para build/test incremental em ciclos frequentes de agentes.
- Use **Microsoft Skills** somente para domínios necessários; carregar todas as skills causa diluição de contexto.

## Para NuGet

- Use o **NuGetMcpServer** para metadados da API pública.
- Use o **NugetMcpCli** para assemblies e XML docs locais.
- Use o **NuGet Docs MCP** para documentação de pacotes instalados.

## Para bancos

- Prefira servidores read-only para investigação.
- Exija allowlists de schemas/tabelas e validação de SQL.
- Não exponha credenciais ou strings de conexão ao modelo.
- Use autenticação corporativa e RBAC quando disponível.

---

# 10. Segurança e operação

## Regras práticas

- **Comece read-only.** Só habilite escrita depois de medir risco.
- **Use aprovação humana** para deploy, drop/delete, envio de mensagens, publicação de pacotes e alterações em produção.
- **Não coloque secrets em `mcp.json`.** Use variáveis de ambiente, Secret Manager, Key Vault ou credenciais gerenciadas.
- **Limite ferramentas por projeto.** Não habilite todos os servidores e todas as ferramentas.
- **Revise a licença e a manutenção** de servidores comunitários.
- **Pin versões** em ambientes corporativos.
- **Audite comandos e parâmetros** antes de executar ações.
- **Separe ambientes** de desenvolvimento, homologação e produção.
- **Proteja endpoints remotos** com autenticação, autorização, TLS e rate limiting.

## Avaliação mínima antes de instalar

1. O projeto é mantido e possui releases recentes?
2. A licença permite o uso pretendido?
3. O servidor usa o SDK oficial de MCP?
4. Ele oferece transporte local e/ou remoto seguro?
5. Há modo read-only ou allowlists?
6. Quais permissões, credenciais e dados ele acessa?
7. Há logs, auditoria e tratamento explícito de erros?
8. A configuração pode ser reproduzida em CI/CD?

---

# 11. Exemplo de configuração VS Code

Exemplo de `.vscode/mcp.json` com Microsoft Learn e Azure MCP:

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

> O Azure MCP Server pode exigir autenticação no Microsoft Entra ID e permissões RBAC.

---

# 12. Skills de design patterns

As quatro skills abaixo foram copiadas de `C:\Users\joao.reis\.cursor\skills` para a pasta [`skills/`](skills/) deste repositório. Elas cobrem a seleção dos padrões Gang of Four, os padrões criacionais, estruturais e comportamentais, com orientação específica para C#/.NET.

- [Visão geral dos design patterns](skills/design-patterns-overview/SKILL.md)
  - [Catálogo resumido](skills/design-patterns-overview/catalog.md)
  - [Notas de C#/.NET](skills/design-patterns-overview/dotnet-notes.md)
- [Padrões criacionais](skills/design-patterns-creational/SKILL.md)
- [Padrões estruturais](skills/design-patterns-structural/SKILL.md)
- [Padrões comportamentais](skills/design-patterns-behavioral/SKILL.md)

## Microsoft Skills

- **Tipo:** oficial Microsoft, agent skills
- **Link:** [microsoft/skills](https://github.com/microsoft/skills)
- **Uso:** skills específicas para Azure SDK, Microsoft Foundry, MCP e agentes de código.
- **Recomendação:** instale apenas as skills necessárias ao projeto; o próprio repositório alerta contra carregar todas e causar context rot.

---

# 13. Fontes principais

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


## Nota sobre a pesquisa

Esta lista prioriza servidores diretamente relevantes para .NET/C# e o ecossistema Microsoft. Projetos comunitários mudam rapidamente; antes de usar em produção, valide a versão atual, licença, atividade do repositório, segurança, transporte, autenticação e requisitos de runtime.
