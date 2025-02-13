
# Eventos Formulario Cidade

![image](https://github.com/user-attachments/assets/9152cee8-483c-4017-950a-6928413a055b)

1.Declaração da classe e instância de ConectaBanco

`public partial class Form4 : Form`
`{`
    `ConectaBanco conectaBanco = new ConectaBanco();`
`}`
* ConectaBanco é instanciado para fornecer métodos de acesso ao banco de dados.
_________________________________________________________________________________

2. Evento button1_Click

`private void button1_Click(object sender, EventArgs e)`
`{`
    `Form5 novoForm5 = new Form5(); // Criar uma instância do Form5`
    `novoForm5.ShowDialog(); // Mostrar o Form5 como um formulário modal`
`}`
* Ao clicar no button1, cria-se uma instância de Form5 e o formulário é exibido com ShowDialog(), que bloqueia a interação com Form4 até que Form5 seja fechado.
__________________________________________________________________________________

3. Evento Form4_Load_1
* Ao carregar Form4, o DataGridView (dgLista) é preenchido com os dados das cidades, usando o método listaCidades() de ConectaBanco.

`private void Form4_Load_1(object sender, EventArgs e)`
`{`
    `dgLista.DataSource = conectaBanco.listaCidades();`
`}`
_________________________________________________________________________________

4. Evento textBox1_TextChanged
* A cada alteração no texto de textBox1, o DataGridView é atualizado para exibir cidades que correspondem ao texto digitado, usando o método listaCidadesFromNameSearch().

`private void textBox1_TextChanged(object sender, EventArgs e)`
`{`
    `dgLista.DataSource = conectaBanco.listaCidadesFromNameSearch(textBox1.Text);`
`}`

