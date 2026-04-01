# 🚀 ViralCut

**ViralCut** é uma aplicação web que utiliza IA para identificar automaticamente o trecho mais viral de um vídeo, com base na transcrição do conteúdo.

A ideia é simples: você envia um vídeo, a IA analisa o conteúdo e retorna o corte mais engajante — pronto para redes sociais.

---

## ✨ Funcionalidades

- 🔑 Inserção de API Key do Gemini
- 📤 Upload de vídeos via Cloudinary
- 🧠 Análise automática da transcrição com IA
- ✂️ Identificação do momento mais viral (30s a 60s)
- 🎬 Renderização automática do corte
- ⚡ Interface moderna com animações (GSAP + Tailwind)

---

## 🧠 Como funciona

1. O usuário insere sua API Key do Gemini
2. Faz upload de um vídeo
3. O Cloudinary processa o vídeo e gera a transcrição
4. O sistema busca automaticamente a transcrição
5. A IA (Gemini) analisa o texto e identifica o melhor trecho
6. O vídeo é recortado dinamicamente via URL
7. O corte viral é exibido na tela

---

## 🛠️ Tecnologias utilizadas

- **Frontend**
  - HTML5
  - TailwindCSS
  - JavaScript (Vanilla)

- **Bibliotecas**
  - GSAP (animações)
  - Lucide Icons (ícones)
  - Cloudinary Upload Widget

- **APIs**
  - Gemini API (IA para análise de conteúdo)
  - Cloudinary (upload, transcrição e manipulação de vídeo)

---

## ⚙️ Configuração

### 1. Clone o repositório
```bash
git clone https://github.com/seu-usuario/viralcut.git
cd viralcut
