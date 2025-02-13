
# Cadastro Cidade
![image](https://github.com/user-attachments/assets/3ee3d473-f77b-4cab-be7f-65a970b30e54)


1. comboBox1_SelectedIndexChanged

`private void comboBox1_SelectedIndexChanged(object sender, EventArgs e)`
`{`
    `if (comboBox1.SelectedItem != null)`
    `{`
        `try`
        `{`
            `if (comboBox1.SelectedItem == "0" || comboBox1.SelectedItem == "1,2")`
            `{`
                `return;`
            `}`
            `DataTable dt = new DataTable();`
            `int x = (int)comboBox1.SelectedItem;`
            `dt = conectaBanco.listaCidadePorCod(x);`
            `int selectedIndex = 0;`

            `if (dt.Rows.Count > 0)`
            `{`
                `textBox2.Text = dt.Rows[selectedIndex]["nome"].ToString();`
                `comboBox2.SelectedIndex = (int)dt.Rows[selectedIndex]["codEstado"] - 1;`
            `}`
        `}`
        `catch (Exception ex) { }`
    `}`
`}`
* Este evento é acionado quando o índice selecionado no comboBox1 é alterado. O código tenta buscar os dados da cidade selecionada a partir de um código (comboBox1.SelectedItem) e preencher os campos textBox2 com o nome da cidade e comboBox2 com o estado correspondente.

_________________________________________________________________________________________________________________________

2. comboBox2_SelectedIndexChanged

* Este evento é disparado quando o índice selecionado no comboBox2 é alterado. O código atualiza a variável codEstado com o código do estado correspondente à sigla selecionada no comboBox2.

`private void comboBox2_SelectedIndexChanged(object sender, EventArgs e)`
`{`
    `codEstado = conectaBanco.selectEstadoFromUf(comboBox2.Text);`
`}`

____________________________________________________________________________________________________________________________
3.button1_Click

`private void button1_Click(object sender, EventArgs e)`
`{`
    `desableAll();`
    `textBox2.Enabled = true;`
    `comboBox2.Enabled = true;`
    `button6.Enabled = true;`
    `button6.Text = "Salvar";`
`}`


* Este evento é acionado quando o botão button1 é clicado. Ele habilita os campos textBox2 e comboBox2, permitindo ao usuário inserir novos dados (nome da cidade e estado). O botão button6 é habilitado e seu texto é alterado para "Salvar", indicando que a operação será salvar uma nova cidade.
__________________________________________________________________________________________
4. button2_Click
* Este evento é disparado quando o botão button2 é clicado. Ele permite ao usuário selecionar uma cidade existente do comboBox1 para deletá-la. O botão button6 é habilitado e seu texto é alterado para "Deletar".

`private void button2_Click(object sender, EventArgs e)`
`{`
    `desableAll();`
    `comboBox1.Enabled = true;`
    `button6.Enabled = true;`
    `button6.Text = "Deletar";`
`}`
____________________________________________________________________________________________

5.button5_Click
* Este evento é disparado quando o botão button5 é clicado. Ele permite ao usuário alterar uma cidade existente, habilitando os campos textBox2, comboBox2, e comboBox1. O botão button6 é habilitado e seu texto é alterado para "Alterar".

`private void button5_Click(object sender, EventArgs e)`
`{`
    `desableAll();`
    `textBox2.Enabled = true;`
    `comboBox2.Enabled = true;`
    `comboBox1.Enabled = true;`
    `button6.Enabled = true;`
    `button6.Text = "Alterar";`
`}`
___________________________________________________________________________________________
6. button6_Click
Este evento é disparado quando o botão button6 é clicado. O comportamento depende do texto exibido no botão (Deletar, Salvar ou Alterar).
* Se o texto for "Deletar", ele deleta a cidade selecionada no comboBox1.
* Se o texto for "Salvar", ele salva a nova cidade com o nome fornecido em textBox2 e o estado selecionado em comboBox2.
* Se o texto for "Alterar", ele atualiza os dados da cidade selecionada.
_Observação: Após a execução, o método desableAll() é chamado para desabilitar os controles novamente._

`private void button6_Click(object sender, EventArgs e)`
`{`
    `if (button6.Text == "Deletar")`
    `{`
        `if (conectaBanco.deletaCidade((int)comboBox1.SelectedItem))`
        `{`
            `MessageBox.Show("Que pena perder uma cidade no Brasil.  :(");`
        `}`
    `}`
    `else if (button6.Text == "Salvar")`
    `{`
        `Cidade c = new Cidade();`
        `c.Cid = textBox2.Text;`
        `c.UF = codEstado;`
        `if (conectaBanco.insereCidades(c))`
        `{`
            `MessageBox.Show("Cidade cadastrada!");`
        `}`
    `}`
    `else if (button6.Text == "Alterar")`
    `{`
        `Cidade c = new Cidade();`
        `c.Cid = textBox2.Text;`
        `c.UF = codEstado;`
        `if (conectaBanco.alteraCidade(c, (int)comboBox1.SelectedItem))`
        `{`
            `MessageBox.Show("Cidade alterada!");`
        `}`
    `}`
    `desableAll();`
`}`

________________________________________________________________________________________________________________

7. desableAll
Este método desabilita todos os controles (caixas de texto, combo boxes e botão), além de limpar os valores de cada um. 
Ele é utilizado para garantir que o formulário esteja "limpo" e sem interações quando nenhuma operação está em andamento (inserção, alteração ou exclusão de dados).

`private void desableAll()`
`{`
    `comboBox1.Enabled = false;`
    `textBox2.Enabled = false;`
    `comboBox2.Enabled = false;`
    `comboBox1.SelectedIndex = 0;`
    `textBox2.Text = "";`
    `comboBox2.SelectedIndex = 0;`
    `button6.Enabled = false;`
`}`
Projeto desenvolvido por Jhoann e Amanda Dias, 2º Período de Sistemas de Informação.