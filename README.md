# 💰 DimDim — Minhas Finanças

Aplicação web leve e responsiva para controle financeiro pessoal, desenvolvida com foco em praticidade no dia a dia, sincronização em nuvem e automação com Inteligência Artificial.

🔗 **Acesse o projeto online:** [dimdim.ethan-hashimoto13.workers.dev](https://dimdim.ethan-hashimoto13.workers.dev)

---

## ✨ Funcionalidades

* **Dashboard Interativo:** Resumo mensal de receitas, despesas e saldo, com gráfico de rosca (Chart.js) e ranking de gastos por categoria.
* **Despesas Fixas & Parcelamento Automático:** Geração automática de parcelas divididas (`1/6`, `2/6`...) ou repetição de contas fixas para os meses seguintes.
* **Leitura de Notas e Comprovantes com IA:** Integração com a API do **Google Gemini Flash** para extrair automaticamente descrição, valor, data, categoria e conta a partir de fotos de cupons fiscais ou comprovantes Pix.
* **Autenticação Biométrica (WebAuthn):** Desbloqueio rápido usando impressão digital, FaceID ou Windows Hello diretamente no navegador.
* **Metas & Modo Privacidade:** Definição de teto de gastos por categoria com barras de alerta e botão para ocultar valores na tela.
* **Nuvem + Fallback Offline:** Sincronização em tempo real com **Supabase (PostgreSQL)**, backup/restauração em JSON e exportação de relatórios em CSV.

---

## 🛠️ Tecnologias Utilizadas

* **Front-end:** HTML5, Tailwind CSS, JavaScript (Vanilla) e Chart.js
* **Banco de Dados & Backend:** Supabase (PostgreSQL + REST API)
* **Inteligência Artificial:** Google Gemini 2.5 Flash API (Vision)
* **Segurança:** Web Authentication API (WebAuthn / Passkeys locais)
* **Hospedagem:** Cloudflare Workers
