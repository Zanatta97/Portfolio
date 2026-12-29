[Português](README.md) | **English**

# Samuel Zanatta

.NET back-end developer with a background in tier 3 technical support. I build tools for problems I ran into there.
I currently work as a Senior Technical Support Analyst (tier 3) and am looking for a software development role.

[Website and résumé](https://zanatta97.github.io/en/) | [LinkedIn](https://www.linkedin.com/in/samuelzanatta/) | [sa.zanatta@hotmail.com](mailto:sa.zanatta@hotmail.com)

## Featured projects

### Controle Financeiro

A multi-user web app for personal finance, with workspaces that can be shared.

- **Problem:** managing personal, family and business finances in one system without mixing the data.
- **Solution:** data is kept separate for each workspace. When the user switches workspaces, the API issues a new JWT with the chosen workspace embedded in it.
- **Stack:** .NET 10, ASP.NET Core, EF Core and SQL Server on the back end; React 19 and TypeScript on the front end.
- **Status:** live, hosted on Azure, with automated tests on the back end.
- **How it was built:** I wrote the back end by hand; the front end was built with help from Claude Code.

[Open the app](https://delightful-glacier-09fe1b210.7.azurestaticapps.net/) | [Source code](https://github.com/Zanatta97/ControleFinanceiro)

### Fullset

A workout app for setting up routines, logging every set and tracking progress. The repositories are named ProjetoAcademia.

- **Problem:** at the gym, people need to follow a routine, log their sets and time their rest on the spot and, later, see whether they are making progress.
- **Solution:** an app with a local SQLite database, a rest timer and progress screens, and a Clean Architecture API with user accounts.
- **Stack:** .NET 10, ASP.NET Core, EF Core and SQL Server/Azure SQL for the API; React Native, Expo and TypeScript for the app.
- **Status:** in development. The API has unit and integration tests and deploys to Azure through GitHub Actions.

[API source code](https://github.com/Zanatta97/ProjetoAcademiaAPI) | [App source code](https://github.com/Zanatta97/ProjetoAcademiaFront)

## Other projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| [ValidadorScript](https://github.com/Zanatta97/ValidadorScript) | Desktop app for validating Oracle and SQL Server database scripts | C#, WinForms | In development: it already reads and checks the connection file; script validation itself is not ready yet |
| [Analyst Goals API](https://github.com/Zanatta97/ApiMetasAnalistas) | REST API for support analysts' goals | .NET 10 | Study project |
| [Jira extension](https://github.com/Zanatta97/jira-extension-linx-automotive) | Chrome extension that makes it faster for support colleagues to find issues | JavaScript | Internal tool |

## Older studies

The folders in this repository hold exercises and learning projects. They show how I got here, not my current coding standard. Some of them point to separate repositories.

| Folder | Contents |
|---|---|
| `Android` | Java apps from when I was learning Android for my technical course final project |
| `C` | Programming logic exercises from college |
| `CSharp` | Shortcuts to C# repositories, such as `TreinamentoHelp` (console, OOP) and `VendasApi` (proof of concept for a sales API) |
| `Linx` | Small support tools, such as a random picker of cases to review, in C and in JavaScript |
| `Outros` | A color palette in CSS and SCSS |
| `PHP` | Database exercises, APIs for the Android apps and a restaurant website |
| `React` | Exercises from a React course and the front end of a study project |
| `Tecnico Sinodal` | Coursework from my technical diploma in IT, in PHP and Delphi |
| `Utils` | Notes on Git commands |
