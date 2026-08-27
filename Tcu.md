#### Certidão Negativa de Inabilitado ou Inidôneo

Consulta pessoas físicas e jurídicas em situação de inidoneidade ou inabilitação no Tribunal de Contas da União (TCU). Informe `tipo_relacao` (`1` para inidôneo, disponível para CPF e CNPJ; `2` para inabilitado, disponível para CPF) junto do `cpf` ou `cnpj`.

```typescript
client.tcu
  .cni({
    tipo_relacao: '1',
    cpf: '12345678909',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Certidão Negativa de Processos

Verifica, a partir do CPF ou CNPJ informado, se a parte figura como responsável ou interessada em processos no TCU. Útil para due diligence e verificação de envolvimento em processos.

```typescript
client.tcu
  .cnp({
    cnpj: '12345678000199',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos aceitos (todos opcionais): `cpf`, `cnpj`.

#### Consulta Consolidada de Pessoa Jurídica (APF)

Consulta consolidada de um CNPJ no TCU, CNJ e Portal da Transparência (CEIS/CNEP). Indicada para criação de dossiês, processos de KYC e auditoria prévia (due diligence) de empresas. Use `aceita_resultado_parcial: '1'` para receber dados parciais quando alguma fonte estiver indisponível.

```typescript
client.tcu
  .consolidadaPj({
    cnpj: '12345678000199',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Inabilitados

Consulta a relação de pessoas inabilitadas no TCU. Todos os filtros são opcionais e podem ser combinados: `nome`, `uf`, `numero_processo` e `cpf`.

```typescript
client.tcu
  .inabilitados({
    nome: 'FULANO DE TAL',
    uf: 'SP',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Relação de Inidôneos

Consulta a relação de pessoas inidôneas no TCU. Todos os filtros são opcionais e podem ser combinados: `nome`, `uf`, `numero_processo`, `cpf` e `cnpj`.

```typescript
client.tcu
  .inidoneos({
    cnpj: '12345678000199',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
