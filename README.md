<!-- PONTO GLASS — Página de Apresentação do Produto -->

<div align="center">

<br/>

# ⬛ PontoGlass

### Sistema de controle de ponto digital para empresas

*Leve. Seguro. Sem instalação. Funciona em qualquer dispositivo.*

<br/>

[![Demo ao vivo](https://img.shields.io/badge/🟢%20Demo%20ao%20vivo-ponto--glass--next.vercel.app-5e6ad2?style=for-the-badge)](https://ponto-glass-next.vercel.app)
[![Contato](https://img.shields.io/badge/💼%20Contratar-LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/felipeocgusmao)

<br/>

---

</div>

## O que é o PontoGlass?

O **PontoGlass** é um sistema completo de controle de ponto digital desenvolvido para pequenas e médias empresas que precisam de uma solução **profissional, segura e acessível** — sem servidores próprios, sem instalação, sem complexidade.

Um funcionário abre o link no celular. Bate o ponto. O gerente vê tudo em tempo real.

> **Obrigatório por lei na Espanha** desde maio de 2019 (Real Decreto-ley 8/2019), o controle de jornada digital é exigência legal para todas as empresas.

---

## ✨ Funcionalidades principais

### Para o Funcionário
- ⏱️ Relógio ao vivo com horas trabalhadas e ganhos do dia em €
- 📍 Registro de entrada, saída, almoço e pausas
- 📅 Histórico mensal em calendário (dias trabalhados, ausências, feriados)
- 💰 Banco de horas pessoal e horas extras acumuladas
- ✏️ Solicitações de correção de registros
- 🔔 Notificações push de fim de jornada (sem app — funciona no navegador)
- 🌍 Interface em 4 idiomas: Português (PT/BR), Inglês e Espanhol

### Para o Gerente
- 👥 Painel ao vivo: quem está em serviço agora
- 📊 Dashboard com gráficos de horas e tendências (14 dias)
- 📁 Exportação de relatórios em **PDF e CSV** profissionais
- 🗓️ Gestão de feriados e dias de folga
- ✅ Aprovação de solicitações de correção
- 💼 Banco de horas por funcionário

### Para o Administrador
- 👤 Cadastro completo de funcionários com configuração individual
- ⚙️ Jornada configurável por funcionário (4h a 10h)
- 💶 Valor/hora em € por funcionário
- 📍 Geofencing — validação de GPS para registros presenciais
- 🔒 Audit log de todas as ações administrativas
- 🖥️ Modo quiosque — tablet compartilhado sem login individual
- 🔑 Redefinição de senha por e-mail

---

## 🛡️ Segurança

| Camada | Tecnologia |
|--------|------------|
| Senhas | bcrypt (hash + salt, nunca em texto puro) |
| Autenticação | JWT em httpOnly cookie (invisível ao JavaScript) |
| Controle de acesso | RBAC por papel: admin / gerente / funcionário |
| Banco de dados | Row Level Security (Supabase/PostgreSQL) |
| Proteção de força bruta | Rate limiting: 5 tentativas / 15 min |
| Geolocalização | Validação Haversine no servidor, nunca confia no cliente |
| Monitoramento | Sentry para erros em tempo real (cliente + servidor) |

---

## 🖥️ Stack tecnológica

```
Frontend     →   Next.js 14 (App Router) + TypeScript strict
Banco        →   Supabase (PostgreSQL gerenciado, backups automáticos)
Deploy       →   Vercel Edge Network (latência mínima global)
Autenticação →   JWT em httpOnly cookie
Notificações →   Web Push API (VAPID — sem app store)
E-mail       →   Microsoft Graph API + SMTP fallback
PDF/CSV      →   Geração no cliente (jsPDF + AutoTable)
Testes       →   Vitest (lógica de horas, auth, rate limit)
Monitor      →   Sentry (cliente + servidor)
```

---

## 📱 Responsivo e mobile-first

O sistema foi projetado para funcionar em qualquer dispositivo:
- 📱 Celular — funcionário bate o ponto pelo navegador, sem instalar nada
- 💻 Desktop — gerente e admin têm painel completo com sidebar e Command Palette (⌘K)
- 📟 Tablet — modo quiosque para ponto coletivo compartilhado
- 🌑 Tema claro/escuro por usuário, persistido no banco

---

## 🚀 Demo ao vivo

👉 **[ponto-glass-next.vercel.app](https://ponto-glass-next.vercel.app)**

Acesse a demo para ver o sistema em funcionamento. É possível testar o painel de funcionário, gerente e administrador.

---

## 💼 Interesse comercial?

Este sistema está disponível para **implantação personalizada para sua empresa** — com branding, domínio próprio e configuração completa incluídos.

**Ideal para:**
- Restaurantes e cafés
- Oficinas e comércios
- Pequenas indústrias
- Empresas com trabalhadores por hora
- Qualquer negócio que precise cumprir a legislação de controle de jornada

### Entre em contato:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Felipe%20Gusmão-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/felipeocgusmao)
[![GitHub](https://img.shields.io/badge/GitHub-felipeocgusmao-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/felipeocgusmao)

---

## 📄 Licença

Este repositório é uma **página de apresentação do produto**. O código-fonte do sistema é proprietário.

---

<div align="center">

*Feito com ♥ em Barcelona*

[ponto-glass-next.vercel.app](https://ponto-glass-next.vercel.app)

</div>
