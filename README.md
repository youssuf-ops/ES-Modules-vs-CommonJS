# 📦 ES Modules vs CommonJS - Guia Completo

> Um guia detalhado explicando as diferenças entre ES Modules e CommonJS, com exemplos práticos e aplicações no mundo real.

---

## 📚 O que são?

São **sistemas de módulos** - formas diferentes de **organizar e compartilhar código** entre arquivos.

| Sistema | Apelido | Quando surgiu | Onde roda |
|---------|---------|---------------|-----------|
| **CommonJS** | Jeito antigo | 2009 (Node.js) | Servidor (Node.js) |
| **ES Modules** | Jeito moderno | 2015 (ES6) | Navegador + Node.js |

---

## 📊 Comparação Rápida

| Característica | CommonJS | ES Modules |
|----------------|----------|------------|
| **Sintaxe** | `require()` / `module.exports` | `import` / `export` |
| **Quando surgiu** | 2009 (Node.js) | 2015 (ES6) |
| **Onde roda** | Node.js (servidor) | Navegador + Node.js |
| **Carregamento** | Síncrono (bloqueia) | Assíncrono (não bloqueia) |
| **Padrão atual** | Antigo | **MODERNO** ✅ |
| **TypeScript** | Suportado | Suportado |

---

## 📝 Exemplos Práticos

### 🔴 CommonJS (jeito antigo)

