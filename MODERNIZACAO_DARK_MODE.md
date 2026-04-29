# 🌙 Portal de Notícias - Dark Mode Futurista v2.0

## 📋 Resumo das Alterações

Este projeto foi completamente redesenhado com um tema **Dark Mode Futurista** com animações avançadas e efeitos visuais de impacto.

---

## ✨ Principais Características

### 🎨 Design Visual
- **Paleta Dark Cyberpunk:** Preto profundo (#0a0e27) com detalhes em neon ciano (#00d9ff), roxo (#7c3aed) e rosa (#ff006e)
- **Glassmorphism Avançado:** Efeito de vidro fosco com blur backdrop em navbar e cards
- **Gradientes Elegantes:** Transições suaves entre cores primárias e secundárias
- **Tipografia Premium:** Fonte Inter com espaçamento otimizado para leitura em tema escuro

### 🎬 Animações de Impacto
- **Fade In Up:** Entrada suave com movimento vertical para cards e elementos
- **Glow Pulse:** Pulsação de brilho neon em hover de cards
- **Slide In Right:** Deslizamento lateral com fade para listas e badges
- **Neon Flicker:** Efeito de cintilação de neon em títulos
- **Bounce In:** Entrada com efeito de bounce para botões
- **Flip:** Rotação 3D em badges e elementos interativos
- **Shimmer:** Efeito de brilho deslizante em elementos
- **Float Up:** Flutuação suave contínua em elementos destacados

### 🔧 Componentes Modernizados

#### Navbar
- Fundo semi-transparente com blur (20px)
- Efeito de shimmer em hover dos links
- Ícone da logo com drop-shadow neon
- Transições suaves e responsivas

#### Cards
- Borda gradiente neon em hover
- Imagem com overlay de gradiente
- Zoom e elevação em hover (translateY -8px)
- Título com gradiente de cor
- Sombra com glow neon

#### Botões
- Gradiente de cores primárias
- Efeito de shimmer ao passar o mouse
- Glow neon em hover
- Texto em maiúsculas com letter-spacing
- Escala 1.05 em hover

#### Badges
- Fundo com gradiente semi-transparente
- Borda neon com animação de cor
- Efeito de glow em hover
- Animação de entrada slide-in

#### Sidebar
- Headers com gradiente neon
- Links com indicador visual (▸) em hover
- Transição suave de cores
- Animação de entrada para cada item

#### Paginação
- Botões com borda neon
- Página ativa com gradiente e glow
- Efeito de hover com box-shadow neon
- Estados desabilitados com opacidade

#### Rodapé
- Gradiente de fundo escuro
- Borda superior neon
- Texto com transição de cor em hover

---

## 📁 Arquivos Modificados

### Novos Arquivos
- `css/animations.css` - Arquivo com todas as animações avançadas

### Arquivos Atualizados
- `css/modern-business.css` - Reescrito com tema dark e efeitos visuais
- `index.php` - Adicionado link para animations.css
- `category.php` - Adicionado link para animations.css
- `news-details.php` - Adicionado link para animations.css
- `search.php` - Adicionado link para animations.css
- `about-us.php` - Adicionado link para animations.css
- `contact-us.php` - Adicionado link para animations.css
- `admin/assets/css/variables.css` - Adicionadas variáveis CSS modernas
- `admin/assets/css/core.css` - Importação de variáveis e tipografia atualizada

---

## 🎯 Variáveis CSS Principais

```css
--bg-primary: #0a0e27          /* Fundo principal */
--bg-secondary: #0f1535        /* Fundo secundário */
--bg-card: #1a2240             /* Fundo dos cards */
--accent-primary: #00d9ff      /* Neon ciano */
--accent-secondary: #7c3aed    /* Roxo neon */
--accent-tertiary: #ff006e     /* Rosa neon */
--text-primary: #e0e7ff        /* Texto principal */
--text-secondary: #a5b4fc      /* Texto secundário */
```

---

## 🚀 Como Usar

1. **Substituir os arquivos CSS** no diretório do projeto
2. **Adicionar referência** ao `animations.css` em todas as páginas (já feito)
3. **Testar em diferentes navegadores** para garantir compatibilidade
4. **Ajustar cores** conforme necessário usando as variáveis CSS

---

## 🌐 Compatibilidade

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

---

## 📱 Responsividade

O design é totalmente responsivo com breakpoints em:
- **Desktop:** 1200px+
- **Tablet:** 768px - 1199px
- **Mobile:** até 767px

---

## 🎨 Customização

Para customizar as cores, edite as variáveis CSS em `:root`:

```css
:root {
    --accent-primary: #00d9ff;  /* Altere para sua cor preferida */
    --accent-secondary: #7c3aed;
    --accent-tertiary: #ff006e;
}
```

---

## 📝 Notas Técnicas

- Todas as animações usam `cubic-bezier` otimizado para performance
- Efeitos de blur usam `backdrop-filter` com fallback `-webkit-backdrop-filter`
- Scrollbar customizada em cores neon
- Suporte a `prefers-reduced-motion` pode ser adicionado se necessário

---

## 🔄 Versão Anterior

Se precisar reverter para a versão anterior, mantenha um backup dos arquivos CSS originais.

---

**Desenvolvido com ❤️ em Dark Mode** 🌙✨
