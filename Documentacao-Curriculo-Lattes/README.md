# 📚 Documentação do Currículo Lattes (Plataforma Lattes – CNPq)

> Documentação não oficial, produzida para fins acadêmicos, do sistema **Currículo Lattes**.
> Grupo: **Clara Mirian, Isabella Lobo, Jean Victor, Robert Goncalves, Ricardo Cosme** — Bacharelado em Sistemas de Informação, IFNMG – Campus Januária.

![Visão geral da arquitetura](assets/arquitetura.svg)

---

## 1. O que é

O **Currículo Lattes** é o banco de currículos de pesquisadores e estudantes brasileiros (ou que atuam no Brasil), mantido pelo **CNPq**. O preenchimento é feito pelo próprio usuário, e o currículo é a base de avaliação de bolsas, editais, concursos e programas de pós-graduação.

Cada currículo possui um **ID Lattes de 16 dígitos** e é acessível publicamente em `lattes.cnpq.br/<ID>`.

A **Plataforma Lattes** reúne, além do currículo:

| Módulo | Função |
|---|---|
| Currículo Lattes | Cadastro, edição e busca de currículos |
| Diretório de Instituições (DI) | Cadastro das instituições |
| Diretório de Grupos de Pesquisa (DGP) | Inventário dos grupos de pesquisa do país |
| Painel Lattes / Lattes Data | Indicadores e dados agregados |
| Extrator Lattes | Extração de dados por instituições, para integrar aos seus sistemas |

---

## 2. Como o sistema deveria funcionar

### 2.1 Fluxo geral

```mermaid
flowchart TD
    A[Usuário acessa lattes.cnpq.br] --> B{Já possui currículo?}
    B -- Não --> C[Cadastro: dados pessoais, contato, foto]
    B -- Sim --> D[Atualizar currículo]
    C --> E[ID Lattes de 16 dígitos gerado]
    D --> F[Login: CNPq ou Gov.br]
    E --> F
    F --> G[Edição por seções]
    G --> H[Salvar]
    H --> I[Currículo público para busca]
    I --> J[Exportação em XML]
    J --> K[Sistemas das instituições / Sucupira / ferramentas de análise]
```

### 2.2 Seções do currículo

```mermaid
mindmap
  root((Currículo Lattes))
    Dados Gerais
      Identificação
      Endereço
      Formação acadêmica
      Atuação profissional
      Áreas de atuação
      Idiomas
      Prêmios
    Projetos
      Pesquisa
      Extensão
      Desenvolvimento
    Produção Bibliográfica
      Artigos
      Livros e capítulos
      Trabalhos em eventos
    Produção Técnica
      Software
      Patentes
      Processos e produtos
    Outras produções
      Artística
      Bancas
      Orientações
```

### 2.3 Sequência: atualizar o currículo

```mermaid
sequenceDiagram
    actor U as Usuário
    participant W as Portal Lattes
    participant Auth as Autenticação (CNPq/Gov.br)
    participant DB as Base de currículos
    U->>W: Clica em "Atualizar currículo"
    W->>Auth: Redireciona para login
    Auth-->>W: Sessão autenticada
    W->>DB: Carrega currículo do usuário
    DB-->>W: Dados do currículo
    U->>W: Edita seção (ex.: artigo publicado)
    W->>DB: Grava alterações
    DB-->>W: Confirmação + data de atualização
    W-->>U: Currículo atualizado
```

### 2.4 Sequência: integração com ORCID

```mermaid
sequenceDiagram
    actor U as Usuário
    participant L as Lattes
    participant O as ORCID
    U->>L: Dados Gerais > Identificação > Outros identificadores
    U->>L: "Register or connect your ORCID iD"
    L->>O: Pede autorização (OAuth)
    O-->>U: Tela de consentimento
    U->>O: Autoriza
    O-->>L: ORCID iD (16 dígitos)
    L-->>U: ORCID vinculado ao currículo
```

### 2.5 Perfis de uso

```mermaid
flowchart LR
    P[Pesquisador/Estudante] -->|cadastra e atualiza| CV[(Currículo)]
    V[Visitante] -->|busca e consulta| CV
    I[Instituição] -->|Extrator Lattes| CV
    CV -->|XML| S[Sucupira / SIGs / ferramentas de análise]
```

---

## 3. Detalhes técnicos (o que é público)

> ⚠️ **Importante:** a Plataforma Lattes é um sistema **proprietário do CNPq e o código-fonte não é público**. Por isso não é possível inspecionar o código diretamente. Esta seção documenta apenas o que se observa publicamente (URLs, formatos de exportação, manuais oficiais e ferramentas da comunidade). Itens marcados como *hipótese* **não** são confirmados.

### 3.1 Banco de dados

