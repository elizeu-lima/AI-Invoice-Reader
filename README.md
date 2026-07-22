# 📄 AI Invoice Reader

![n8n](https://img.shields.io/badge/n8n-Automation-EA4B71)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-yellow)
![REST API](https://img.shields.io/badge/API-REST-green)
![License](https://img.shields.io/badge/license-MIT-green)

---

# 📖 Sobre o Projeto

O **AI Invoice Reader** é uma automação inteligente desenvolvida com **n8n** e **Google Gemini AI**, capaz de analisar documentos em PDF utilizando Inteligência Artificial.

A aplicação recebe um documento através de um Webhook, envia o arquivo diretamente para o Google Gemini, interpreta o conteúdo e retorna um JSON estruturado contendo todas as informações relevantes encontradas no documento.

O projeto demonstra como integrar automação de processos, Inteligência Artificial multimodal e APIs REST para automatizar a leitura de documentos fiscais.

---

# 🎯 Objetivos

- Automatizar a leitura de documentos PDF
- Extrair informações importantes utilizando IA
- Eliminar digitação manual
- Demonstrar integração entre n8n e Google Gemini
- Criar uma base para sistemas de OCR Inteligente

---

# ✨ Funcionalidades

- Upload de documentos PDF
- Recebimento via Webhook
- Processamento com Google Gemini
- Extração automática de informações
- Conversão da resposta para JSON
- API REST
- Resposta estruturada
- Workflow totalmente automatizado

---

# 🏗 Arquitetura

```
Cliente

↓

Webhook

↓

Google Gemini

↓

JavaScript

↓

Resposta JSON
```

---

# 🔄 Workflow

O fluxo desenvolvido no n8n possui quatro etapas principais.

```
Webhook

↓

Analyze Document

↓

Code (JavaScript)

↓

Respond to Webhook
```

> **Imagem do Workflow**

```md
![Workflow](./img/workflow.png)
```

---

# 🛠 Tecnologias utilizadas

## Automação

- n8n

## Inteligência Artificial

- Google Gemini API

## Linguagem

- JavaScript

## Comunicação

- REST API
- JSON
- HTTP

## Testes

- Postman

## Versionamento

- Git
- GitHub

---

# 📂 Estrutura do Projeto

```
AI-Invoice-Reader

│
├── README.md
├── workflow.json
│
├── img
│     workflow.png
│     postman.png
│
└── docs
```

---

# 🚀 Funcionamento

O usuário envia um PDF utilizando uma requisição HTTP.

O documento é recebido pelo Webhook.

O Google Gemini realiza a leitura do documento.

O JavaScript converte a resposta da IA em um JSON válido.

O resultado é devolvido ao cliente.

---

# 📥 Entrada

O documento é enviado utilizando **multipart/form-data**.

Exemplo no Postman:

```
POST

Body

form-data

documento → Arquivo PDF
```

---

# 📤 Saída

Exemplo de resposta.

```json
{
    "sucesso": true,
    "dados": {
        "tipo_documento": "Nota Fiscal Eletrônica",
        "empresa": "SOLOMON COMERCIO DE PRODUTOS DIVERSIFICADOS LTDA",
        "cnpj": "36.625.729/0001-09",
        "numero_documento": "000.250.069",
        "data_emissao": "21/07/2026",
        "valor_total": "32,46",
        "forma_pagamento": null,
        "itens": [
            {
                "codigo": "Lamp abjpq",
                "descricao": "Lampada Abajur Luminaria De mesa",
                "quantidade": 1,
                "valor_unitario": "32,46",
                "valor_total": "32,46"
            }
        ],
        "observacoes": "..."
    }
}
```

---

# 🧠 Prompt utilizado

O Google Gemini recebe um prompt semelhante ao seguinte.

```
Você é um especialista em análise de documentos fiscais.

Analise cuidadosamente o documento enviado.

Extraia todas as informações encontradas.

Retorne SOMENTE um JSON válido.

Formato:

{
  "tipo_documento":"",
  "empresa":"",
  "cnpj":"",
  "numero_documento":"",
  "data_emissao":"",
  "valor_total":"",
  "forma_pagamento":"",
  "itens":[],
  "observacoes":""
}

Caso algum campo não exista, utilize null.

Não escreva explicações.

Não utilize markdown.
```

---

# ⚙ Como configurar

## 1. Instalar o n8n

```bash
npm install -g n8n
```

Executar

```bash
n8n
```

Interface

```
http://localhost:5678
```

---

## 2. Criar uma API Key

Criar uma chave no Google AI Studio.

Adicionar a credencial no n8n.

---

## 3. Configurar o Google Gemini

Resource

```
Document
```

Operation

```
Analyze Document
```

Input Type

```
Binary File(s)
```

Input Data Field

```
documento
```

Modelo utilizado

```
gemini-2.5-pro
```

---

# 🧪 Testes

Todos os testes foram realizados utilizando o Postman.

Upload do documento:

```md
![Upload](./img/postman-upload.png)
```

Resultado:

```md
![Resultado](./img/postman-response.png)
```

---

# 🖥 Desenvolvimento

Todo o projeto foi desenvolvido localmente utilizando:

- Visual Studio Code
- n8n Desktop
- Google Gemini
- Postman
- Git
- GitHub

---

# 🧩 Principais desafios

## Upload de arquivos

Foi necessário trabalhar com arquivos enviados utilizando **multipart/form-data**.

---

## Dados Binários

O n8n separa informações JSON dos arquivos binários.

Foi necessário utilizar o campo:

```
binary.documento
```

---

## Integração com IA

Foi utilizada a operação nativa **Analyze Document** do Google Gemini para processar documentos PDF.

---

## Conversão para JSON

O Gemini retorna um JSON em formato de texto.

Foi utilizado JavaScript para interpretar a resposta.

```javascript
JSON.parse()
```

---

## Tratamento da Resposta

Foi desenvolvido um script para remover qualquer formatação desnecessária e retornar apenas os dados úteis ao consumidor da API.

---

# 📚 Conhecimentos aplicados

- Webhooks
- APIs REST
- Google Gemini
- Inteligência Artificial Multimodal
- OCR Inteligente
- PDF Processing
- JavaScript
- JSON
- JSON.parse()
- Automação com n8n
- Upload de Arquivos
- Manipulação de Dados Binários

---

# 🚀 Possíveis melhorias

- PostgreSQL
- Histórico de documentos
- Dashboard
- Pesquisa por CNPJ
- Pesquisa por período
- Upload de imagens JPG
- Upload de PNG
- OCR para boletos
- OCR para recibos
- OCR para contratos
- Exportação CSV
- Exportação Excel
- Integração com Amazon S3
- Integração com Google Drive
- Integração com Supabase

---

# 🌎 Publicação em Produção

O projeto pode ser publicado utilizando:

- Docker
- Railway
- Render
- VPS Ubuntu
- AWS EC2

Arquitetura sugerida:

```
Cliente

↓

API

↓

n8n

↓

Google Gemini

↓

Resposta JSON
```

---

# 💼 Aplicações

- ERP
- Financeiro
- Contabilidade
- Compras
- Fiscal
- OCR Inteligente
- Gestão Documental
- Automatização de Processos
- Extração de Dados

---

# 👨‍💻 Autor

**Elizeu Lima**

Analista de Desenvolvimento de Sistemas

Pós-graduado em Gestão Ágil e Qualidade de Software

AWS Certified Cloud Practitioner

Estudante de Inteligência Artificial, Cloud Computing, Desenvolvimento de Software e Automação de Processos.

![Workflow](./img/text.png)
---

# ⭐ Gostou do projeto?

Se este projeto foi útil, deixe uma ⭐ no repositório.

Contribuições, sugestões e melhorias são sempre bem-vindas!