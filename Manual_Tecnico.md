# 🔧 Manual Técnico - Sistema Organizador de Livros PDF

## Visão Geral

Este documento descreve a arquitetura, estrutura de banco de dados e detalhes de implementação do Sistema Organizador de Livros PDF.

---

## 1. Arquitetura do Sistema

O sistema segue a **Clean Architecture** com separação em camadas:

```mermaid
graph TB
    UI[jft.livros.organizadorapp<br/>Windows Forms] --> APP[jft.livros.aplicativo<br/>Serviços/Regras de Negócio]
    APP --> CORE[jft.livros.core<br/>Entidades/Interfaces]
    APP --> INFRA[jft.livros.infra<br/>Repositórios/PDF]
    INFRA --> CORE
```

### Projetos da Solution

| Projeto | Descrição | Framework |
|:--------|:----------|:----------|
| `jft.livros.core` | Entidades e interfaces | .NET Framework 4.8 |
| `jft.livros.aplicativo` | Serviços e regras de negócio | .NET Framework 4.8 |
| `jft.livros.infra` | Repositórios e extração PDF | .NET Framework 4.8 |
| `jft.livros.organizadorapp` | Interface Windows Forms | .NET Framework 4.8 |

---

## 2. Estrutura de Pastas

```
jft.Livros/
├── jft.livros.core/
│   ├── Entidades/
│   │   ├── Arquivos.vb
│   │   ├── Autores.vb
│   │   └── Categorias.vb
│   └── Interfaces/
│       └── IArquivosRepository.vb
├── jft.livros.aplicativo/
│   └── Servicos/
│       ├── ArquivosServico.vb
│       └── OrganizadorServico.vb
├── jft.livros.infra/
│   ├── Pdf/
│   │   └── PdfMetadataExtrator.vb
│   └── Repositorios/
│       └── ArquivosRepository.vb
└── jft.livros.organizadorapp/
    ├── FrmOrganizar.vb
    └── mdiPrincipal.vb
```

---

## 3. Banco de Dados

O sistema utiliza **SQLite** como banco de dados local.

### 3.1 Tabela: `arquivos`

Armazena os dados dos PDFs catalogados.

| Coluna | Tipo | Descrição |
|:-------|:-----|:----------|
| `id_arquivo` | INTEGER | Chave primária auto-incremento |
| `nm_titulo` | VARCHAR(500) | Título do documento (obrigatório) |
| `nm_autor` | VARCHAR(250) | Nome do autor |
| `nr_paginas` | INTEGER | Número de páginas |
| `nm_assunto` | VARCHAR(100) | Assunto/categoria do documento |
| `nm_caminho_original` | VARCHAR(500) | Caminho original do arquivo |
| `nm_caminho_destino` | VARCHAR(500) | Caminho após organização |
| `nr_tamanho_bytes` | BIGINT | Tamanho em bytes |
| `dt_adicao` | DATETIME | Data de adição ao catálogo |
| `nm_hash_md5` | VARCHAR(32) | Hash MD5 para detecção de duplicados |
| `fl_organizado` | BOOLEAN | Flag indicando se foi organizado |

#### DDL

```sql
CREATE TABLE arquivos (
    id_arquivo INTEGER PRIMARY KEY AUTOINCREMENT,
    nm_titulo VARCHAR(500) NOT NULL,
    nm_autor VARCHAR(250),
    nr_paginas INTEGER,
    nm_assunto VARCHAR(100),
    nm_caminho_original VARCHAR(500),
    nm_caminho_destino VARCHAR(500),
    nr_tamanho_bytes BIGINT,
    dt_adicao DATETIME,
    nm_hash_md5 VARCHAR(32),
    fl_organizado BOOLEAN DEFAULT 0
);
```

### 3.2 Tabela: `autores` (Futuro)

| Coluna | Tipo | Descrição |
|:-------|:-----|:----------|
| `id_autor` | INTEGER | Chave primária |
| `nm_autor` | VARCHAR(250) | Nome do autor |

### 3.3 Tabela: `categorias` (Futuro)

| Coluna | Tipo | Descrição |
|:-------|:-----|:----------|
| `id_categoria` | INTEGER | Chave primária |
| `nm_categoria` | VARCHAR(100) | Nome da categoria |
| `ds_categoria` | TEXT | Descrição |

---

## 4. Entidades (Core)

### 4.1 Arquivos

