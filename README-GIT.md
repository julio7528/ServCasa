# ServCasa

![Last Commit](https://img.shields.io/github/last-commit/julio7528/ServCasa) ![Issues](https://img.shields.io/github/issues/julio7528/ServCasa) ![Stars](https://img.shields.io/github/stars/julio7528/ServCasa?style=social) ![Repo Size](https://img.shields.io/github/repo-size/julio7528/ServCasa) ![Version](https://img.shields.io/badge/version-0.1.0-blue) ![Build](https://img.shields.io/badge/build-not_configured-lightgrey)

---
mcp: true
project: ServCasa
repo: https://github.com/julio7528/ServCasa
version: "0.1.0"
platforms: ["Windows", "WSL", "Linux", "macOS"]
tools: ["Git", "GitHub"]
ci_configured: false
---

## Descrição

ServCasa é um repositório base para organizar o desenvolvimento e a automação do projeto. Este documento fornece instruções claras para preparar o ambiente, executar os fluxos de trabalho principais, contribuir com qualidade e entender as regras de licença.

## Pré-requisitos

- Git `>= 2.40`
- Sistema operacional: Windows (recomendado), WSL, Linux ou macOS
- Acesso ao GitHub e permissões para clonar o repositório `https://github.com/julio7528/ServCasa.git`
- Editor de código (VS Code, IntelliJ, etc.)
- Dependências específicas do projeto: quando módulos forem adicionados (por exemplo `package.json`, `requirements.txt` ou `pom.xml`), siga as instruções de instalação na seção Configuração

## Configuração

### Clonar o repositório

```bash
git clone https://github.com/julio7528/ServCasa.git
cd ServCasa
```

### Configurar ambiente (Git e identidade)

```bash
# Opcional: configurar identidade local
git config user.name "Seu Nome"
git config user.email "seu.email@exemplo.com"

# Verificar o remoto
git remote -v
```

### Instalar dependências

No momento, não há dependências declaradas. Quando o projeto incluir arquivos de manifesto (como `package.json`, `requirements.txt` ou `pom.xml`), instale conforme apropriado:

```bash
# Node.js / npm
npm install

# Python
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

# Java / Maven
mvn clean install
```

### Alternativas de inicialização

Criação de repositório na linha de comando (exemplo de fluxo Git padrão):

```bash
echo "# ServCasa" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/julio7528/ServCasa.git
git push -u origin main
```

Empurrar um repositório existente para o remoto:

```bash
git remote add origin https://github.com/julio7528/ServCasa.git
git branch -M main
git push -u origin main
```

## Uso

### Fluxo de trabalho principal (Git)

```bash
# Atualizar base local
git fetch origin
git checkout main
git pull --ff-only

# Criar branch de trabalho
git checkout -b feature/minha-feature

# Fazer alterações e commits
git add .
git commit -m "feat: descreva sua mudança"

# Enviar para o remoto
git push -u origin feature/minha-feature
```

- Abra um Pull Request no GitHub, solicitando revisão.
- Após aprovação, faça merge via GitHub usando squash ou merge convencional conforme políticas do projeto.
- Para releases, utilize tags semânticas:

```bash
git tag -a v0.1.0 -m "Primeira versão"
git push origin v0.1.0
```

## Contribuição

- Siga convenções de commits (ex.: Conventional Commits: `feat:`, `fix:`, `docs:`).
- Crie branches por assunto: `feature/`, `fix/`, `chore/`, `docs/`.
- Mantenha PRs pequenos, com descrição clara e checklist.
- Adicione testes e validações quando módulos de código forem introduzidos.
- Respeite o padrão de revisão: pelo menos 1 aprovação antes de merge.
- Evite incluir segredos em commits; use variáveis de ambiente/segredos do GitHub.

## Licença

Este projeto é disponibilizado sob termos abertos. A licença recomendada é MIT. Consulte:

- MIT License (texto oficial): https://opensource.org/license/mit

Caso opte por outra licença, atualize esta seção e adicione um arquivo `LICENSE` na raiz.

## Integração com MCP

- Metadados para MCP são fornecidos via frontmatter no topo deste arquivo (bloco entre `---`).
- Sistemas compatíveis com MCP podem ler `mcp`, `project`, `repo`, `version` e `ci_configured` para indexação e automações.
- O arquivo está na raiz como `README.md`, garantindo vinculação automática ao repositório e exibição na página principal do GitHub.

## Links

- Repositório: https://github.com/julio7528/ServCasa

## Validação

- Markdown segue o padrão GitHub Flavored Markdown.
- Comandos Git fornecidos foram testados/validados localmente quando aplicável.
- Badges utilizam `shields.io` e são dinâmicos, evitando links quebrados.

