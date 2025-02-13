# Eventos e Funcionalidades da Tela de Clientes (Form3)
![image](https://github.com/user-attachments/assets/5c514306-5759-4038-a899-8e5bf81bade1)

1. Carregamento do Formulário

`private void Form3_Load(object sender, EventArgs e)`
`{`
    `dgLista.DataSource = conectaBanco.listaCLientes();`
`}`

Evento disparado ao carregar o Form3.
Ele preenche o DataGridView (dgLista) com os dados retornados pelo método listaCLientes(), que faz uma consulta no banco de dados e retorna a lista completa de clientes.

2. Botão para Adicionar Novo Cliente

`private void btAdd_Click(object sender, EventArgs e)`
`{`
    `formCadCliente novoFormulario = new formCadCliente(); // Criar uma instância do formulário de cadastro de cliente`
    `novoFormulario.ShowDialog(); // Mostrar o formulário em modo de diálogo`
`}`

* Ao clicar no botão "Adicionar Cliente", uma nova instância do formulário formCadCliente é exibida em modo de diálogo.
* Permite ao usuário inserir novos dados de clientes.

3. Campo de Busca por Nome

`private void textBox1_TextChanged(object sender, EventArgs e)`
`{`
    `dgLista.DataSource = conectaBanco.listaClientesFromNameSearch(textBox1.Text);`
`}`
* Quando o usuário digita no campo de busca (textBox1), o evento é disparado para realizar uma pesquisa dinâmica de clientes.
* O método listaClientesFromNameSearch consulta o banco com base no nome digitado e atualiza a lista exibida no DataGridView.

A tela de clientes (Form3) oferece as seguintes funcionalidades:

* Exibir Clientes: Lista todos os clientes cadastrados ao carregar o formulário.
* Adicionar Clientes: Abre o formulário de cadastro para inserir novos clientes.
* Buscar por Nome: Realiza uma busca dinâmica por nome, atualizando a lista em tempo real.
* Essas funcionalidades permitem um gerenciamento eficiente e intuitivo dos dados de clientes, com suporte para consultas rápidas e cadastro simplificado.