```vb
<Table("arquivos")>
Public Class Arquivos
    <Key>
    <Column("id_arquivo")>
    Public Property id_arquivo As Integer

    <Required>
    <StringLength(500)>
    <Column("nm_titulo")>
    Public Property nm_titulo As String

    <StringLength(250)>
    <Column("nm_autor")>
    Public Property nm_autor As String

    <Column("nr_paginas")>
    Public Property nr_paginas As Integer

    <StringLength(100)>
    <Column("nm_assunto")>
    Public Property nm_assunto As String

    <StringLength(500)>
    <Column("nm_caminho_original")>
    Public Property nm_caminho_original As String

    <StringLength(500)>
    <Column("nm_caminho_destino")>
    Public Property nm_caminho_destino As String

    <Column("nr_tamanho_bytes")>
    Public Property nr_tamanho_bytes As Long

    <Column("dt_adicao")>
    Public Property dt_adicao As DateTime

    <StringLength(32)>
    <Column("nm_hash_md5")>
    Public Property nm_hash_md5 As String

    <Column("fl_organizado")>
    Public Property fl_organizado As Boolean
End Class
```

---

## 5. Interfaces (Core)

### 5.1 IArquivosRepository

```vb
Public Interface IArquivosRepository
    Function ObterTodos() As List(Of Arquivos)
    Function ObterPorId(id As Integer) As Arquivos
    Function ObterPorHash(hashMd5 As String) As Arquivos
    Function ObterNaoOrganizados() As List(Of Arquivos)
    Function Adicionar(arquivo As Arquivos) As Integer
    Sub Atualizar(arquivo As Arquivos)
    Sub Excluir(id As Integer)
End Interface
```

---

## 6. Serviços (Aplicativo)

### 6.1 ArquivosServico

Gerencia operações CRUD de arquivos.

| Método | Descrição |
|:-------|:----------|
| `ObterTodosArquivos()` | Retorna todos os arquivos catalogados |
| `ObterArquivoPorId(id)` | Busca arquivo por ID |
| `AdicionarArquivo(arquivo)` | Adiciona novo arquivo ao catálogo |
| `AtualizarArquivo(arquivo)` | Atualiza dados do arquivo |
| `ExcluirArquivo(id)` | Remove arquivo do catálogo |
| `VerificarDuplicado(hashMd5)` | Verifica se já existe arquivo com mesmo hash |
| `ObterArquivosNaoOrganizados()` | Lista arquivos pendentes de organização |

### 6.2 OrganizadorServico

Gerencia o processo de escaneamento e organização.

| Método | Descrição |
|:-------|:----------|
| `EscanearDiretorio(pasta, incluirSub)` | Lista arquivos PDF em um diretório |
| `ProcessarArquivoPdf(caminho, extrator)` | Cria objeto Arquivo a partir de PDF |
| `OrganizarArquivo(arquivo, categoria)` | Move e renomeia arquivo para destino |
| `CalcularHashMd5(caminho)` | Gera hash MD5 do arquivo |
| `GerarNomeArquivo(arquivo)` | Gera nome formatado "Título - Autor" |
| `SanitizarNomePasta(nome)` | Remove caracteres inválidos de nomes |

#### Eventos

| Evento | Descrição |
|:-------|:----------|
| `ProgressoAtualizado(msg, %)` | Notifica progresso da operação |
| `ArquivoProcessado(arquivo)` | Notifica quando um arquivo foi processado |

---

## 7. Infraestrutura

### 7.1 PdfMetadataExtrator

Extrai metadados de arquivos PDF usando **iTextSharp**.

```vb
Public Function ExtrairMetadados(caminhoArquivo As String) As PdfMetadados
```

**Metadados extraídos:**
- Título (`Title`)
- Autor (`Author`)
- Assunto (`Subject`)
- Palavras-chave (`Keywords`)
- Criador (`Creator`)
- Número de páginas

### 7.2 PdfMetadados (DTO)

```vb
Public Class PdfMetadados
    Public Property Titulo As String
    Public Property Autor As String
    Public Property Assunto As String
    Public Property PalavrasChave As String
    Public Property Criador As String
    Public Property NumeroPaginas As Integer
    Public Property Sucesso As Boolean
    Public Property MensagemErro As String
End Class
```

### 7.3 ArquivosRepository

Implementa acesso a dados usando **System.Data.SQLite**.

---

## 8. Interface (Windows Forms)

### 8.1 mdiPrincipal

Formulário MDI principal que serve como container para as janelas filhas.

### 8.2 FrmOrganizar

Formulário principal de organização com:

