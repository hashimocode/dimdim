# 💰 DimDim — Minhas Finanças

Aplicação web leve e responsiva para controle financeiro pessoal, desenvolvida com foco em praticidade no dia a dia, sincronização em nuvem e automação com Inteligência Artificial.

🔗 **Acesse o projeto online:** [dimdim.ethan-hashimoto13.workers.dev](https://dimdim.ethan-hashimoto13.workers.dev)

---

## 🛠️ Tecnologias Utilizadas

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini_AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white)

---

## ✨ Funcionalidades

* **Dashboard Interativo:** Resumo mensal de receitas, despesas e saldo, com gráfico de rosca (Chart.js) e ranking de gastos por categoria.
* **Despesas Fixas & Parcelamento Automático:** Geração automática de parcelas divididas (`1/6`, `2/6`...) ou repetição de contas fixas para os meses seguintes.
* **Leitura de Notas e Comprovantes com IA:** Integração com a API do **Google Gemini Flash** para extrair automaticamente descrição, valor, data, categoria e conta a partir de fotos de cupons fiscais ou comprovantes Pix.
* **Autenticação Biométrica (WebAuthn):** Desbloqueio rápido usando impressão digital, FaceID ou Windows Hello diretamente no navegador.
* **Metas & Modo Privacidade:** Definição de teto de gastos por categoria com barras de alerta e botão para ocultar valores na tela.
* **Nuvem + Fallback Offline:** Sincronização em tempo real com **Supabase (PostgreSQL)**, backup/restauração em JSON e exportação de relatórios em CSV.

---

## 🚀 Como rodar localmente

1. Clone este repositório:
   ```bash
   git clone [https://github.com/hashimocode/dimdim.git](https://github.com/hashimocode/dimdim.git)
