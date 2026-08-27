#### Participante

Consulta o registro de todos os Regulados (Participantes do Mercado) cadastrados na Comissão de Valores Mobiliários (CVM). Pode ser usada para criação de dossiês ou em processos de KYC (Know Your Customer, ou, Conheça Seu Cliente).

```typescript
client.cvm
  .participante({
    cpf: '000.000.000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode buscar por `name` ou `cnpj`.

#### Processos Administrativos Sancionadores

Consulta os processos abertos na Comissão de Valores Mobiliários (CVM). Pode ser usada para criação de dossiês ou em processos de KYC.

```typescript
client.cvm
  .processoAdministrativo({
    numero_processo: '19957.000000/2024-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode buscar por `nome`, `cpf` ou `cnpj`.

#### Processos Sancionadores Julgados

Consulta processos administrativos sancionadores (PAS) na Comissão de Valores Mobiliários (CVM). Pode ser usada para criação de dossiês, em processos de KYC ou para acompanhar processos e despachos da CVM.

```typescript
client.cvm
  .sancionadores({
    termo: 'insider trading',
    tipo_filtro: 'todos',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

`tipo_filtro` deve ser uma das opções: `todos` (para todos os termos) ou `qualquer` (para qualquer termo). `data_inicio` e `data_fim` filtram por período, no formato ISO 8601.
