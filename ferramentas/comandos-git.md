# 🔀 Comandos Git Essenciais

O Git é o sistema de controle de versão mais usado no mundo. Aqui estão os comandos que todo iniciante precisa saber.

## ⚙️ Configuração Inicial

```bash
# Configurar seu nome e email (faça isso uma vez)
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@email.com"

🚀 Comandos do Dia a Dia
Iniciando um Projeto

# Criar um novo repositório local
git init

# Clonar um repositório existente
git clone https://github.com/usuario/repositorio.git 


Verificando o Status

# Ver quais arquivos foram modificados
git status

# Ver o histórico de commits
git log --oneline

Salvando Alterações

# Adicionar arquivos para o próximo commit
git add .                    # Adiciona TUDO
git add arquivo.js           # Adiciona um arquivo específico

# Criar um commit com mensagem
git commit -m "Descrição clara do que foi feito"

# Enviar para o GitHub
git push origin main


Trabalhando com Branches

# Criar uma nova branch
git checkout -b minha-feature

# Voltar para a branch principal
git checkout main

# Ver todas as branches
git branch


Atualizando o Repositório

# Baixar as últimas alterações do remoto
git pull origin main


📋 Fluxo Básico de Trabalho

# 1. Atualize seu código
git pull origin main

# 2. Crie uma branch para sua alteração
git checkout -b minha-alteracao

# 3. Faça suas mudanças e salve os arquivos

# 4. Adicione e commite
git add .
git commit -m "Adiciona nova funcionalidade X"

# 5. Envie para o GitHub
git push origin minha-alteracao

# 6. Abra um Pull Request no GitHub

💬 Dicas de Boas Mensagens de Commit

| ❌ Ruim  | ✅ Bom |
| fix      | Corrige erro no cálculo de desconto |
| update   | Atualiza layout do header responsivo |
| mudanças | Adiciona validação de email no formulário |


Dica: Pense na mensagem do commit como uma frase que completa: "Se aplicado, este commit vai..."


---

## 📄 `ferramentas/atalhos-vscode.md`

```markdown
# ⌨️ Atalhos do VS Code

O Visual Studio Code é o editor mais popular entre devs. Conhecer os atalhos vai te fazer economizar MUITO tempo.

## 🖥️ Atalhos Gerais (Windows/Linux)

| Atalho | Ação |
|--------|------|
| `Ctrl + Shift + P` | Abre a paleta de comandos |
| `Ctrl + P` | Abre arquivo rapidamente |
| `Ctrl + B` | Mostra/esconde a barra lateral |
| `Ctrl + `` ` | Abre/fecha o terminal integrado |
| `Ctrl + S` | Salvar arquivo |
| `Ctrl + Z` | Desfazer |
| `Ctrl + Shift + Z` | Refazer |

## ✏️ Edição de Texto

| Atalho | Ação |
|--------|------|
| `Ctrl + D` | Seleciona a próxima palavra igual |
| `Ctrl + L` | Seleciona a linha inteira |
| `Alt + ↑ / ↓` | Move a linha para cima/baixo |
| `Shift + Alt + ↑ / ↓` | Duplica a linha |
| `Ctrl + /` | Comenta/descomenta a linha |
| `Ctrl + Shift + K` | Apaga a linha inteira |
| `Ctrl + X` (sem seleção) | Recorta a linha inteira |

## 🔍 Busca e Substituição

| Atalho | Ação |
|--------|------|
| `Ctrl + F` | Buscar no arquivo |
| `Ctrl + H` | Buscar e substituir |
| `Ctrl + Shift + F` | Buscar em todos os arquivos |

## 🧭 Navegação

| Atalho | Ação |
|--------|------|
| `Ctrl + G` | Ir para uma linha específica |
| `Ctrl + P` | Ir para um arquivo |
| `F12` | Ir para a definição do símbolo |
| `Alt + ←` | Voltar para a posição anterior |

## 📦 Extensões Recomendadas para Iniciantes

- **Portuguese (Brazil) Language Pack** — VS Code em português
- **Live Server** — Abre seu HTML no navegador com recarga automática
- **Prettier** — Formata seu código automaticamente
- **Auto Rename Tag** — Renomeia tags HTML automaticamente
- **Material Icon Theme** — Ícones bonitos para arquivos e pastas

## 💡 Dica
> Você não precisa decorar todos os atalhos de uma vez! Escolha 3 por semana e pratique até virarem hábito.







