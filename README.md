# Gerador de QR Code customizável

Gera QR Codes de texto ou link direto no navegador, com cores, formato dos módulos, logo e tamanho ajustáveis, e baixa o resultado em PNG.

**Teste online:** [devfernandes.com.br/projetos/geradorQr/](https://devfernandes.com.br/projetos/geradorQr/)

![Tela do projeto](docs/tela.webp)

## Funcionalidades

- QR Code gerado enquanto você digita.
- Cor dos módulos e do fundo.
- Módulos quadrados ou redondos.
- Logo personalizado no centro.
- Tamanho de 100 a 600 px e nível de correção de erros.
- Download em PNG.
- Layout responsivo: formulário e prévia lado a lado no computador e empilhados no celular.

## Tecnologias

HTML, CSS, JavaScript, Bootstrap 5 e a biblioteca [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) para montar o código.

## Como rodar

Baixe o repositório e abra o `index.html` no navegador. Se algum recurso não carregar, sirva a pasta com um servidor simples, por exemplo `python -m http.server`, e acesse `http://localhost:8000`.

Faz parte do meu portfólio: [devfernandes.com.br](https://devfernandes.com.br/#projetos).
