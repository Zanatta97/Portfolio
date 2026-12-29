**Português** | [English](README.en.md)

# Samuel Zanatta

Desenvolvedor back-end .NET, vindo do suporte técnico N3. Crio ferramentas para problemas que vivi no suporte.
Hoje sou Analista de Suporte Técnico Sênior (N3) e busco atuar com desenvolvimento.

[Site e currículo](https://zanatta97.github.io/) | [LinkedIn](https://www.linkedin.com/in/samuelzanatta/) | [sa.zanatta@hotmail.com](mailto:sa.zanatta@hotmail.com)

## Projetos em destaque

### Controle Financeiro

Sistema web de finanças pessoais com vários usuários e ambientes que podem ser compartilhados.

- **Problema:** controlar finanças pessoais, da família e de uma empresa no mesmo sistema, sem misturar os dados.
- **Solução:** os dados ficam separados por ambiente. Ao trocar de ambiente, a API emite um novo JWT com o ambiente escolhido embutido.
- **Stack:** .NET 10, ASP.NET Core, EF Core e SQL Server no back-end; React 19 e TypeScript no front-end.
- **Situação:** no ar, hospedado no Azure e com testes automatizados no back-end.
- **Como foi feito:** desenvolvi o back-end manualmente; o front-end foi construído com auxílio do Claude Code.

[Abrir o sistema](https://delightful-glacier-09fe1b210.7.azurestaticapps.net/) | [Código](https://github.com/Zanatta97/ControleFinanceiro)

### Fullset

Aplicativo de treino para cadastrar fichas, registrar cada série e acompanhar o progresso. Os repositórios usam o nome ProjetoAcademia.

- **Problema:** quem treina precisa seguir a ficha, registrar as séries e controlar o descanso na hora e, depois, ver se está progredindo.
- **Solução:** um app com banco SQLite local, timer de descanso e telas de progresso, e uma API em Clean Architecture com contas de usuário.
- **Stack:** .NET 11, ASP.NET Core, EF Core e SQL Server/Azure SQL na API; React Native, Expo e TypeScript no app.
- **Situação:** em desenvolvimento. A API tem testes de unidade e de integração e deploy no Azure por GitHub Actions.

[Código da API](https://github.com/Zanatta97/ProjetoAcademiaAPI) | [Código do app](https://github.com/Zanatta97/ProjetoAcademiaFront)

## Outros projetos

| Projeto | O que é | Stack | Situação |
|---|---|---|---|
| [ValidadorScript](https://github.com/Zanatta97/ValidadorScript) | Aplicativo desktop para validar scripts de banco Oracle e SQL Server | C#, WinForms | Em desenvolvimento: já lê e confere o arquivo de conexão; a validação do script ainda não está pronta |
| [API de Metas de Analistas](https://github.com/Zanatta97/ApiMetasAnalistas) | API REST para metas de analistas de suporte | .NET 10 | Projeto de estudo |
| [Extensão Jira](https://github.com/Zanatta97/jira-extension-linx-automotive) | Extensão do Chrome que agiliza a busca de issues para colegas do suporte | JavaScript | Ferramenta de uso interno |

## Estudos antigos

As pastas deste repositório guardam exercícios e projetos de aprendizado. Elas mostram o caminho até aqui, não o meu padrão atual de código. Algumas apontam para repositórios próprios.

| Pasta | Conteúdo |
|---|---|
| `Android` | Aplicativos em Java, de quando aprendi Android para o TCC do curso técnico |
| `C` | Exercícios de lógica de programação da faculdade |
| `CSharp` | Atalhos para repositórios em C#, como `TreinamentoHelp` (console, POO) e `VendasApi` (prova de conceito de API de vendas) |
| `Linx` | Pequenas ferramentas para o suporte, como um sorteador de casos para revisão, em C e em JavaScript |
| `Outros` | Uma paleta de cores em CSS e SCSS |
| `PHP` | Exercícios de banco de dados, APIs para os aplicativos Android e um site de restaurante |
| `React` | Exercícios de um curso de React e o front-end de um projeto de estudo |
| `Tecnico Sinodal` | Trabalhos do curso Técnico em Informática, em PHP e Delphi |
| `Utils` | Anotações de comandos do Git |
