
### Design da Tela de Login
![image](https://github.com/user-attachments/assets/442727ce-8974-4f9b-9f9b-1ecf90a11037)

### Eventos e Funcionalidades da Tela de Login

1. Inicialização do Formulário

`public form1()`
`{`
    `InitializeComponent();`
`}`

2.Evento do Botão "Sair"

`private void button1_Click(object sender, EventArgs e)`
`{`
    `this.Close(); /* Encerra a janela */`
`}`

3. Evento do Botão "Login"

`private void button2_Click(object sender, EventArgs e)`
`{`
    `try`
    `{`
        `if (txtUsuario.Text.Equals("admin") && txtSenha.Text.Equals("admin"))`
        `{`
            `var menu = new menuRestrito();`
            `menu.Show();`
            `this.Hide();`
        `}`
        `else`
        `{`
            `MessageBox.Show(`
                `"Usuário ou Senha incorretos",`
                `"Desculpe.",`
                `MessageBoxButtons.OK,`
                `MessageBoxIcon.Error);`
            `txtUsuario.Focus();`
            `txtSenha.Text = "";`
        `}`
    `}`
    `catch (Exception ex)`
    `{`
        `MessageBox.Show(`
            `"Desculpe.",`
            `ex.Message,`
            `MessageBoxButtons.OK,`
            `MessageBoxIcon.Error);`
    `}`
`}`


3.1 Verifica as credenciais de login.
Se o usuário e senha forem "admin", redireciona para o formulário menuRestrito e esconde o formulário atual.
Se as credenciais estiverem incorretas, exibe uma mensagem de erro e limpa o campo de senha.
Captura e trata possíveis exceções, exibindo mensagens de erro adequadas.

4. Validação de Caracteres no Campo txtUsuario

`private void txtUsuario_KeyPress(object sender, KeyPressEventArgs e)`
`{`
    `int tecla = (int)e.KeyChar;`

    `if (!char.IsLetterOrDigit(e.KeyChar) && tecla != 08)`
    `{`
        `e.Handled = true;`
        `MessageBox.Show("Digite apenas letras ou números",`
            `"Ops",`
            `MessageBoxButtons.OK,`
            `MessageBoxIcon.Warning);`

        `txtUsuario.SelectionStart = 0;`
        `txtUsuario.SelectionLength = txtUsuario.Text.Length;`

        `txtUsuario.Focus();`
    `}`
`}`

4.1 Restringe os caracteres permitidos no campo txtUsuario para apenas letras e números.
Se for digitado um caractere inválido, exibe uma mensagem de aviso e seleciona todo o texto do campo.


Esses eventos garantem que o sistema de login seja funcional, seguro e fácil de usar. Com as validações e feedbacks visuais implementados, o sistema oferece uma boa experiência ao usuário e protege o acesso às informações sensíveis.