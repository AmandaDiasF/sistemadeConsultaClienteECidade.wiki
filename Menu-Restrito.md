
### Menu restrito
![image](https://github.com/user-attachments/assets/ad37745d-cdd0-49fa-8074-927f2457132c)

Eventos e Funcionalidades do Menu Restrito
* O formulário menuRestrito é a interface principal após o login, que permite navegar para diferentes seções do sistema, como "Clientes" e "Cidades".
 A seguir, são explicados os eventos e funcionalidades implementados.

1. Inicialização do Formulário
`public menuRestrito()`
`{`
    `InitializeComponent();`
`}`

2. Navegação para a Tela de "Clientes"

`private void button1_Click(object sender, EventArgs e)`
`{`
    `Form3 novoFormulario = new Form3(); // Criar uma instância do Form3`
    `novoFormulario.Show(); // Mostrar o Form3`
`}`
 
* Ao clicar no botão associado, uma nova instância de Form3 (que representa a tela de "Clientes") é criada e exibida.
* O formulário menuRestrito permanece aberto em segundo plano.

3.  Navegação para a Tela de "Cidades"
`private void button3_Click(object sender, EventArgs e)`
`{`
    `Form4 novoFormulario = new Form4(); // Criar uma instância do Form4`
    `novoFormulario.Show(); // Mostrar o Form4`
`}`

* Ao clicar no botão correspondente, uma nova instância de Form4 (que representa a tela de "Cidades") é criada e exibida.
* O formulário menuRestrito também permanece aberto em segundo plano.

O menuRestrito atua como um painel de controle principal, oferecendo acesso a diferentes funcionalidades do sistema. As opções atuais incluem:

* Clientes (Form3): Tela para consultar e cadastrar clientes.
* Cidades (Form4): Tela para consultar e cadastrar cidades.