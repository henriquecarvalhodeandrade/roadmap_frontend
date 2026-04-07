# Certificados de Autoridade

Um certificado de autoridade é basicamente um serviço terceirizado de organizações que tem o objetivo de:

- Emitir certificados digitais
- Confirmar a identidade do proprietário de um certificado
- Prover provas de que o certificado é válido

## Organizações de Certificação (CA)

Organizações como **Symantec**, **Comodo** e **Let's Encrypt**, entre outras, realizam esse serviço.

Para se tornar uma dessas organizações CA, você deve ser uma empresa confiável no mercado. A Apple, Microsoft e Mozilla possuem suas próprias empresas CA e as operam em seus dispositivos.

## Root Store

Para que seu dispositivo aceite um certificado, é preciso que a CA responsável seja confiável e esteja incluída em uma **Root Store**.

**Root Store** é um banco de dados de CAs nas quais podemos confiar.

## Tipos de Certificados

Basicamente existem 3 tipos de certificados:

### Domain Validated

- Valida apenas o nome do seu domínio
- Você precisará deste se quiser criar um site na internet
- É o mais comum e básico

### Organization Validated

- Valida o domínio e verifica manualmente se a organização é confiável
- Oferece um nível maior de confiança

### Extended Validation

- Exige uma verificação rigorosa e completa sobre o negócio que você possui na internet
- Oferece o máximo nível de confiança
- Com este tipo, o nome de sua empresa aparecerá destacado na URL do navegador

## Confiança e Validação de Certificados

### Como os Certificados são Assinados

Quando a CA emite um certificado, ela o assina usando o certificado raiz da Root Store. Na maioria das vezes, os certificados que usamos nos sites são certificados intermediários, pois eles são assinados pelo certificado raiz.

### Por que Certificados Intermediários?

Se uma falha na segurança ocorre, é mais fácil revogar certificados intermediários do que certificados raiz, mantendo a integridade da cadeia de confiança.

### Processo de Validação

Quando você acessa um site, o navegador procura pelos certificados até encontrar o certificado raiz. Se durante essa busca a cadeia de certificados for validada, então o site é considerado seguro. Caso contrário, o navegador exibe um aviso.

## Certificados Auto-Assinados

Podemos auto-assinar nossos certificados, porém na realidade, cada navegador verifica se os certificados são assinados por empresas terceirizadas.

**Quando usar:**
- Sites de teste
- Intranets privadas

**Quando evitar:**
- Sites públicos

Certificados auto-assinados podem ser facilmente forjados, portanto não são recomendados para sites públicos de produção.