| Componente | Tipo | Nome |
|:-----------|:-----|:-----|
| Pasta Origem | TextBox | `txtOrigem` |
| Pasta Destino | TextBox | `txtDestino` |
| Incluir Subpastas | CheckBox | `chkSubpastas` |
| Grid de Arquivos | DataGridView | `dgvLivros` |
| Barra de Progresso | ProgressBar | `progressBar` |
| Status | Label | `lblStatus` |
| Botão Escanear | Button | `btnEscanear` |
| Botão Organizar | Button | `btnOrganizar` |

---

## 9. Dependências

### Pacotes NuGet

| Pacote | Versão | Projeto |
|:-------|:-------|:--------|
| `System.Data.SQLite` | 1.0.118+ | jft.livros.infra |
| `iTextSharp` | 5.5.13+ | jft.livros.infra |
| `EntityFramework` | 6.x | jft.livros.core |

### Arquivos de Distribuição

```
📁 Distribuição
├── jft.livros.organizadorapp.exe
├── jft.livros.organizadorapp.exe.config
├── jft.livros.core.dll
├── jft.livros.aplicativo.dll
├── jft.livros.infra.dll
├── System.Data.SQLite.dll
├── SQLite.Interop.dll (x86/x64)
├── itextsharp.dll
└── EntityFramework.dll
```

---

## 10. Fluxo de Dados

```mermaid
sequenceDiagram
    participant UI as FrmOrganizar
    participant OS as OrganizadorServico
    participant AS as ArquivosServico
    participant EX as PdfMetadataExtrator
    participant REP as ArquivosRepository
    participant DB as SQLite

    UI->>OS: EscanearDiretorio()
    OS-->>UI: Lista de caminhos PDF
    
    loop Para cada PDF
        UI->>OS: ProcessarArquivoPdf()
        OS-->>UI: Objeto Arquivos
        
        UI->>EX: ExtrairMetadados()
        EX-->>UI: PdfMetadados
        
        UI->>AS: VerificarDuplicado()
        AS->>REP: ObterPorHash()
        REP->>DB: SELECT
        DB-->>REP: Resultado
        REP-->>AS: Arquivos ou Nothing
        AS-->>UI: Boolean
        
        UI->>AS: AdicionarArquivo()
        AS->>REP: Adicionar()
        REP->>DB: INSERT
    end
    
    UI->>OS: OrganizarArquivo()
    OS->>OS: Move arquivo
    OS->>REP: Atualizar()
    REP->>DB: UPDATE
```

---

## 11. Convenções de Nomenclatura

Seguindo as regras do projeto:

| Elemento | Convenção | Exemplo |
|:---------|:----------|:--------|
| Tabelas | snake_case plural | `arquivos` |
| Colunas | snake_case + prefixo | `nm_titulo`, `dt_adicao` |
| Classes | PascalCase Plural | `Arquivos` |
| Propriedades | snake_case (igual DB) | `nm_titulo` |
| Serviços | [Entidade]Servico | `ArquivosServico` |
| Repositórios | [Entidade]Repository | `ArquivosRepository` |

### Prefixos de Colunas

| Prefixo | Tipo | Exemplo |
|:--------|:-----|:--------|
| `nm_` | Nomes/Strings | `nm_titulo`, `nm_autor` |
| `nr_` | Números | `nr_paginas` |
| `dt_` | Datas | `dt_adicao` |
| `fl_` | Flags/Boolean | `fl_organizado` |
| `id_` | Identificadores | `id_arquivo` |
| `ds_` | Descrições | `ds_observacao` |

---

## 12. Compilação e Publicação

### Build

```powershell
# Via Visual Studio
msbuild jft.livros.sln /p:Configuration=Release

# Ou abrir no Visual Studio e compilar (Ctrl+Shift+B)
```

### Estrutura de Saída

Os binários são gerados em:
```
jft.livros.organizadorapp\bin\Release\
```

---

## 13. Manutenção

### Logs

O sistema não implementa logging estruturado atualmente. Recomenda-se adicionar:
- Log de erros com NLog ou Serilog
- Log de operações de organização

### Backup

Para backup, copiar:
- `livros.db` - banco de dados
- Pasta de destino com arquivos organizados

---

## 14. Extensões Futuras

- [ ] Pesquisa textual dentro dos PDFs
- [ ] Edição de metadados
- [ ] Tags personalizadas
- [ ] Exportação de catálogo (CSV/Excel)
- [ ] Preview de PDFs
- [ ] Sincronização com nuvem

---

*Manual Técnico v1.0 - Janeiro 2026*
