# 📖 Manual do Usuário - Sistema Organizador de Livros PDF

## Introdução

O **Sistema Organizador de Livros PDF** é uma ferramenta para catalogar, organizar e gerenciar sua coleção de arquivos PDF. Com ele você pode escanear pastas em busca de PDFs, extrair metadados automaticamente e reorganizar seus arquivos de forma estruturada.

---

## 1. Requisitos do Sistema

| Requisito | Especificação |
|:----------|:--------------|
| Sistema Operacional | Windows 10 ou superior |
| Framework | .NET Framework 4.8 |
| Espaço em Disco | 50 MB (aplicativo) |
| Memória RAM | 512 MB mínimo |

---

## 2. Instalação

1. Copie a pasta do aplicativo para um local de sua preferência
2. Certifique-se de que os seguintes arquivos estão presentes:
   - `jft.livros.organizadorapp.exe` (executável principal)
   - `System.Data.SQLite.dll` (banco de dados)
   - `itextsharp.dll` (extração de PDF)
3. Execute o aplicativo clicando duas vezes no executável

> [!NOTE]
> O banco de dados `livros.db` será criado automaticamente na primeira execução.

---

## 3. Interface Principal

Ao abrir o sistema, você verá a **Janela Principal MDI** com a barra de menus:

### Menu Arquivo
- **Novo** - Cria uma nova janela
- **Abrir** - Abre um arquivo
- **Salvar Como** - Salva conteúdo em arquivo
- **Sair** - Encerra o aplicativo

### Menu Ferramentas
- **Organizar** - Abre a tela principal de organização de PDFs

### Menu Exibir
- **Barra de Ferramentas** - Mostra/oculta a barra de ferramentas
- **Barra de Status** - Mostra/oculta a barra de status

### Menu Janela
- **Cascata** - Organiza janelas em cascata
- **Lado a Lado** - Organiza janelas lado a lado
- **Fechar Todas** - Fecha todas as janelas filhas

---

## 4. Tela de Organização de PDFs

### Acessando a Tela

1. Clique no menu **Ferramentas**
2. Selecione **Organizar**

### Campos da Tela

| Campo | Descrição |
|:------|:----------|
| **Pasta de Origem** | Pasta onde estão os PDFs a serem escaneados |
| **Pasta de Destino** | Pasta onde os PDFs serão organizados |
| **Incluir Subpastas** | Marque para incluir PDFs em subpastas |

### Botões

| Botão | Função |
|:------|:-------|
| **[...]** (Origem) | Seleciona a pasta de origem |
| **[...]** (Destino) | Seleciona a pasta de destino |
| **Escanear** | Inicia o escaneamento de PDFs |
| **Organizar** | Move os arquivos selecionados para o destino |

---

## 5. Escaneando PDFs

### Passo a Passo

1. Clique no botão **[...]** ao lado de "Pasta de Origem"
2. Navegue até a pasta contendo seus PDFs
3. Clique em **OK** para confirmar
4. (Opcional) Marque **Incluir Subpastas** para escanear pastas aninhadas
5. Clique no botão **Escanear**

### Durante o Escaneamento

- Uma **barra de progresso** indica o andamento
- O status mostra quantos arquivos foram processados
- PDFs **duplicados** são automaticamente ignorados

### Após o Escaneamento

A tabela exibe os PDFs encontrados com as seguintes colunas:

| Coluna | Descrição |
|:-------|:----------|
| **Sel** | Checkbox para selecionar o arquivo |
| **Título** | Título extraído do PDF ou nome do arquivo |
| **Autor** | Autor extraído dos metadados |
| **Páginas** | Número de páginas do documento |
| **Assunto/Categoria** | Assunto do documento |
| **Tamanho** | Tamanho do arquivo (KB, MB, etc.) |
| **Caminho Original** | Localização atual do arquivo |

> [!TIP]
> Os metadados (título, autor, assunto) são extraídos automaticamente do PDF. Se o PDF não tiver metadados, o título será o nome do arquivo.

---

## 6. Organizando PDFs

### Passo a Passo

1. **Escaneie** os PDFs primeiro (seção anterior)
2. Clique no botão **[...]** ao lado de "Pasta de Destino"
3. Selecione a pasta onde deseja organizar seus PDFs
4. **Marque** os arquivos que deseja organizar na coluna "Sel"
5. Clique no botão **Organizar**
6. Confirme a operação na janela de diálogo

### Como os Arquivos são Organizados

O sistema organiza os arquivos seguindo esta estrutura:

```
📁 Pasta de Destino
├── 📁 Categoria 1
│   ├── Título - Autor.pdf
│   └── Outro Título.pdf
├── 📁 Categoria 2
│   └── Documento - Escritor.pdf
└── 📁 Sem Categoria
    └── Arquivo Sem Assunto.pdf
```

Os arquivos são:
1. **Movidos** da pasta de origem para a pasta de destino
2. **Renomeados** no formato: `Título - Autor.pdf`
3. **Organizados** em subpastas por categoria (assunto)

> [!WARNING]
> A organização **MOVE** os arquivos. Os arquivos não permanecerão na pasta de origem.

---

## 7. Detecção de Duplicados

O sistema detecta automaticamente arquivos duplicados usando **hash MD5**:

- Cada PDF escaneado tem seu conteúdo analisado
- Se um PDF idêntico já existir no catálogo, ele é ignorado
- Isso evita ter múltiplas cópias do mesmo documento

---

## 8. Banco de Dados

Os dados catalogados são armazenados em um banco de dados SQLite local:

- **Localização**: `livros.db` (na mesma pasta do executável)
- **Persistência**: Os dados são mantidos entre execuções
- **Backup**: Copie o arquivo `livros.db` para fazer backup

---

## 9. Solução de Problemas

### O aplicativo não abre
- Verifique se o .NET Framework 4.8 está instalado
- Execute como administrador se necessário

### Metadados não são extraídos
- Alguns PDFs não contêm metadados
- PDFs protegidos podem não ser lidos

### Erro ao organizar arquivos
- Verifique se você tem permissão de escrita na pasta de destino
- Certifique-se de que os arquivos não estão abertos em outro programa

### PDFs não aparecem no escaneamento
- Verifique se a extensão é exatamente `.pdf`
- Marque "Incluir Subpastas" se os arquivos estiverem em subpastas

---

## 10. Atalhos de Teclado

| Tecla | Função |
|:------|:-------|
| `Ctrl+N` | Nova janela |
| `Ctrl+O` | Abrir arquivo |
| `Ctrl+S` | Salvar |
| `F1` | Ajuda |

---

## 11. Suporte

Para dúvidas ou problemas, entre em contato com o desenvolvedor.

---

*Manual do Usuário v1.0 - Janeiro 2026*