**arquivo.js - Exportando**
```javascript
// CommonJS - Exportando
const nome = "João";
const idade = 28;

function saudacao() {
  return `Olá, ${nome}!`;
}

// Exportar
module.exports = {
  nome,
  idade,
  saudacao
}; 

outro.js - Importando 
// CommonJS - Importando
const { nome, idade, saudacao } = require('./arquivo.js');

console.log(nome);        // "João"
console.log(idade);       // 28
console.log(saudacao());  // "Olá, João!" 

🟢 ES Modules (jeito moderno) 
arquivo.js - Exportando 
// ES Modules - Exportando
export const nome = "João";
export const idade = 28;

export function saudacao() {
  return `Olá, ${nome}!`;
}

// Export default (apenas um por arquivo)
export default function mensagem() {
  return "Mensagem padrão";
} 

outro.js - Importando 
// ES Modules - Importando
import mensagem, { nome, idade, saudacao } from './arquivo.js';

console.log(nome);        // "João"
console.log(idade);       // 28
console.log(saudacao());  // "Olá, João!"
console.log(mensagem());  // "Mensagem padrão" 

🔍 Diferenças Detalhadas
1. Sintaxe 
CommonJS	ES Modules
const x = require('./modulo')	import x from './modulo'
module.exports = { x, y }	export { x, y }
exports.x = 10	export const x = 10 

2. Carregamento (Síncrono vs Assíncrono)
CommonJS - Síncrono (bloqueia) 
// 🔴 CommonJS - Carrega na hora, bloqueia
console.log('1 - Antes');
const modulo = require('./modulo.js'); // ⏳ ESPERA carregar
console.log('2 - Depois'); // Só executa depois de carregar 

ES Modules - Assíncrono (não bloqueia) 
// 🟢 ES Modules - Carrega de forma assíncrona
console.log('1 - Antes');
import modulo from './modulo.js'; // 🔄 Carrega em background
console.log('2 - Depois'); // Executa imediatamente 

3. Onde cada um é usado
Contexto	CommonJS	ES Modules
Node.js (servidor)	✅ Padrão antigo	✅ Padrão novo (com "type": "module")
Navegador	❌ Não funciona	✅ Funciona (com <script type="module">)
React / Vite	❌ Não	✅ SIM (padrão)
Next.js	✅ Suportado	✅ Recomendado
Express.js	✅ Padrão	✅ Suportado 

🎯 Aplicabilidade Prática
1. No Front-End (React, Vite, Next.js)
USE SEMPRE ES MODULES ✅ 
// ✅ Correto - ES Modules
import React from 'react';
import { useState } from 'react';
import Button from './components/Button';

export default function App() {
  // ...
} 
Por quê?

✅ Navegadores modernos suportam

✅ Vite e React usam por padrão

✅ Melhor performance (carregamento assíncrono)

✅ Tree-shaking (remove código não usado) 

2. No Back-End (Node.js)
VOCÊ PODE USAR OS DOIS

Opção 1: CommonJS (padrão do Node.js) 
// ✅ CommonJS (padrão)
const express = require('express');
const app = express();

module.exports = app; 
Opção 2: ES Modules (precisa configurar) 
// ✅ ES Modules (com "type": "module" no package.json)
import express from 'express';
const app = express();

export default app; 

3. No projeto Vite + React
package.json 
{
  "type": "module",  // ✅ Diz para usar ES Modules
  "scripts": {
    "dev": "vite"
  }
} 
🧠 Analogia para entender
CommonJS é como ir ao supermercado:

Você pega o carrinho (require) e vai direto no corredor

Pega o produto (modulo) e volta

Síncrono - você só continua depois de pegar o produto

ES Modules é como fazer compras online:

Você faz o pedido (import)

Continua fazendo outras coisas (assíncrono)

O produto chega quando estiver pronto 

🔄 Como configurar ES Modules no Node.js
1. No package.json 
{
  "type": "module"  // ✅ Ativa ES Modules
} 

2. Ou usar extensão .mjs 
// arquivo.mjs - ES Modules
import express from 'express'; 
3. Ou usar .cjs para CommonJS 
// arquivo.cjs - CommonJS
const express = require('express'); 

📊 Tabela de Compatibilidade
Ferramenta	CommonJS	ES Modules
Node.js (padrão)	✅	❌ (precisa configurar)
Node.js (com "type": "module")	❌	✅
Navegador	❌	✅
React	❌	✅
Vite	❌	✅
Webpack	✅	✅
TypeScript	✅	✅

🎯 Quando usar cada um
Quando usar CommonJS:
🔴 Projetos Node.js antigos

🔴 Scripts de configuração (webpack, etc)

🔴 Quando você precisa de require dinâmico

Quando usar ES Modules:
🟢 TUDO NOVO (React, Vite, Next.js)

🟢 Front-End

🟢 Projetos modernos

🟢 Quando você quer código futuro 

📚 Como saber qual usar?
Perguntas para se fazer:
Pergunta	Resposta	Decisão
É Front-End (React, Vue, etc)?	✅ Sim	ES Modules
É Node.js moderno?	✅ Sim	ES Modules
É Node.js antigo (sem config)?	✅ Sim	CommonJS
Vai rodar no navegador?	✅ Sim	ES Modules 

🧪 Exercício Prático
1. Crie um arquivo com CommonJS
math.js 

// math.js - CommonJS
function soma(a, b) {
  return a + b;
}

function multiplica(a, b) {
  return a * b;
}

module.exports = {
  soma,
  multiplica
}; 

index.js 
// index.js - CommonJS
const { soma, multiplica } = require('./math.js');

console.log(soma(2, 3));        // 5
console.log(multiplica(2, 3));  // 6 

2. Crie um arquivo com ES Modules
math.js 
// math.js - ES Modules
export function soma(a, b) {
  return a + b;
}

export function multiplica(a, b) {
  return a * b;
} 

index.js 

// index.js - ES Modules
import { soma, multiplica } from './math.js';

console.log(soma(2, 3));        // 5
console.log(multiplica(2, 3));  // 6 

💡 Resumo Final
Aspecto	CommonJS	ES Modules
Sintaxe	require()	import
Export	module.exports	export
Carregamento	Síncrono	Assíncrono
Node.js	✅ Padrão	✅ Com "type": "module"
Navegador	❌	✅
React/Vite	❌	✅
Status	Antigo	Moderno ✅ 

📚 Recursos
Documentação Node.js - Modules

Documentação ES Modules

TypeScript Modules

👨‍💻 Autor
Youssuf

GitHub: @youssuf-ops

<div align="center"> <sub>Feito com ❤️ por Youssuf</sub> <br> <sub>⭐ Se este guia te ajudou, deixe uma estrela! ⭐</sub> </div> ```