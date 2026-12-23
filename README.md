# 🐕 BUG_HUNTER_BR

> Caçadores de Recompensa — guia educacional gratuito de bug bounty em PT-BR

![Licença](https://img.shields.io/badge/licença-MIT-FFFE34)
![PDFs](https://img.shields.io/badge/PDFs-122_páginas-B9B812)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-7A7A0D)
![Status](https://img.shields.io/badge/status-online-39FF14)

---

## 🎯 O que é

Projeto educacional **gratuito e em português** para quem quer aprender segurança ofensiva com método — do primeiro bug à prática ética em programas de bug bounty.

**3 volumes em PDF** (122 páginas no total):

| Parte | Nível | Páginas | Conteúdo |
|-------|-------|---------|----------|
| **1** | Fundamentos | 48 | Bug vs. falha, laboratório local (Burp + nmap), IDOR, XSS, controle de acesso |
| **2** | Intermediário | 38 | Recon de subdomínios, enumeração de APIs, SSRF, falhas de lógica de negócio |
| **3** | Avançado | 36 | HTTP request smuggling, cache poisoning, chained exploits |

🔗 **Site:** https://bug-hunter-br.netlify.app
📥 **Download:** https://bug-hunter-br.netlify.app/download.html
💬 **Comunidade:** https://t.me/+0nDJK8PYeyw1ZmJh

---

## 🧪 Laboratório interativo

O site inclui um **simulador de terminal** (`lab.html`) com:

- 4 etapas guiadas (Docker → Burp → nmap → verificação)
- **Modo realista**: mostra os erros que realmente acontecem
- CLI interativo com `help`, `docker`, `burp`, `nmap`, `verify`
- Quiz de 3 questões interpretando output de ferramentas

> ⚠️ O lab é **demonstrativo** — não executa comandos reais.

---

## 🛡️ Ética e legalidade

Página dedicada (`etica.html`) com:

- Princípio inegociável (art. 154-A do Código Penal + LGPD)
- Checklist de 6 perguntas antes de qualquer teste
- Tabela comparativa: Laboratório / VDP / Bug Bounty / Pentest
- Condições de parada imediata

**Este material não ensina a invadir. Ensina a pesquisar com autorização.**

---

## 🗂️ Estrutura do projeto

```text
bug-hunter-br/
├── index.html              # Home
├── download.html           # Download dos 3 PDFs
├── lab.html                # Laboratório interativo
├── sobre.html              # Sobre o projeto
├── etica.html              # Ética e regras
├── 404.html                # Página de erro customizada
├── netlify.toml            # Headers de segurança + cache
├── README.md               # Este arquivo
└── images/
    ├── caveira.png
    ├── qr-pix.png
    └── qr-telegram.png
```

---

## 🚀 Rodando localmente

Sem build, sem dependências. É HTML estático.

```bash
git clone https://github.com/hbellini-arch/bug-hunter-br.git
cd bug-hunter-br
python -m http.server 8000
# abre http://localhost:8000
```

---

## 🛠️ Stack

- **HTML5** semântico + acessibilidade (ARIA, `aria-current`, `role="tablist"`)
- **Tailwind CSS** via CDN com config inline (dark mode por classe)
- **JavaScript vanilla** (zero frameworks)
- **Netlify** (deploy contínuo + headers de segurança)
- **Google Drive** (hospedagem dos PDFs)

---

## 🔒 Segurança

Headers configurados no `netlify.toml`:

- `Content-Security-Policy` restritiva
- `X-Frame-Options: DENY` (anti-clickjacking)
- `X-Content-Type-Options: nosniff`
- `Strict-Transport-Security` (HSTS)
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy` desabilitando APIs sensíveis

---

## 📜 Licença

MIT — use, estude, compartilhe. **Não use para testar sistemas sem autorização.**

---

*Feito com ☕ por [hbellini](https://github.com/hbellini-arch) · [LinkedIn](https://www.linkedin.com/in/henrique-bellini-837a5243/)*
