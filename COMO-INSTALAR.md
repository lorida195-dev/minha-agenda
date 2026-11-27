# 📱 Minha Agenda PWA — Como Instalar

## O que é um PWA?
Um PWA (Progressive Web App) é um site que se comporta como um app nativo:
- Fica na tela inicial do celular com ícone próprio
- Funciona offline
- Envia notificações push reais
- Não precisa de app store

---

## 🤖 Instalar no Android (Chrome)

1. Abra o arquivo `index.html` em um servidor local ou hospede online (ver abaixo)
2. No Chrome, toque no menu **⋮** (três pontos)
3. Toque em **"Adicionar à tela inicial"**
4. Confirme — o ícone aparecerá na sua tela inicial!

---

## 🍎 Instalar no iPhone (Safari)

1. Abra o arquivo em um servidor (ver abaixo)
2. Toque no botão **Compartilhar** (quadrado com seta para cima)
3. Role e toque em **"Adicionar à Tela de Início"**
4. Confirme o nome e toque em **Adicionar**

---

## 🌐 Como hospedar (opções gratuitas)

### Opção 1 — Netlify Drop (mais fácil, 2 minutos)
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta inteira `agenda-pwa` para a página
3. Pronto! Você recebe um link tipo: `https://seu-nome.netlify.app`
4. Abra este link no celular e instale como acima

### Opção 2 — GitHub Pages
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Em Settings → Pages → selecione "main branch"
4. Link gerado: `https://seuusuario.github.io/agenda`

### Opção 3 — Servidor local (só na sua rede Wi-Fi)
```bash
# Com Python instalado:
python -m http.server 8080
# Acesse: http://SEU_IP_LOCAL:8080
```

---

## 🔔 Ativar Notificações

1. Abra o app instalado
2. Toque em **"🔕 Ativar alertas"** no canto superior direito
3. Quando o navegador pedir permissão, toque em **Permitir**
4. Configure a antecedência em **⚙️ Config.**

---

## 📋 Funcionalidades

- ✅ Cadastro de compromissos com título, descrição, data, hora
- ✅ Categorias: Licitação, Produção, Reunião, Pessoal
- ✅ Prioridades: Alta, Média, Baixa (barra colorida)
- ✅ Notificação X minutos antes do compromisso
- ✅ Notificação no horário exato
- ✅ Lembrete no dia anterior (opcional)
- ✅ Visualização em calendário mensal
- ✅ Marcar como concluído
- ✅ Exportar dados em JSON
- ✅ Funciona 100% offline

---

## ⚠️ Importante sobre notificações
- O app precisa estar **aberto ou em segundo plano** para disparar notificações via JavaScript
- Para notificações 100% em background (mesmo com app fechado), seria necessário um servidor com Web Push Protocol (VAPID keys) — isso pode ser adicionado futuramente se precisar

---

## 📁 Arquivos do projeto
```
agenda-pwa/
├── index.html      ← App principal
├── manifest.json   ← Configuração PWA
├── sw.js           ← Service Worker (offline + notificações)
└── COMO-INSTALAR.md
```
