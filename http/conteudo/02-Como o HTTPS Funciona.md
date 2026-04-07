# Como o HTTPS Funciona

HTTPS precisa de uma maneira de prover integridade, privacidade e identificação, e para isso a criptografia é a chave.

## Dois Tipos de Algoritmo de Criptografia

### Symmetric Key Algorithm

Neste modelo, existe apenas um caminho para encriptar a senha e descriptá-la. Funciona assim:

- Você escreve uma mensagem e a coloca em um baú.
- Você tranca esse baú com uma chave.
- Apenas você e quem tiver a cópia desta chave poderão abrir esse baú e ver a mensagem.
- Por isso é essencial que você proteja essa chave, pois é apenas com ela que o baú será aberto.

A criptografia neste modelo consiste em:

1. Você pega a mensagem.
2. O algoritmo vai modificando e transformando a mensagem diversas vezes até ficar irreconhecível (cheia de letras, símbolos e números estranhos).
3. Para podermos ler a mensagem, é só realizarmos o mesmo processo, porém na ordem inversa.

O principal problema deste algoritmo é o compartilhamento desta chave, pois fica em suas mãos ser bastante cuidadoso com quem compartilhá-la.

### Asymmetric Key Algorithm

Com as chaves assimétricas, temos **2 chaves: X e Y**.

- **X é a chave pública:** pode ser enviada para quem você quiser, afinal ela é pública, não há problema em compartilhá-la.
- **Y é a chave privada:** apenas com a chave privada será possível descriptografar os dados.

As duas chaves funcionam em conjunto:

- Um dado criptografado com a chave pública só pode ser descriptografado com a chave privada.
- Um dado assinado com a chave privada pode ser verificado com a chave pública.

Este modelo resolve o problema do compartilhamento de chaves, permitindo comunicação segura sem necessidade de compartilhar a chave privada.
