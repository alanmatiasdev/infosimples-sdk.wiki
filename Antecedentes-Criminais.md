#### Polícia Federal / Emitir

Consulta e emite a Certidão de Antecedentes Criminais que informa a existência ou não de registros criminais nos sistemas informatizados pelo Departamento de Polícia Federal (PF). Pode ser usada em conjunto com outras certidões para Due Diligence de pessoas e empresas, criação de dossiês ou processos de KYC (Know Your Customer, ou, Conheça Seu Cliente).

`birthdate` deve seguir o formato ISO 8601 (`YYYY-MM-DD`, por exemplo `1985-04-22`).

```typescript
client.antecedentesCriminais
  .pfEmit({
    nome: 'Fulano de Tal',
    birthdate: '1985-04-22',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos opcionais: `cpf`, `nome_mae`, `nome_pai`, `uf_nascimento`.

#### Polícia Federal / Validar

Valida a Certidão de Antecedentes Criminais emitida no site da Polícia Federal (PF). Pode ser usada em conjunto com outras certidões para Due Diligence de pessoas e empresas, criação de dossiês ou processos de KYC.

```typescript
client.antecedentesCriminais
  .pfVal({
    certidao_codigo: 'ABC123',
    birthdate: '1985-04-22',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### MG

Emite Atestado de Antecedentes no portal da Polícia Civil de Minas Gerais. Este serviço funciona com Carteiras de Identidade (RG) emitidas em Minas Gerais. Pode ser usada para Due Diligence, criação de dossiês, processos de KYC ou para confirmar dados cadastrais de um RG emitido em Minas Gerais.

```typescript
client.antecedentesCriminais
  .mg({
    rg: '1234567',
    cpf: '000.000.000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

`rg` e `cpf` são opcionais.

#### SP

Emite Atestado de Antecedentes no Instituto de Identificação Ricardo Gumbleton Daunt (IIRGD), órgão da Secretaria da Segurança Pública de São Paulo. Este serviço funciona com Carteiras de Identidade (RG) emitidas em São Paulo. Pode ser usada para Due Diligence, criação de dossiês, processos de KYC ou para confirmar dados cadastrais de um RG emitido em São Paulo.

`genero` aceita `MASCULINO` ou `FEMININO`. Datas (`birthdate`, `rg_expedicao`, `cin_expedicao`) seguem o formato ISO 8601.

```typescript
client.antecedentesCriminais
  .sp({
    nome: 'Fulano de Tal',
    birthdate: '1985-04-22',
    genero: 'MASCULINO',
    rg: '123456789',
    rg_digito: '0',
    pai: 'Beltrano de Tal',
    mae: 'Sicrana de Tal',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos opcionais: `rg`, `rg_digito`, `rg_expedicao`, `cin_cpf`, `cin_expedicao`, `pai`, `mae`. Ao usar a Carteira de Identidade Nacional (CIN), informe `cin_cpf` e `cin_expedicao`.
