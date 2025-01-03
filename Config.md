[Home](https://github.com/OpenSourceCommunityBrasil/PascalLibs/wiki) \> Config
# Config

### Units de criação de banco de dados de valores de configuração no padrão `chave:valor`

## Compatibilidade
<table>
<tr>
  <th>Símbolo</th>
  <th>Significado</th>
</tr>
<tr>
  <td>❌</td>
  <td>Incompatível</td>
</tr>
<tr>
  <td>❔</td>
  <td>Não testado</td>
</tr>
<tr>
  <td>✔</td>
  <td>Compatível</td>
</tr>
</table>
<table>
    <tr>
    <th rowspan="4">Componente DAC</th>
    <th rowspan="4">Classe</th>
    <th colspan="8">Versão do Delphi</th>
    </tr>
    <tr>
        <td>-</td>
        <td>7</td>
        <td>8</td>
        <td>2005</td>
        <td>2006</td>
        <td>2007</td>
        <td>2009</td>
        <td>2010</td>
    </tr>
    <tr>
        <td>XE</td>
        <td>XE2</td>
        <td>XE3</td>
        <td>XE4</td>
        <td>XE5</td>
        <td>XE6</td>
        <td>XE7</td>
        <td>XE8</td>
    </tr>
        <td>10.0</td>
        <td>10.1</td>
        <td>10.2</td>
        <td>10.3</td>
        <td>10.4</td>
        <td>11.3</td>
        <td>12.2</td>
    </tr>
    <tr>
        <td rowspan="3">FireDAC</td>
        <td rowspan="3">Config.SQLite.FireDAC</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
        <td>❌</td>
    </tr>
    <tr>
        <td>❌</td>
        <td>❌</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
    </tr>
    <tr>
        <td>❔</td>
        <td>❔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
    </tr>
    <tr>
        <td rowspan="3">Zeos 8</td>
        <td rowspan="3">Config.SQLite.Zeos</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        </tr><tr>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        <td>❔</td>
        </tr>
        <tr>
        <td>❔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        <td>✔</td>
        </tr>
    </tr>
    <tr>
        <th rowspan="2">Componente DAC</th>
        <th rowspan="2">Classe</th>
        <th colspan="8">Versão do Lazarus</th>
    </tr>
    <tr>
        <td colspan="3"> < 2.0</td>
        <td colspan="3"> 2.0 ~ 2.9</td>
        <td colspan="2"> 3.0+</td>
    </tr>
    <tr>
        <td>SQLDB</td>
        <td>Config.SQLite.SQLDB</td>
        <td align="center" colspan="3">❔</td>
        <td align="center" colspan="3">✔</td>
        <td align="center" colspan="2">✔</td>
    </tr>
    <tr>
        <td>Zeos 8</td>
        <td>Config.SQLite.Zeos</td>
        <td align="center" colspan="3">❔</td>
        <td align="center" colspan="3">✔</td>
        <td align="center" colspan="2">✔</td>
    </tr>
</table>

## Recursos:
<table>
<tr>
<th>Função</th>
<th>Descrição</th>
</tr>
<tr>
<td><b>ClearDatabase</b></td>
<td>Deleta todos os dados e refaz o banco de dados de config.</td>
</tr>
<tr>
<td><b>getValue (pKey: string): string</b></td>
<td>Retorna um valor baseado na chave <b><i>pKey</i></b> informada.</td>
</tr>
<tr>
<td><b>LoadConfig : TJSONObject</b></td>
<td>Instancia um objeto <b><i>TJSONObject</b></i> e devolve nele os dados.</td>
</tr>
<tr>
<td><b>LoadForm(aForm: TForm)</b></td>
<td>Varre o form indicado por parâmetro e altera a propriedade valorada do controle de acordo com o seu nome.</td>
</tr>
<tr>
<td><b>SaveForm(aForm: TForm)</b></td>
<td>Varre o form indicado por parâmetro e salva no banco os dados onde a <b><i>chave</b></i> é o nome do controle e <b><i>valor</b></i> é a propriedade valorada dele.</td>
</tr>
<tr>
<td><b>UpdateConfig (aJSON: TJSONObject)</b></td>
<td>Atualiza os dados ou grava novos baseados no <b><i>JSONObject</i></b> informado.</td>
</tr>
<tr>
<td><b>UpdateConfig (aKey, aValue: string)</b></td>
<td>Atualiza ou grava o par informado por parâmetro.</td>
</tr>
</table>

### Exemplos:

<details>
<summary>Exemplo antigo de uso para leitura:</summary>
<pre lang="pascal">
procedure TfConfig.CarregaConfig;
var
  cfg: TSQLiteConfig;
  JSONObj: TJSONObject;
  I, J: Integer;
begin
  cfg := TSQLiteConfig.Create;
  JSONObj := cfg.LoadConfig;
  try
    if JSONObj.Count > 0 then
      with Self do
        for I := 0 to pred(ComponentCount) do
        begin
          if (Components[I] is TLabeledEdit) then
            (Components[I] as TLabeledEdit).Text :=
              JSONObj.GetValue((Components[I] as TLabeledEdit).Name)
              .ToString.Replace('"', '');

          if (Components[I] is TValueListEditor) then
            for J := 1 to pred((Components[I] as TValueListEditor).RowCount) do
              (Components[I] as TValueListEditor).Cells[1, J] :=
                JSONObj.GetValue((Components[I] as TValueListEditor).Keys[J])
                .ToString.Replace('"', '');
        end;
  finally
    JSONObj.Free;
    cfg.Free;
  end;
end;
</pre>
</details>

Exemplo de uso para leitura:

<table>
<tr>
  <th>Exemplo 1</th>
  <th>Exemplo 2</th>
</tr>
<tr><td>
<pre lang="pascal">
procedure TfConfig.CarregaConfig;
var
  cfg: TSQLiteConfig;
begin
  cfg := TSQLiteConfig.Create;
  try
    cfg.LoadForm(Self);
  Finally
    cfg.Free;
  end;
end;
</pre>
</td><td>
<pre lang="pascal">procedure TfConfig.CarregaConfig;
begin
  with TSQLiteConfig.Create do
  try
    LoadForm(Self);
  finally
    Free;
  end;
end;
</pre>
</td>
</table>

<details> <summary> Exemplo antigo de uso para gravação: </summary>
<pre lang="pascal">
procedure TfConfig.SalvaConfig;
var
  cfg: TSQLiteConfig;
  JSONObj: TJSONObject;
  I, J: Integer;
begin
  cfg := TSQLiteConfig.Create;
  JSONObj := TJSONObject.Create;
  try
    with Self do
      for I := 0 to pred(ComponentCount) do
      begin
        if Components[I] is TLabeledEdit then
          JSONObj.AddPair((Components[I] as TLabeledEdit).Name,
            (Components[I] as TLabeledEdit).Text);

        if (Components[I] is TValueListEditor) then
          for J := 1 to pred((Components[I] as TValueListEditor).RowCount) do
            JSONObj.AddPair((Components[I] as TValueListEditor).Keys[J],
              (Components[I] as TValueListEditor).Cells[1, J]);
      end;
    cfg.UpdateConfig(JSONObj);
  finally
    JSONObj.Free;
    cfg.Free;
  end;
end;
</pre>
</details>

Exemplo de uso para gravação:

<table>
<tr>
  <th>Exemplo 1</th>
  <th>Exemplo 2</th>
</tr>
<tr><td>
<pre lang="pascal">
procedure TfConfig.SalvaConfig;
var
  cfg: TSQLiteConfig;
begin
  cfg := TSQLiteConfig.Create;
  try
    cfg.SaveForm(Self);
  Finally
    cfg.Free;
  end;
end;
</pre>
</td><td>
<pre lang="pascal">
procedure TfConfig.SalvaConfig;
begin
  with TSQLiteConfig.Create do
  try
    SaveForm(Self);
  finally
    Free;
  end;
end;
</pre>
</td>
</table>