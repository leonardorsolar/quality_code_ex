## 🚀 Fluxo correto

1️⃣ Instalar dependências:

```bash
npm install
```

2️⃣ Rodar em modo desenvolvimento:

```bash
npm run dev
```

---

## 🧠 O que acontece por trás?

* `nodemon` → fica monitorando alterações no código
* `ts-node` → executa TypeScript direto (sem precisar compilar antes)
* `src/index.ts` → é o arquivo de entrada

---

## 🔎 Se der erro "missing script: dev"

Significa que o `package.json` não tem:

```json
"scripts": {
  "dev": "..."
}
```

## ✅ Para funcionar com:

```bash
npm install
npm run dev
```

Você precisa ter no **package.json** o script `dev` configurado.

---

## 📦 Exemplo completo de `package.json`

```json
{
  "name": "meu-projeto-ts",
  "version": "1.0.0",
  "scripts": {
    "dev": "nodemon --watch src --exec ts-node src/index.ts"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "ts-node": "^10.0.0",
    "nodemon": "^3.0.0"
  }
}
```


Top 5 para “melhorar qualidade e segurança”
code-reviewer – Revisão de qualidade + segurança + performance em um só lugar.
cc-skill-security-review – Checklist de segurança para auth, input, APIs e pagamentos.
find-bugs – Encontrar bugs e vulnerabilidades nas mudanças do branch.
security-auditor – Visão ampla de segurança, DevSecOps e compliance.
code-refactoring-refactor-clean – Refatorar para Clean Code e SOLID.
