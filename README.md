# 🛒 Identificador de Produtos por Visão Computacional

> Prova de conceito para identificação de produtos em tempo real utilizando webcam, TensorFlow.js e MobileNet, sem necessidade de treinamento de modelos.

![Preview](preview.png)

---

## ✨ Sobre

Esta aplicação demonstra uma abordagem simples para reconhecimento de produtos utilizando visão computacional diretamente no navegador.

Ao invés de treinar um modelo específico para cada produto, a aplicação utiliza a **MobileNet v2** como extrator de características (embeddings). Esses vetores são comparados em tempo real para identificar os produtos previamente cadastrados.

Todo o processamento acontece no navegador, sem envio de imagens para servidores.

---

## 🎯 Objetivo

Demonstrar como é possível criar um sistema simples de reconhecimento visual que pode servir como base para soluções como:

- Checkout inteligente
- Inventário automatizado
- Controle de estoque
- Auditoria de produtos
- Sistemas de autoatendimento

---

## 🚀 Funcionalidades

- Captura de vídeo pela webcam
- Cadastro de múltiplas amostras por produto
- Extração automática de embeddings com MobileNet
- Comparação por similaridade de vetores
- Identificação em tempo real
- Execução 100% no navegador
- Sem necessidade de treinamento de IA

---

## 🖥️ Tecnologias

### Front-end

- HTML5
- CSS3
- JavaScript (ES6)

### Visão Computacional

- TensorFlow.js
- MobileNet v2
- Canvas API
- WebRTC (getUserMedia)

### Algoritmo de identificação

- Extração de embeddings
- Similaridade por cosseno
- Múltiplas amostras por produto
- Classificação em tempo real

---

## ⚙️ Como executar

Não existe etapa de build.

Basta servir os arquivos estáticos utilizando qualquer servidor HTTP.

### Python

```bash
python3 -m http.server 8080
```

Depois acesse:

```
http://localhost:8080
```

---

## 📦 Como utilizar

### 1. Ligue a webcam

Clique em **Ligar Webcam**.

### 2. Cadastre os produtos

Posicione apenas um produto dentro da área amarela e capture entre **15 e 30 imagens**.

Repita para todos os produtos desejados.

### 3. Inicie a identificação

Clique em **Iniciar Identificação**.

A aplicação passará a reconhecer automaticamente os produtos cadastrados.

---

## 📁 Estrutura do projeto

```text
.
├── index.html
├── preview.png
└── README.md
```

---

## 📈 Fluxo da aplicação

```text
Webcam
   │
   ▼
Captura da imagem
   │
   ▼
MobileNet v2
(extração de embeddings)
   │
   ▼
Comparação por similaridade
   │
   ▼
Produto identificado
```

---

## ⚠️ Limitações

Esta é uma **prova de conceito (POC)** e possui algumas limitações conhecidas:

- Não realiza treinamento de um modelo próprio.
- Funciona melhor quando o produto está completamente visível.
- Mudanças extremas de iluminação podem afetar a precisão.
- Produtos muito semelhantes visualmente podem gerar falsos positivos.
- Não realiza detecção de objetos ou segmentação da imagem.
- Não identifica retirada ou movimentação de produtos.

---

## 💡 Possíveis evoluções

- Detecção automática de múltiplos produtos
- YOLO para localização dos objetos
- OCR para leitura de embalagens
- Banco de dados de produtos
- Persistência do cadastro
- Dashboard de inventário
- Integração com sistemas de checkout
- Suporte a múltiplas câmeras

---

## 📄 Licença

Este projeto foi desenvolvido para fins de estudo e demonstração.