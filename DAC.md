[Home](https://github.com/OpenSourceCommunityBrasil/PascalLibs/wiki) \> DAC
# DAC

### Units de abstração de conexão com banco de dados

Tabela de compatibilidade Delphi:
<table>
<tr>
  <th>ComponenteDAC</th>
  <th>Banco de Dados</th>
  <th>Classe</th>
  <th>Versão IDE</th>
  <th>Versão PascalLibs</th>
</tr>
<tr>
  <td>FireDAC</td>
  <td>Firebird</td>
  <td>DAC.Firebird.FireDAC</td>
  <td>XE3+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>FireDAC</td>
  <td>MySQL</td>
  <td>DAC.MySQL.FireDAC</td>
  <td>XE3+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>FireDAC</td>
  <td>PostgreSQL</td>
  <td>DAC.Postgres.FireDAC</td>
  <td>XE3+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>Zeos</td>
  <td>Firebird</td>
  <td>DAC.Firebird.Zeos</td>
  <td>XE3+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>Zeos</td>
  <td>MySQL</td>
  <td>DAC.MySQL.Zeos</td>
  <td>XE3+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>Zeos</td>
  <td>PostgreSQL</td>
  <td>DAC.Postgres.Zeos</td>
  <td>XE3+</td>
  <td>1.0+</td>
</tr>
</table>

Tabela de compatibilidade Lazarus:
<table>
<tr>
  <th>Componente DAC</th>
  <th>Banco de Dados</th>
  <th>Classe</th>
  <th>Versão IDE</th>
  <th>Versão PascalLibs</th>
</tr>
<tr>
  <td>SQLDB</td>
  <td>Firebird</td>
  <td>DAC.Firebird.SQLDB</td>
  <td>2.0+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>SQLDB</td>
  <td>MySQL</td>
  <td>DAC.MySQL.SQLDB</td>
  <td>2.0+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>SQLDB</td>
  <td>PostgreSQL</td>
  <td>DAC.Postgres.SQLDB</td>
  <td>2.0+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>Zeos</td>
  <td>Firebird</td>
  <td>DAC.Firebird.Zeos</td>
  <td>2.0+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>Zeos</td>
  <td>MySQL</td>
  <td>DAC.MySQL.Zeos</td>
  <td>2.0+</td>
  <td>1.0+</td>
</tr>
<tr>
  <td>Zeos</td>
  <td>PostgreSQL</td>
  <td>DAC.Postgres.Zeos</td>
  <td>2.0+</td>
  <td>1.0+</td>
</tr>
</table>

Requisitos dos itens do JSON de criação do banco:
<table>
  <tr>
    <th>Parâmetro</th>
    <th>Requerido</th>
    <th>Descrição</th>
  </tr>
  <tr>
    <th>dbserver</th>
    <th>sim</th>
    <td>endereço do servidor do banco de dados, pode ser IP ou DNS.</td>
  </tr>
  <tr>
    <th>dbport</th>
    <th>sim</th>
    <td>porta do servidor de banco de dados, valor numérico inteiro.</td>
  </tr>
  <tr>
    <th>dbuser</th>
    <th>sim</th>
    <td>usuário para autenticação no banco de dados.</td>
  </tr>
  <tr>
    <th>dbpassword</th>
    <th>sim</th>
    <td>senha do usuário para autenticação no banco de dados.</td>
  </tr>
  <tr>
    <th>banco</th>
    <th>nao</th>
    <td>nome do banco a ser conectado, pode ser informado posteriormente se o SGBD permitir.</td>
  </tr>
  <tr>
    <th>schema</th>
    <th>nao</th>
    <td>schema do banco de dados, recurso do PostgresSQL, pode ser informado posteriormente.</td>
  </tr>
</table>

```JSON
{
  "dbserver": "localhost",
  "dbport": 1234,
  "dbuser": "usuario",
  "dbpassword": "senha",
  "banco": "bancodedados",
  "schema": "public"
}
```

### Exemplo de uso: