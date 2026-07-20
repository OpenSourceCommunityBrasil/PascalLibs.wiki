[Home](home) \> [Outros](outros) \> JSONUtils

# JSONUtils
  Classe que unifica todas as funções JSON anteriormente disponíveis no repositório, como DatasetToJSON e JSONSorter, além de adicionar um novo recurso de container para JSON e vice-versa, de forma que você converte uma tela inteira pra JSON ou alimenta uma tela inteira baseado no JSON.

Os controles ainda possuem um tipo de configuração baseado na tag dele, se a tag for -1, ele é ignorado, senão segue a tabela abaixo:

Controle | Valor da Tag | Propriedade do valor no JSON
-- | :--: | --
TEdit | 0 | Text
TComboBox | 0 | ItemIndex
TComboBox | 1 | ItemText
TComboEdit | 0 | ItemIndex
TComboEdit | 1 | Text
TDateEdit | 0 | Text
TSwitch | 0 | IsChecked
TCheckBox | 0 | Checked/IsChecked
TLabel | 0 | Text/Caption
TLabeledEdit | 0 | Text
TValueListEditor | 0 | Cells