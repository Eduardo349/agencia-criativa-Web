# Agência Criativa Web

Projeto desenvolvido como parte do curso da EBAC com foco na organização de código utilizando SASS (SCSS), estrutura modular e boas práticas de desenvolvimento front-end.

---

## 📌 Sobre o Projeto

A Agência Criativa Web é um site institucional fictício criado para apresentar serviços digitais de uma agência moderna.

O projeto utiliza:

- HTML5
- SASS (SCSS)
- Estrutura modular com @use
- Variáveis e mixins
- Metodologia BEM
- CSS compilado

---

## 🚀 Como rodar o projeto localmente

### 1️⃣ Clonar o repositório

```bash
git clone https://github.com/Eduardo349/agencia-criativa-web.git


# 2️⃣ Acessar a pasta do projeto

cd agencia-criativa-web

## 3️⃣ Instalar o SASS (caso não tenha)

npm install -g sass

### 4️⃣ Compilar o SASS

sass scss/estilos.scss css/estilos.css

Ou para compilar automaticamente:

sass --watch scss/estilos.scss:css/estilos.css

#5️⃣ Abrir o projeto

Basta abrir o arquivo:

index.html

no navegador.


## 🌍 Deploy / Versão Online

O projeto pode ser acessado online via GitHub Pages.

Para ativar o GitHub Pages:

 1. Vá em Settings

 2. Clique em Pages

 3. Em "Branch", selecione

* main

* /root

 4. Clique em Save

Após ativar, o projeto ficará disponível em:

https://Eduardo349.github.io/agencia-criativa-web/


### 🧩 Estrutura do Projeto

agencia-criativa-web/
│
├── index.html
├── css/
│   └── estilos.css
│
├── scss/
│   ├── _variaveis.scss
│   ├── _mixins.scss
│   ├── _base.scss
│   ├── _layout.scss
│   ├── _componentes.scss
│   └── estilos.scss


# 💼 Serviços Apresentados no Projeto

O site apresenta os seguintes serviços fictícios:

 🎨 Branding e Identidade Visual
 💻 Desenvolvimento Web
 📊 SEO e Marketing Digital
 🧠 Arte Digital / NFT
 🎧 Atendimento e Suporte

Cada serviço é apresentado com layout moderno, estética minimalista e estrutura escalável utilizando SASS.


## 📚 Objetivo Acadêmico

 * Este projeto teve como objetivo:
 * Aplicar organização com SCSS modular
 * Utilizar variáveis e mixins
 * Trabalhar com operadores matemáticos no SASS
 * Compilar CSS corretamente
 * Estruturar um repositório profissional no GitHub