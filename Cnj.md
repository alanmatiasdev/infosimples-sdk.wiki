#### Improbidade Administrativa e Inelegibilidade

Consulta pessoas físicas e jurídicas no Cadastro Nacional de Condenações Cíveis por Ato de Improbidade Administrativa e Inelegibilidade no portal do Conselho Nacional de Justiça (CNJ). A certidão negativa pode ser usada em processos de licitação, concorrência, cadastro/homologação de fornecedores e clientes, dossiês e processos de KYC.

```typescript
client.cnj
  .improbidade({
    cpf: '000.000.000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

É possível pesquisar apenas por `nome`; para emissão correta da certidão em PDF, recomenda-se pesquisar por `cpf` ou `cnpj`.

#### Mandados de Prisão

Consulta mandados de prisão com situação "Aguardando Cumprimento" e ainda vigentes no Banco Nacional de Mandados de Prisão do CNJ. Retorna até 30 resultados.

```typescript
client.cnj
  .mandadosPrisao({
    cpf: '000.000.000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos aceitos (todos opcionais): `nome`, `nome_mae`, `cpf`.

#### Serventias Extrajudiciais (Detalhes)

Consulta a produtividade de uma serventia extrajudicial no site do CNJ, pelo CNS (Código Nacional de Serventia).

```typescript
client.cnj
  .serventiasExtrajudiciais({
    cns: '000000',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Serventias Extrajudiciais (Lista)

Consulta a listagem de todas as serventias extrajudiciais de um município brasileiro no site do CNJ.

```typescript
client.cnj
  .serventiasExtrajudLista({
    uf: 'SP',
    municipio: 'São Paulo',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### SEEU / Processos

Consulta processos de pessoas físicas e jurídicas no Sistema Eletrônico de Execução Unificado (SEEU) do CNJ. Pode ser usada para verificar ações em tramitação, em Due Diligence de pessoas e empresas, dossiês e processos de KYC.

```typescript
client.cnj
  .seeuProcessos({
    cpf: '000.000.000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos aceitos (todos opcionais): `nome_parte`, `nome_mae`, `numero_processo`, `cpf`, `cnpj`.
