# Codeflix · API de Administração do Catálogo de Vídeos (.NET)

Back-end da **administração do catálogo de uma plataforma de streaming**: categorias, gêneros, elenco e vídeos. Feito com **Clean Architecture, DDD e TDD** em C#/.NET, com **306 testes automatizados** nos níveis de unidade, integração e ponta a ponta.

![.NET](https://img.shields.io/badge/.NET-6-512BD4) ![C#](https://img.shields.io/badge/C%23-10-239120) ![EF Core](https://img.shields.io/badge/EF%20Core-6-512BD4) ![MySQL](https://img.shields.io/badge/MySQL-Docker-4479A1) ![Testes](https://img.shields.io/badge/testes-306-brightgreen)

> **Sobre este projeto.** Este serviço foi desenvolvido na formação **Full Cycle 3.0** (projeto prático Codeflix, módulo de back-end .NET), seguindo a implementação de referência do tutor [Wilson Neto](https://github.com/wilsonneto-dev). Veja os [Créditos](#créditos).

---

## Sumário

- [Onde ele entra: o sistema Codeflix](#onde-ele-entra-o-sistema-codeflix)
- [Arquitetura](#arquitetura)
- [Funcionalidades](#funcionalidades)
- [Destaques de engenharia](#destaques-de-engenharia)
- [Testes](#testes)
- [API](#api)
- [Como rodar](#como-rodar)
- [Tecnologias](#tecnologias)
- [Limitações conhecidas e próximos passos](#limitações-conhecidas-e-próximos-passos)
- [Autor](#autor) · [Créditos](#créditos)

---

## Onde ele entra: o sistema Codeflix

O Codeflix é uma plataforma de streaming desenhada como **microsserviços que conversam por mensagens**. Este repositório é o **back-end da administração do catálogo**. Os outros serviços são projetos separados e **não** fazem parte deste repositório.

```mermaid
flowchart LR
    admin["Front-end admin<br/>(React)"] -->|REST| catalog["API do catálogo<br/>(.NET — este repositório)"]
    catalog -->|upload| storage[("Storage de arquivos")]
    catalog -->|"evento: vídeo para codificar"| mq[["RabbitMQ"]]
    mq --> encoder["Encoder de vídeo<br/>(Go)"]
    encoder -->|"baixa / sobe MPEG-DASH"| storage
    encoder -->|"evento: codificado / falhou"| mq
    mq --> catalog
```

O catálogo já modela o ciclo de vida do vídeo para esse fluxo (`Pending → Processing → Completed`). Publicar e consumir os eventos está nos [próximos passos](#limitações-conhecidas-e-próximos-passos).

## Arquitetura

Quatro projetos de produção, com as dependências apontando **para dentro**:

```mermaid
flowchart TB
    api["Catalog.Api<br/>controllers · filtro de exceção · DI"] --> infra["Catalog.Infra.Data.EF<br/>DbContext · repositórios · Unit of Work"]
    api --> app
    infra --> app["Catalog.Application<br/>casos de uso (MediatR) · inputs/outputs"]
    infra --> domain
    app --> domain["Catalog.Domain<br/>agregados · validação · contratos de repositório"]
```

| Camada | Responsabilidade | Depende de |
|---|---|---|
| **Domain** | Agregados (`Category`, `Genre`, `CastMember`, `Video`), invariantes, value objects, interfaces de repositório | nada |
| **Application** | Uma pasta por caso de uso: input, handler e output; orquestração, relacionamentos, upload de arquivos | Domain, MediatR, FluentValidation |
| **Infra.Data.EF** | Mapeamentos do EF Core, repositórios, Unit of Work, migrations | Domain, Application |
| **Api** | Controllers finos, filtro global de exceção, JSON em snake_case, Swagger | todas |

Uma requisição segue: `Controller → IMediator.Send(input) → caso de uso → agregado → repositório → IUnitOfWork.Commit() → output → ApiResponse`.

## Funcionalidades

| Agregado | Domínio | Casos de uso | EF Core | API REST |
|---|:-:|:-:|:-:|:-:|
| Categoria | ✅ | ✅ criar, buscar, atualizar, excluir, listar | ✅ | ✅ |
| Gênero (com categorias) | ✅ | ✅ criar, buscar, atualizar, excluir, listar | ✅ | ✅ |
| Elenco (diretor/ator) | ✅ | ✅ criar, buscar, atualizar, excluir, listar | ✅ | ✅ |
| Vídeo (imagens, mídias, relacionamentos) | ✅ | ✅ criar, buscar, atualizar, excluir, listar, enviar mídias | ⏳ | ⏳ |

As listagens têm **paginação, busca textual e ordenação** (`page`, `per_page`, `search`, `sort`, `dir`).

## Destaques de engenharia

- **Entidades sempre válidas.** `Category` valida na criação e em toda mudança de estado; setters privados e métodos com intenção (`Activate`, `Deactivate`, `Update`).
- **Notification pattern para validações complexas.** `Video` reúne *todos* os erros de validação num `NotificationValidationHandler`, em vez de parar no primeiro.
- **Agregados se referenciam por ID.** `Genre` e `Video` guardam listas de IDs; o caso de uso confere se os IDs existem com **uma consulta por tipo de relação** e informa exatamente quais estão faltando.
- **Compensação nos uploads.** Banco e storage não compartilham transação, então `CreateVideo` e `UploadMedias` apagam os arquivos já enviados se um passo seguinte falhar, e relançam o erro.
- **Listagens sem N+1.** `ListGenres` e `ListVideos` juntam os IDs relacionados da página inteira e buscam os nomes numa consulta por tipo de relação.
- **Paginação estável.** A ordenação por nome usa o ID como desempate, então nenhum item se repete ou some entre páginas.
- **Contrato de API consistente.** JSON em snake_case, `{ data }` para um item e `{ meta, data }` para listas; erros em **Problem Details** a partir de um único filtro global de exceção (`404` não encontrado, `422` validação e relacionamento inválido).
- **Domínio sem detalhes de persistência.** Os mapeamentos do EF Core ficam em classes `IEntityTypeConfiguration`; o domínio não tem atributos de banco. A tabela de junção (`GenresCategories`) existe só na infraestrutura.

## Testes

| Nível | Testes | O que é real |
|---|---:|---|
| Unidade | 167 | domínio e casos de uso; dependências simuladas com Moq |
| Integração | 87 | repositórios e casos de uso com EF Core InMemory |
| Ponta a ponta | 52 | a API inteira (`WebApplicationFactory`) com MySQL em Docker |
| **Total** | **306** | |

Ferramentas: **xUnit**, **Moq**, **FluentAssertions**, **Bogus** (dados falsos em pt_BR), fixtures compartilhadas com `ICollectionFixture` e geradores de dados com `[Theory]` + `[MemberData]`. Escritos antes do código (vermelho → verde → refatora).

```bash
# unidade + integração
dotnet test tests/FC.Codeflix.Catalog.UnitTests
dotnet test tests/FC.Codeflix.Catalog.IntegrationTests

# ponta a ponta (sobe antes o MySQL na porta 33060)
docker compose -f tests/FC.Codeflix.Catalog.EndToEndTests/docker-compose.yml up -d
dotnet test tests/FC.Codeflix.Catalog.EndToEndTests
```

## API

| Recurso | Endpoints |
|---|---|
| Categorias | `POST /categories` · `GET /categories` · `GET /categories/{id}` · `PUT /categories/{id}` · `DELETE /categories/{id}` |
| Gêneros | `POST /genres` · `GET /genres` · `GET /genres/{id}` · `PUT /genres/{id}` · `DELETE /genres/{id}` |
| Elenco | `POST /castmembers` · `GET /castmembers` · `GET /castmembers/{id}` · `PUT /castmembers/{id}` · `DELETE /castmembers/{id}` |

Códigos de sucesso: `201` na criação, `200` na leitura e atualização, `204` na exclusão. O Swagger fica disponível no ambiente de desenvolvimento.

```http
GET /categories?page=1&per_page=15&search=doc&sort=name&dir=asc
```

```json
{
  "meta": { "current_page": 1, "per_page": 15, "total": 2 },
  "data": [
    { "id": "…", "name": "Documentário", "description": "…", "is_active": true, "created_at": "…" }
  ]
}
```

## Como rodar

Requisitos: **SDK do .NET 6** e **Docker**.

```bash
# 1. banco (MySQL na porta 3306)
docker compose up -d

# 2. API (configure a connection string CatalogDb no appsettings.Development.json)
dotnet run --project src/FC.Codeflix.Catalog.Api
```

## Tecnologias

| Área | Tecnologia |
|---|---|
| Plataforma | .NET 6, ASP.NET Core |
| Aplicação | MediatR 10, FluentValidation 10 |
| Dados | EF Core 6, provedor Pomelo para MySQL, MySQL em Docker |
| Documentação | Swashbuckle (Swagger / OpenAPI) |
| Testes | xUnit, Moq, FluentAssertions, Bogus, EF Core InMemory, Mvc.Testing |

## Limitações conhecidas e próximos passos

Documentados de propósito, como a evolução planejada do serviço:

- [ ] **Persistência e endpoints de vídeo**: mapeamento no EF Core, `VideoRepository`, implementação do storage e `VideosController`.
- [ ] **Mensageria com o encoder**: publicar “vídeo para codificar” e consumir o resultado do encoder para marcar a mídia como `Completed` ou `Error`.
- [ ] **Erros inesperados devem responder 500** (hoje o filtro global responde 422 para qualquer exceção não tratada).
- [ ] **Ligar os validators do FluentValidation** a um pipeline behavior do MediatR.
- [ ] **Validar o `Video` na atualização** (a criação já valida; a atualização não).
- [ ] **Apagar todos os arquivos ao excluir um vídeo** (as imagens também, não só mídia e trailer).
- [ ] **Migrations para todas as tabelas** (só a de categorias tem migration; os testes montam o banco com `EnsureCreated`).
- [ ] Implementar `GenreRepository.GetIdsListByIds` e `GetListByIds` (usados pelos casos de uso de vídeo, hoje exercitados só com mocks).
- [ ] Usar `DateTime.UtcNow` no `CreatedAt`.
- [ ] Atualizar para uma versão LTS atual do .NET.

## Autor

**Yago Gabriel França Oliveira** — Desenvolvedor Backend Sênior (.NET · DevOps · IA e Automação)
[LinkedIn](https://linkedin.com/in/yagofranca) · [GitHub](https://github.com/yagogabrielfso)

## Créditos

Projeto da formação **Full Cycle 3.0** ([Full Cycle](https://fullcycle.com.br)). A implementação de referência deste módulo foi criada pelo tutor da formação, **[Wilson Neto](https://github.com/wilsonneto-dev)**.
