# Contador de Palavras - CLI em Node.js

CLI em Node.js para contar palavras em arquivos de texto e gerar relatórios automatizados.

## Descrição

Este projeto é um aplicativo de linha de comando (CLI) desenvolvido em **Node.js**, que permite processar arquivos de texto para contar palavras e gerar um relatório com o resultado.  

### Funcionalidades principais:
- Recebe um arquivo de texto como entrada e conta todas as palavras presentes nele.
- Gera um arquivo de saída (`resultado.txt`) em uma pasta de destino especificada.
- Cria automaticamente o diretório de destino caso não exista.
- Tratamento de erros e mensagens amigáveis no console com cores, usando **chalk**.
- Suporte a caminhos relativos ou absolutos para arquivos de entrada e saída.
- CLI configurável usando **commander.js** para facilitar a execução de comandos.

## Tecnologias utilizadas
- Node.js
- Commander.js (CLI)
- Chalk (cores no console)
- FS e Path (manipulação de arquivos e diretórios)
- Modularização de funções (helpers e tratamento de erros)