- A tecnologia do banco **não é divulgada** pelo CNPq.
- O conjunto completo de currículos exportados em XML ultrapassa **200 GB** (segundo a documentação do pacote `getLattes`).
- *Hipótese:* a URL de login (`wwws.cnpq.br/cvlattesweb/pkg_login.prc_form`) tem o padrão `pkg_*.prc_*`, comum em aplicações construídas sobre procedures de banco de dados (estilo PL/SQL). É apenas um indício pelo nome, não uma confirmação.

### 3.2 Frameworks e front-end

- Não há documentação pública dos frameworks usados.
- O endereço `cvlattesweb` sugere uma aplicação web tradicional (renderização no servidor), mas isso é observação externa, não confirmação.

### 3.3 Autenticação

- Login tradicional por **CPF + senha** do CNPq.
- Mudança recente: as páginas de acesso do Currículo Lattes, DGP e Plataforma Carlos Chagas passaram a aceitar **login via Gov.br** e Rede CAFe, com unificação das contas pelo e-mail.

### 3.4 APIs e integrações

| Integração | Como funciona |
|---|---|
| **Exportação XML** | O currículo pode ser baixado em XML, formato usado por ferramentas externas |
| **Extrator Lattes** | Serviço oficial, regulamentado pela Resolução Normativa CNPq nº 01/2023; exige responsáveis legais, **IP fixo** e solução tecnológica própria da instituição |
| **ORCID** | Vínculo feito em Dados Gerais > Identificação > Outros identificadores |
| **Sucupira (CAPES)** | Programas importam dados que os pesquisadores lançaram no Lattes |
| **SIGs de universidades** | Importam o currículo para cálculos como escore de produtividade docente |
| **DGP** | Usa o mesmo login do Currículo Lattes |

### 3.5 Ferramentas da comunidade que consomem o XML

| Ferramenta | Linguagem | Uso |
|---|---|---|
| [getLattes](https://github.com/roneyfraga/getLattes) | R | Importa o XML e tabula dados (artigos, formação, bancas etc.) |
| LattesPlain | Python | Lê XML e planilhas para extrair dados |
| AnyLattes | Web | Lê o XML e classifica produção pelo Qualis CAPES |

### 3.6 Estrutura do XML (conceitual)

```mermaid
erDiagram
    CURRICULO ||--|| DADOS_GERAIS : possui
    CURRICULO ||--o{ PRODUCAO_BIBLIOGRAFICA : possui
    CURRICULO ||--o{ PRODUCAO_TECNICA : possui
    CURRICULO ||--o{ ORIENTACAO_BANCA : possui
    DADOS_GERAIS ||--o{ FORMACAO : tem
    DADOS_GERAIS ||--o{ ATUACAO_PROFISSIONAL : tem
    DADOS_GERAIS ||--o{ AREA_ATUACAO : tem
    PRODUCAO_BIBLIOGRAFICA ||--o{ ARTIGO : inclui
    PRODUCAO_BIBLIOGRAFICA ||--o{ LIVRO_CAPITULO : inclui
    PRODUCAO_BIBLIOGRAFICA ||--o{ TRABALHO_EVENTO : inclui
```

> Diagrama **conceitual**, derivado das funções de leitura do `getLattes` (`getDadosGerais`, `getArtigosPublicados`, `getAtuacoesProfissionais`, `getBancasMestrado` etc.). Não representa o esquema real do banco.

---

## 4. Apresentação (capturas de tela)

Adicione aqui as capturas feitas por você na pasta `assets/`:

| Tela | Imagem |
|---|---|
| Página inicial da Plataforma Lattes | `![Home](assets/01-home.png)` |
| Cadastro | `![Cadastro](assets/02-cadastro.png)` |
| Login (CNPq / Gov.br) | `![Login](assets/03-login.png)` |
| Edição do currículo | `![Edição](assets/04-edicao.png)` |
| Exportação XML | `![XML](assets/05-xml.png)` |

---

## 5. Limitações e melhorias sugeridas

- Ausência de **API pública** aberta: o acesso programático depende do Extrator (com IP fixo e formalização) ou da exportação XML manual.
- Ausência de **documentação técnica oficial** do formato e do modelo de dados.
- Preenchimento manual e duplicado em vários sistemas (Lattes, Sucupira, ORCID), com importações parciais.

---

## 6. Referências

- CNPq. *Manual de Preenchimento do Currículo Lattes*. gov.br/cnpq
- gov.br. *Extração de dados da Plataforma Lattes (Extrator Lattes)*.
- CNPq. *Manual do Usuário do Diretório dos Grupos de Pesquisa (DGP)*.
- Souza, R. F.; Sabino, W. *getLattes* (pacote R). github.com/roneyfraga/getLattes
- Cirilo, A. C. S. et al. *AnyLattes* (TCC, UFPA, 2023).
- Tecnoblog. *Lattes e outros sistemas adotam Gov.br no login*.
