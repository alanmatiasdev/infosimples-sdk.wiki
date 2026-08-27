#### CEP

Consulta os dados de um CEP, como logradouro, bairro, município e UF. Útil para agilizar cadastros de endereços, prevenir fraudes confirmando que os dados informados coincidem com o endereço retornado e manter a gestão cadastral e fiscal correta.

```typescript
client.correios
  .cep({ cep: '01001000' })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Completa CEP

Consulta individual de CEP destinada ao endereçamento de correspondências, com a adição do código de área territorial brasileira do município.

```typescript
client.correios
  .completaCep({ cep: '01001000' })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Rastreamento

Consulta a situação da entrega de objetos registrados postados nos Correios. Pode ser usada na gestão fiscal, garantindo que objetos postados e registrados chegaram ao destino.

```typescript
client.correios
  .rastreamento({ tracking_code: 'AA123456789BR' })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Restrições de Entrega

Consulta se há alguma entrega diferenciada entre dois CEPs para um determinado serviço dos Correios. O parâmetro `servico` aceita um dos valores: `pac`, `pac_grandes_formatos`, `pac_pagamento_na_entrega`, `remessa_expressa_talao_cartao`, `sedex`, `sedex_pagamento_na_entrega`.

```typescript
client.correios
  .restricoesEntrega({
    servico: 'sedex',
    cep_origem: '01001000',
    cep_destino: '20040002',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
