# Spec — Landing Page Costa Cavalcanti Advocacia

**Data:** 2026-05-14  
**Projeto:** Landing Page — Salário Maternidade  
**Stack:** HTML + CSS + JS puro  
**Deploy:** Cloudflare Pages (link público + CDN global)

---

## Objetivo

Converter visitantes em contatos via WhatsApp para o serviço de Salário Maternidade do escritório Costa Cavalcanti Advocacia. Público-alvo: gestantes e mães de todas as situações trabalhistas, incluindo desempregadas.

---

## Requisitos Técnicos

- **Responsivo:** mobile-first, funciona em todos os tamanhos de tela
- **Deploy:** Cloudflare Pages — link público para compartilhamento
- **Meta Ads:** compatível com tráfego pago Facebook/Instagram
- **Open Graph:** tags para preview ao compartilhar link
- **Meta Pixel:** integrado para rastreamento de conversões
- **WhatsApp:** botão flutuante + botões internos com mensagem pré-preenchida
- **Vídeo:** background silencioso em loop com texto animado sobreposto

---

## Estrutura da Página

### 1. Hero (topo)
- Sem navbar/cabeçalho
- Foto de gestante sorrindo (Pexels 3662847)
- **Topo:** "Você é mãe?" — amarelo, fonte grande (2.2rem), sobre a foto
- **Baixo:** "Você pode ter direito ao Salário Maternidade" — branco + amarelo
- Subtexto: gestantes desempregadas também podem ter direito
- Botão WhatsApp verde

### 2. Seção de Vídeo
- Vídeo `video-gestantes.mp4` em loop silencioso como fundo
- Overlay roxo gradiente
- Texto animado (fadeUp):
  - "Gestantes desempregadas também podem ter direito!"
  - Até 4 meses · mais de R$ 7.000
  - Botão "Descubra seu direito — é gratuito"

### 3. FAQ Dinâmico
4 perguntas com accordion (abre/fecha):
1. O que é o Salário Maternidade?
2. Quem tem direito?
3. Qual o valor do Salário Maternidade?
4. Como funciona o recebimento?

Cada resposta termina com botão: **"💬 Quero Pedir o Salário Maternidade →"**  
Link: `https://wa.me/5582991814407?text=Olá! Quero pedir o Salário Maternidade.`

### 4. Quem Pode se Enquadrar
Lista com ícones:
- Mãe com carteira assinada (CLT)
- Autônoma ou MEI
- Dona de casa que contribui com o INSS
- Agricultora / trabalhadora rural
- Gestantes desempregadas

Aviso: "Cada situação é diferente. Nossa equipe analisa o seu caso individualmente, sem compromisso."

### 5. Como Funciona (3 passos)
Fundo roxo com timeline vertical:
1. Consulta gratuita
2. Análise do caso
3. Orientação completa

### 6. CTA Final
Fundo branco, botão WhatsApp verde.

### 7. Rodapé
Fundo azul marinho (#1a2a4a), logo CSS (CC monograma prata), Instagram @costacavalcantiadvogados.

### 8. Botão Flutuante
WhatsApp fixo no canto inferior direito, animação pulse verde.

---

## Paleta de Cores

| Elemento | Cor |
|---|---|
| Primária | `#5a1472` (roxo) |
| Secundária | `#9b3fad` (lilás) |
| Destaque | `#ffe082` (amarelo dourado) |
| WhatsApp | `#25D366` (verde) |
| Fundo navbar/rodapé | `#1a2a4a` (azul marinho) |
| Logo prata | `#d0e0f0` → `#9aaabb` (gradiente) |

---

## Meta / Social

### Open Graph (compartilhamento)
```html
<meta property="og:title" content="Você é mãe? Descubra seu direito ao Salário Maternidade" />
<meta property="og:description" content="Gestantes e mães podem ter direito ao Salário Maternidade pelo INSS — mesmo desempregadas. Consulta gratuita." />
<meta property="og:image" content="[URL da imagem da gestante]" />
<meta property="og:url" content="[URL do Cloudflare Pages]" />
<meta property="og:type" content="website" />
```

### Meta Pixel
- Evento `PageView` no carregamento
- Evento `Contact` ao clicar em qualquer botão WhatsApp
- ID do Pixel: a ser fornecido pelo cliente

---

## WhatsApp

- **Número:** +55 82 99181-4407
- **Mensagem padrão:** `Olá! Quero pedir o Salário Maternidade.`
- **URL:** `https://wa.me/5582991814407?text=Ol%C3%A1!%20Quero%20pedir%20o%20Sal%C3%A1rio%20Maternidade.`

---

## Deploy — Cloudflare Pages

1. Push do código para repositório GitHub
2. Conectar ao Cloudflare Pages (gratuito)
3. Link gerado: `https://costacavalcanti-maternidade.pages.dev` (ou domínio próprio)
4. CDN global — carregamento rápido em qualquer lugar do Brasil

---

## Arquivos do Projeto

```
landpage-costa-cavalcanti/
├── index.html          # Página principal
├── logo.png            # Logo original
├── video-gestantes.mp4 # Vídeo de fundo
└── docs/
    └── superpowers/
        └── specs/
            └── 2026-05-14-landpage-costa-cavalcanti-design.md
```
