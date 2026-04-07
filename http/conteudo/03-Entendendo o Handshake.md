# Entendendo o Handshake

O Handshake, ou aperto de mão, é basicamente um acordo que nossos dispositivos, navegadores e redes fazem para que os protocolos funcionem e tudo aconteça conforme o esperado.

## Como é Feito o Handshake?

### Estabelecimento da Conexão

Primeiro o navegador se comunica com o servidor do site que você está acessando. Então os dois realizam uma conexão segura para a transmissão de mensagens.

Mas antes de tudo isto, eles precisam concordar em como se comunicar de forma segura. Por isso, quando uma das partes não concorda com o handshake, seu navegador irá avisar que a conexão não é segura.

### Indicadores de Segurança

- Quando a conexão é segura, o navegador coloca um ícone de cadeado visível na URL.
- Quando a conexão não é segura, o navegador exibe um aviso apropriado.

## Handshake na Prática

### Etapa 1: Cliente Envia Propostas de Segurança

O navegador envia uma lista contendo:

- Versões de protocolos SSL/TLS suportadas
- Algoritmos de criptografia disponíveis
- Uma chave de compartilhamento

Esse conjunto de dados é chamado de **Cipher Suite**.

### Etapa 2: Servidor Responde

O servidor:

1. Aceita a proposta do cliente
2. Envia a chave de compartilhamento
3. Envia um certificado verificando sua identidade

### Etapa 3: Verificação do Certificado

O cliente verifica o certificado para confirmar que o servidor é autêntico.

### Etapa 4: Troca de Mensagens Criptografadas

Os dois lados enviam uma mensagem criptografada para ser desvendada com suas chaves compartilhadas, provando que ambos os lados da conexão são capazes de se comunicar de forma segura.

### Etapa 5: Session Keys Estabelecidas

Assim são criadas as conexões seguras, e essas chaves são chamadas de **Session Keys**.
