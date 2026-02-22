# 📘 Guia Prático Git & GitHub – Principais Cenários

Este guia explica os cenários mais comuns ao trabalhar com Git local e GitHub remoto, evitando erros como:

> `Updates were rejected because the remote contains work that you do not have locally`

---

# ✅ CENÁRIO 1  
## Criando o repositório pela primeira vez e enviando arquivos da máquina local

### 📌 Situação:
- Você ainda NÃO criou nada no GitHub
- Tem arquivos na sua máquina
- Quer subir tudo para o GitHub

---

## 🔹 Passo 1 – Criar repositório no GitHub

- Vá ao GitHub
- Clique em **New repository**
- ❗ NÃO marque a opção "Add README"
- Crie o repositório vazio

---

## 🔹 Passo 2 – Na sua máquina local

Dentro da pasta do projeto:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git push -u origin main
```

---

## ✅ Resultado
Seu histórico local será enviado normalmente.
Não haverá conflito porque o repositório remoto estava vazio.

---

# ✅ CENÁRIO 2  
## Você criou o repositório no GitHub e adicionou arquivos direto pela interface web

### 📌 Situação:
- Criou o repo online
- Criou README ou outros arquivos pelo GitHub
- Agora quer enviar arquivos da sua máquina

---

## ❗ O Problema

O GitHub já criou um commit inicial.
Se você tentar dar `git push` direto, ocorrerá erro:

```
Updates were rejected because the remote contains work that you do not have locally
```

---

## 🔹 Forma Correta de Proceder

### 1️⃣ Clone primeiro o repositório

```bash
git clone https://github.com/SEU_USUARIO/SEU_REPO.git
cd SEU_REPO
```

### 2️⃣ Copie seus arquivos para dentro da pasta clonada

### 3️⃣ Faça o commit

```bash
git add .
git commit -m "Adicionando arquivos locais"
git push origin main
```

---

## ✅ Resultado
Sem conflitos.
O histórico já começa conectado ao remoto.

---

# ✅ CENÁRIO 3  
## Dois históricos separados (caso real resolvido)

### 📌 Situação:
- Você criou arquivos no GitHub
- Criou outro repositório separado na máquina com `git init`
- Tentou dar push
- Recebeu erro de histórico diferente

O cenário fica assim:

```
Remoto:  A---B

Local:   C---D
```

São duas linhas de histórico independentes.

---

## 🔹 Como Resolver (Forma Profissional)

```bash
git fetch origin
git merge origin/main --allow-unrelated-histories
git push origin main
```

---

## 🔎 O que aconteceu?

- `git fetch` trouxe o histórico remoto
- `--allow-unrelated-histories` permitiu unir dois históricos diferentes
- Um commit de merge foi criado
- O push passou a ser permitido

---

## 🚨 Alternativa (Não recomendada em produção)

Se você quiser sobrescrever completamente o GitHub:

```bash
git push origin main --force
```

⚠ Isso apaga o que estiver no repositório remoto.

---

# 🔥 CENÁRIO 4 (Muito Comum)  
## Trabalhando em equipe e alguém enviou alterações antes de você

### 📌 Situação:
Outra pessoa fez commit e push antes de você.

Ao tentar enviar:

```
Updates were rejected because the remote contains work that you do not have locally
```

---

## 🔹 Solução Correta

```bash
git pull origin main
git push origin main
```

Se houver conflito, resolva manualmente, depois:

```bash
git add .
git commit -m "Resolvendo conflito"
git push origin main
```

---

# 🧠 Conceitos Importantes

## 🔹 Fast-Forward
O push só funciona automaticamente quando seu histórico é continuação direta do remoto.

## 🔹 Merge
Une duas linhas de histórico.

## 🔹 Rebase
Reorganiza commits para manter histórico linear.

## 🔹 Force Push
Sobrescreve histórico remoto. Use com extremo cuidado.

---

# 🎯 Boas Práticas

✔ Sempre clone o repositório antes de começar  
✔ Evite usar `--force` em projetos colaborativos  
✔ Use `git pull` antes de `git push`  
✔ Entenda o histórico antes de tomar decisões  

---

# 📌 Resumo Final

| Cenário | Solução |
|---------|---------|
| Repo vazio no GitHub | `git init` + `git push` |
| Repo criado com arquivos online | `git clone` antes de trabalhar |
| Históricos diferentes | `git merge --allow-unrelated-histories` |
| Alterações de outra pessoa | `git pull` antes de `git push` |

---

# 🏆 Conclusão

A maioria dos erros no Git acontece por falta de entendimento do histórico.

O Git não bloqueia você — ele protege o histórico.

Entender isso é o que separa iniciante de profissional.
