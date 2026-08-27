#### Certidão Negativa Correcional — Entes Privados

Emite a certidão negativa correcional de entes privados no âmbito da Controladoria-Geral da União (CGU), abrangendo ePAD, CGU-PJ, CEIS, CNEP e CEPIM. Útil para montagem de dossiês e processos de KYC, além de verificar sanções que restringem a participação em licitações e contratos com a Administração Pública, punições da Lei Anticorrupção e impedimentos de entidades sem fins lucrativos para firmar convênios.

```typescript
client.cgu
  .cncTipo1({
    cnpj: '12345678000199',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos aceitos (todos opcionais): `cnpj`, `cpf`.

#### Certidão Negativa Correcional — Agentes Públicos

Emite a certidão negativa correcional de agentes públicos no âmbito da CGU, abrangendo ePAD, CGU-PAD e Banco de Sanções. Útil para dossiês, processos de KYC e verificação de procedimentos disciplinares em órgãos, entidades, empresas públicas e sociedades de economia mista do Poder Executivo Federal.

```typescript
client.cgu
  .cncTipo2({
    cpf: '12345678909',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

`cpf` é obrigatório.
