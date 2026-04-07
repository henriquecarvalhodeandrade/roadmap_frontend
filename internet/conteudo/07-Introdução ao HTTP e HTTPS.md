# Introdução ao HTTP e HTTPS

HTTP e HTTPS (Hypertext Transfer Protocol Secure) são dois dos protocolos mais importantes utilizados em aplicações baseadas na internet.

## HTTP: Hypertext Transfer Protocol

HTTP é o protocolo fundamental da web:

- Quando você visita um site, seu cliente (navegador como Chrome, Firefox, Edge) envia uma solicitação HTTP ao servidor da aplicação.
- Essa requisição pode ser para a página inicial, página de login ou qualquer outro recurso.
- O servidor responde com uma resposta HTTP contendo os dados solicitados (conteúdo da página, dados, etc).
- Assim ocorre toda a comunicação cliente-servidor que experimentamos ao navegar na web.

## HTTPS: HTTP Seguro

A principal diferença entre HTTP e HTTPS é a **criptografia dos dados**:

- HTTPS utiliza protocolos SSL/TLS para criptografar toda a comunicação entre cliente e servidor.
- Sites que usam HTTPS são significativamente mais seguros que aqueles usando apenas HTTP.
- Dados protegidos pelo HTTPS incluem:
  - Credenciais de login (usuário e senha)
  - Informações de pagamento (cartões de crédito, dados bancários)
  - Outros dados pessoais e sensíveis

## Como Identificar HTTPS

Para verificar se um site está utilizando protocolo seguro, procure por:

- As iniciais "https://" (em vez de "http://") na barra de endereço do navegador.
- Um ícone de cadeado ao lado da URL, indicando uma conexão segura.

Esses indicadores garantem que sua comunicação com o servidor está protegida por criptografia.
