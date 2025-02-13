# Cadastro Cliente

![image](https://github.com/user-attachments/assets/3af19219-46bc-4725-a1ec-af7478f232b9)

1. Construtor e Inicialização

`public formCadCliente()`
`{`
    `InitializeComponent();`
    `desableAll();`
    `InitializeDados();`
`}`

* Inicializa o formulário e desativa todos os campos inicialmente.
* Carrega os dados de clientes existentes no ComboBox para seleção.

2. Desativar Todos os Campos

`private void desableAll()`
`{`
    `comboBox1.Enabled = false;`
    `textBox2.Enabled = false;`
    `// Desativa os demais campos e botões`
`}`
* Desativa todos os campos de entrada no formulário para evitar edições acidentais.

3. Inicializar Dados

`private void InitializeDados()`
`{`
    `List<int> listaIdCod = conectaBanco.listaClientesEmLista();`
    `if (listaIdCod != null)`
    `{`
        `comboBox1.Items.Clear();`
        `foreach (int idCod in listaIdCod)`
        `{`
            `comboBox1.Items.Add(idCod);`
        `}`
    `}`
`}`

* Carrega uma lista de clientes e popula o ComboBox para permitir a seleção de clientes.

4. Manipulação de Botões
* button1_Click
`private void button1_Click(object sender, EventArgs e)`
`{`
    `desableAll();`
    `button6.Text = "Salvar";`
    `textBox2.Enabled = true;`
    `// Habilita os demais campos para entrada de dados`
    `comboBox1.Text = "0";`
    `textBox2.Text = "";`
    `// Limpa os campos de entrada`
`}`

* Habilita os campos para o cadastro de um novo cliente.
_________________________________________________________
* button2_Click

`private void button2_Click(object sender, EventArgs e)`
`{`
    `desableAll();`
    `comboBox1.Enabled = true;`
    `button6.Text = "Deletar";`
    `button6.Enabled = true;`
`}`

* Prepara o formulário para deletar um cliente selecionado.
___________________________________________________________

button5_Click5

`private void button5_Click(object sender, EventArgs e)`
`{`
    `desableAll();`
    `comboBox1.Enabled = true;`
    `textBox2.Enabled = true;`
    `// Habilita os demais campos para edição`
    `button6.Text = "Alterar";`
`}`

* Habilita a edição dos campos de um cliente existente.
___________________________________________________________

5. Consulta de Endereço com API (ViaCEP)

button4_Click_1

`private async void button4_Click_1(object sender, EventArgs e)`
`{`
    `String texto = maskedTextBox2.Text.Replace(".", "").Replace("-", "");`
    `using HttpClient client = new();`
    `var endereco = await client.GetFromJsonAsync<Endereco>("https://viacep.com.br/ws/" + texto + "/json/");`
    `textBox5.Text = endereco.Logradouro;`
    `textBox4.Text = endereco.Bairro;`
    `textBox6.Text = endereco.Localidade;`
    `textBox12.Text = endereco.Uf;`
`}`


* Consulta um endereço utilizando a API do ViaCEP e preenche os campos de logradouro, bairro e cidade.

6. Seleção de Cliente no ComboBox

_comboBox1_SelectedIndexChanged_1_

`private async void comboBox1_SelectedIndexChanged_1(object sender, EventArgs e)`
`{`
    `DataTable dt = conectaBanco.listaCLientesPorCod((int)comboBox1.SelectedItem);`
    `int selectedIndex = 0;`
    `textBox2.Text = dt.Rows[selectedIndex]["nome"].ToString();`
    `// Preenche os demais campos com os dados do cliente`
    `String texto = maskedTextBox2.Text.Replace(".", "").Replace("-", "");`
    `using HttpClient client = new();`
    `var endereco = await client.GetFromJsonAsync<Endereco>("https://viacep.com.br/ws/" + texto + "/json/");`
    `textBox5.Text = endereco.Logradouro;`
`}`

*Carrega os dados de um cliente selecionado para edição.
7. Manipulação de Botão "Salvar", "Alterar" e "Deletar"
button6_Click
* Realiza as operações de salvar, alterar ou deletar o cliente, conforme o texto do botão.

`private void button6_Click(object sender, EventArgs e)`
`{`
    `if (button6.Text == "Deletar")`
    `{`
        `if (conectaBanco.deletaCliente((int)comboBox1.SelectedItem))`
        `{`
            `MessageBox.Show("É uma pena perder um cliente.");`
        `}`
        `InitializeDados();`
    `}`
    `else if (button6.Text == "Alterar")`
    `{`
        `Cliente c = new Cliente();`
        `c.NomeCliente = textBox2.Text;`
        `// Preenche os dados do cliente e chama a função para alterar`
        `if (conectaBanco.alteraCliente(c, (int)comboBox1.SelectedItem))`
        `{`
            `MessageBox.Show("Cliente alterado com sucesso!");`
        `}`
    `}`
    `else if (button6.Text == "Salvar")`
    `{`
        `Cliente c = new Cliente();`
        `c.NomeCliente = textBox2.Text;`
        `// Preenche os dados do cliente e chama a função para salvar`
        `if (conectaBanco.insereCliente(c))`
        `{`
            `MessageBox.Show("Cliente cadastrado!");`
        `}`
    `}`
    `button6.Text = "Salvar";`
    `desableAll();`
`}`


