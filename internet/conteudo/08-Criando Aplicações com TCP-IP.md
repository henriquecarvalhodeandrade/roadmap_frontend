# Criando Aplicações com TCP/IP

TCP/IP é o protocolo de comunicação que funciona nos bastidores de toda aplicação conectada à internet. Ele fornece ordem, confiabilidade e verificação de erro na entrega de dados entre aplicações executadas em diferentes dispositivos.

## Conceitos-Chave para Construir com TCP/IP

**Ports (Portas):**
- Números que identificam qual aplicação ou serviço está sendo utilizado naquele dispositivo.
- Cada porta possui um identificador único numerado.
- Permite que os dados sejam enviados ao aplicativo correto no dispositivo de destino.

**Sockets (Soquetes):**
- Uma combinação do endereço IP e um número de porta.
- Representa um "endpoint" (ponto final) específico para comunicação.
- São utilizados para estabelecer conexões entre dispositivos e realizar transferências de dados entre aplicações.

**Connections (Conexões):**
- Uma conexão é estabelecida entre dois sockets em dois dispositivos que desejam comunicar.
- Durante o estabelecimento da conexão, várias variáveis são negociadas entre os dispositivos, como:
  - Tamanho máximo do segmento de dados
  - Tamanho da janela de transmissão
- Esses parâmetros definem como os dados serão transferidos durante a comunicação.

**Data Transfers (Transferências de Dados):**
- Uma vez que a conexão está estabelecida, os dados podem ser transferidos.
- Cada transferência é dividida em segmentos.
- Cada segmento contém números de sequência e outros metadados para garantir a entrega segura.

## Boas Práticas

Ao trabalhar com TCP/IP, você deve:

- Garantir que sua aplicação utilize as portas, sockets e conexões apropriadas.
- Familiarizar-se com protocolos associados como HTTP, FTP (File Transfer Protocol) e SMTP (Simple Mail Transfer Protocol).
- Compreender esses conceitos para construir aplicações e serviços escaláveis, eficazes e seguros.
