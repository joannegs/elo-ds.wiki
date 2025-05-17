# Como utilizar o `eloDS` (Design System) em projetos React

Este guia documenta **passo a passo** como utilizar o design system `eloDS` em projetos React, separando os casos de uso para:

- [x] Projetos React com **Next.js**
- [x] Projetos **React puro** (sem Next.js)]

## ✅ Requisitos prévios

Antes de começar, certifique-se de que seu projeto possui:

- `tailwindcss` instalado
- `postcss` configurado

Essas ferramentas são essenciais porque o `eloDS` é baseado em Tailwind CSS para os estilos utilitários e usa PostCSS para processar os arquivos CSS de forma compatível.

---

## 🧩 Uso em projetos com Next.js

### 1. Instalação do projeto base
Crie um novo projeto com Next.js (caso ainda não tenha):

```bash
npx create-next-app@latest nome-do-projeto --typescript --tailwind
cd nome-do-projeto
```

O comando acima cria a estrutura de um projeto Next.js já com Tailwind e TypeScript.

### 2. Instale o elo-ds
`npm install elo-ds`

Adiciona os componentes do design system ao seu projeto, tornando-os disponíveis para importação.

### 3. Ajuste o next.config.ts
Habilite o transpile do pacote do design system:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  transpilePackages: ['elo-ds'],
};

export default nextConfig;
```
Como elo-ds é um pacote externo com código que pode não estar em ES5, o Next precisa transpilar esse pacote para garantir compatibilidade com o ambiente de execução.

### 4. Ajuste o tailwind.config.ts
Importe o tema base do eloDS e configure o content corretamente:

```ts
import type { Config } from 'tailwindcss';
import { EloTailwindBaseConfig } from "./node_modules/elo_ds/styles/tailwind.base.config";

const config: Config = {
  content: [
    './app/**/*.{js,ts,jsx,tsx,mdx}',
    './node_modules/elo_ds/dist/**/*.{js,ts,jsx,tsx}',
  ],
  ...EloTailwindBaseConfig,
  plugins: [],
};

export default config;
```

O array `content` garante que o Tailwind escaneie os arquivos corretos para gerar os utilitários CSS. O EloTailwindBaseConfig inclui os presets de estilo do eloDS que definem o tema, espaçamentos, fontes e cores.

### 5. Configure o postcss.config.mjs

```ts
const config = {
  plugins: {
    tailwindcss: {},
  },
};

export default config;
```

Esta configuração diz ao PostCSS para aplicar os estilos do Tailwind, o que é necessário para que os estilos utilitários funcionem corretamente no build.


---

## 🧩 Uso em projetos com React puro
### 1. Crie um novo projeto

```bash
npx create-react-app nome-do-projeto --template typescript
cd nome-do-projeto
``` 
Cria uma base sólida com suporte a TypeScript, fundamental para melhor experiência com o eloDS, que usa tipagem para seus componentes.

### 2. Instale o Tailwind, PostCSS e o eloDS

```bash
npm install -D tailwindcss postcss
npm install elo-ds
```
Torna possível a estilização via Tailwind (dependência do eloDS) e adiciona o design system ao projeto.

### 3. Crie e configure o tailwind.config.ts
```ts
import type { Config } from 'tailwindcss';
import { EloTailwindBaseConfig } from "./node_modules/elo_ds/styles/tailwind.base.config";

const config: Config = {
  content: [
    './src/**/*.{js,ts,jsx,tsx}',
    './node_modules/elo_ds/dist/**/*.{js,ts,jsx,tsx}',
  ],
  ...EloTailwindBaseConfig,
  plugins: [],
};

export default config;
```

Permite que o Tailwind gere estilos com base nos arquivos do projeto e do design system. Também aplica as configurações de tema definidas no eloDS.

### 4. Crie o postcss.config.mjs
```ts
const config = {
  plugins: {
    tailwindcss: {},
  },
};

export default config;
```
Informa ao PostCSS que Tailwind deve ser executado como plugin de pós-processamento, essencial para aplicar os estilos.

### 5. Importe os estilos no index.css
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```
E no index.tsx:
```tsx
import './index.css';
```

Sem essa importação, o CSS gerado pelo Tailwind (incluindo o que vem do eloDS) não será carregado na aplicação.

--- 

### 6. Utilize os componentes
```tsx
import { EloButton } from 'elo-ds';

function App() {
  return <EloButton>Botão do eloDS</EloButton>;
}
```
Os componentes agora estão disponíveis no projeto e prontos para uso.
