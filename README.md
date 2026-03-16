# 🎬 AluraPlay - Requisições com JavaScript

Projeto desenvolvido durante o curso da **Alura**, com foco em **JavaScript moderno**, consumo de APIs e manipulação do DOM.

A aplicação simula uma plataforma de vídeos onde é possível listar, buscar e cadastrar novos vídeos utilizando uma API fake com **json-server**.

---

## 🚀 Funcionalidades

* 📺 Listagem de vídeos vindos da API
* 🔍 Busca de vídeos por título
* ➕ Cadastro de novos vídeos
* 🌐 Consumo de API utilizando **Fetch API**
* ⚡ Uso de **async/await** para requisições assíncronas
* 🧩 Organização do código em **módulos JavaScript**

---

## 🛠️ Tecnologias utilizadas

* **HTML5**
* **CSS3**
* **JavaScript (ES6+)**
* **Fetch API**
* **json-server**

---

## 📂 Estrutura do projeto

```
aluraplay-requisicoes
│
├── css
├── img
├── js
│   ├── conectaApi.js
│   ├── mostrarVideos.js
│   ├── buscarVideos.js
│
├── pages
│   └── enviar-video.html
│
├── db.json
└── index.html
```

---

## ⚙️ Como executar o projeto

### 1️⃣ Clonar o repositório

```bash
git clone https://github.com/diegoandradelr/aluraplay-requisicoes.git
```

### 2️⃣ Acessar a pasta do projeto

```bash
cd aluraplay-requisicoes
```

### 3️⃣ Instalar o json-server (caso não tenha)

```bash
npm install -g json-server
```

### 4️⃣ Iniciar o servidor fake

```bash
json-server --watch db.json
```

A API ficará disponível em:

```
http://localhost:3000/videos
```

### 5️⃣ Abrir o projeto

Abra o arquivo **index.html** utilizando a extensão **Live Server** no VS Code.

---

## 🧠 Aprendizados

Durante o desenvolvimento deste projeto foram praticados conceitos importantes do JavaScript moderno:

* Requisições HTTP com **fetch**
* Manipulação do **DOM**
* Programação assíncrona com **async/await**
* Tratamento de erros com **try/catch**
* Organização de código utilizando **módulos ES**

---

## 📌 Observação

Este projeto utiliza **json-server** para simular uma API local.
Por esse motivo, o servidor precisa estar rodando para que a aplicação funcione corretamente.

---

## 👨‍💻 Autor

Desenvolvido por **Diego Andrade**
Projeto criado para fins de estudo e prática em desenvolvimento frontend.

